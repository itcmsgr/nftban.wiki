# NFT Schema & Validator Model

> Type: Architecture
> Scope: nftables schema design, Go validator, structural validation
> Since: v1.78.0 (Go validator), schema since v1.0
> Terminology: [Glossary & Vocabulary](Glossary-and-Vocabulary)

---

## Purpose

> See also: [Architecture](Architecture-Overview) | [Health Model](Health-Model) | [Firewall Anchor Architecture](Firewall-Anchor-Architecture) | [Security Operations](Security-Operations-Guide) | [Installation](Installation-Guide)

> **Which document owns what.** This page explains the **validator model** — what the Go
> validator observes, which kernel objects it requires, and how structural validation is
> derived. The **ruleset schema contract itself** (table/set architecture, security-critical
> rule order, CT limits, ICMPv6/ND rules, chain priorities) is owned by the repository
> document
> [`docs/NFT-Schema-Validation.md`](https://github.com/itcmsgr/nftban/blob/main/docs/NFT-Schema-Validation.md),
> which is versioned with the code it describes. Where the two overlap, **the repository
> document is authoritative for exact rules and ordering**; this page explains what they mean
> and how validation reads them. Do not treat them as interchangeable.

This page describes the nftables schema structure (what kernel objects exist
and how they are organized) and the Go validator that verifies structural
integrity. The schema defines what the kernel should contain. The validator
checks what the kernel actually contains.

---

## Schema Design

### Why separate tables (ip / ip6)

NFTBan uses **separate IPv4 and IPv6 tables** instead of a combined `inet` table:

| Approach | NFTBan uses |
|---|---|
| `table inet nftban` (combined) | NO |
| `table ip nftban` + `table ip6 nftban` (separate) | YES |

Reasons:
- Clean set names (no `_v4`/`_v6` suffixes needed)
- No mixed-family lookups (kernel routes by family first)
- Cleaner rule syntax (no `ip saddr` / `ip6 saddr` prefixes needed)
- Independent per-family validation
- Easier debugging

### Table structure

Each table contains:

| Object type | Purpose | Examples |
|---|---|---|
| **Base chains** | Hook into netfilter pipeline | `input` (filter, drop policy), `forward`, `output` |
| **Helper chains** | Module-specific logic | `ddos_sanity`, `http_bot_guard`, `portscan_detection` |
| **Named sets** | IP lists, port lists | `whitelist_ipv4`, `blacklist_ipv4`, `tcp_ports_in` |
| **Named counters** | Enforcement evidence | `input_blacklist_drop`, `anchor_hygiene` |
| **Meters** | Per-IP rate tracking | `syn_meter_v4`, `ddos_prefix_syn` |

---

## Schema Authority

The schema defines the **required kernel structure** — tables, chains, sets,
anchors, counters, and their relationships. It is a logical contract that
specifies what must exist in the kernel for NFTBan to function.

| Layer | Role |
|---|---|
| **Schema contract** | Defines what MUST exist (language-agnostic) |
| **Kernel** | Runtime authority (what actually exists) |
| **Validator** | Verifies kernel matches the schema contract |

The schema contract remains identical regardless of how it is generated or
loaded. Operators should rely on kernel state (`nft list ruleset`) and
validator output (`nftban validate`), not on implementation details.

### Current implementation

Schema is currently generated via shell (`cli/lib/nftban/lib/nft_schema.sh`,
1,651 lines) and loaded atomically via `nft -f`. This is an internal
implementation detail — the schema contract it enforces is the stable layer.

```
Schema definition (logical contract)
    │ currently implemented by
    ▼
nft_schema.sh (shell generator)
    │ generates
    ▼
nftables ruleset (text)
    │ loaded via
    ▼
nft -f (atomic load into kernel)
    │ verified by
    ▼
nftban validate (Go validator)
```

Future versions will migrate schema generation to Go as part of the unified
control plane. The schema contract, kernel objects, and
validator checks remain unchanged.

### Atomic rebuild

Schema is regenerated and loaded atomically via `nftban firewall rebuild`:

1. Generate schema in temp namespace
2. Validate generated schema (Go validator)
3. If valid → atomic flush + load
4. If invalid → abort, keep existing ruleset

> **Scope of atomicity.** This transactional guarantee applies to the **full
> ruleset rebuild** (`nft -f`, all rules or none). It does **not** mean every
> nftables mutation is a single transaction: incremental set-element updates
> (ban/unban, add/delete) and set synchronization/reconciliation follow their
> own separate atomicity and reconciliation contracts. Do not read "atomic
> rebuild" as "all mutations are atomic."

**Invariant:** If rebuild validation fails, the existing ruleset is preserved.
No partial state. Since v1.70.0, rebuild failure is FATAL — no fallback reload.

### Codegen for Go validator

The Go validator needs to know what objects to expect. This is handled by
codegen from the schema definition:

```
Schema definition → codegen → schema_generated.go
```

`schema_generated.go` contains:
- `GeneratedRequiredBaseChains` — input, forward, output
- `GeneratedRequiredHelperChains` — empty (all helpers are module-scoped)
- `GeneratedAllHelperChains` — ddos (4), portscan (1), botguard (1)
- `GeneratedRequiredSetsIPv4` / `GeneratedRequiredSetsIPv6` — core sets

**CI gate G3-4** verifies codegen is current: if `schema_generated.go` differs
from a fresh generation, the build fails.

---

## Required Kernel Objects

### Base chains (per family)

| Chain | Hook | Policy | Purpose |
|---|---|---|---|
| `input` | filter | **drop** | All inbound traffic processing |
| `forward` | filter | drop | Forward chain (typically empty) |
| `output` | filter | accept | Outbound traffic |

The input chain `drop` policy means: any packet not explicitly accepted is
dropped at ANCHOR_FINAL.

### Required sets (per family)

**IPv4:**

| Set | Type | Purpose |
|---|---|---|
| `whitelist_ipv4` | interval (auto-merge) | Trusted IPs/networks — bypass all restrictions |
| `blacklist_ipv4` | interval, timeout | Feed + geoban enforcement |
| `blacklist_manual_ipv4` | hash, timeout | Manual bans + LoginMon + portscan |
| `tcp_ports_in` | hash | Allowed inbound TCP service ports |
| `udp_ports_in` | hash | Allowed inbound UDP service ports |
| `ssh_ports` | inet_service | SSH listener ports for the set-driven brute-force rate-limit (`tcp dport @ssh_ports ct count`). As of v1.145: internal/derived (reconciled from SSH detection), TCP-only, not user-managed |

**IPv6:** Mirror structure with `_ipv6` suffix (except port sets, including `ssh_ports`, which keep the same name in both the `ip` and `ip6` tables). As of v1.145, `ssh_ports` is a required set in both families; a missing `ssh_ports` is a required-set validation failure.

### Helper chains (module-scoped)

| Chain | Module | Required when |
|---|---|---|
| `ddos_sanity` | DDoS | ENABLED (or residual) |
| `ddos_penalty` | DDoS | ENABLED (or residual) |
| `ddos_prefix` | DDoS | ENABLED (or residual) |
| `ddos_protection` | DDoS | ENABLED (or residual) |
| `portscan_detection` | Portscan | ENABLED (or residual) |
| `http_bot_guard` | BotGuard | ENABLED only |

Helper chains are NOT required for base PROTECTED state. They are required
only when their module is ENABLED. Absence when DISABLED is the correct
structural state.

A helper chain that exists but has **zero rules** is DEGRADED (B80-3,
finding VAL-CHAIN-004).

### Pipeline anchors (7, strict order)

| Anchor | Phase | Purpose |
|---|---|---|
| `ANCHOR_HYGIENE` | 0 | Packets entered pipeline |
| `ANCHOR_TRUSTED` | 1 | Passed sanity, entering trust phase |
| `ANCHOR_BAN` | 2 | Entering ban enforcement |
| `ANCHOR_ESTABLISHED` | 3 | Entering connection tracking |
| `ANCHOR_DETECT` | 4 | Entering detection phase |
| `ANCHOR_SERVICE` | 5 | Entering service admission |
| `ANCHOR_FINAL` | 6 | End of pipeline (default drop) |

Anchors are named counters with comment markers in the input chain.
They must be present in strict order. ANCHOR_FINAL must be last.

See [Firewall Anchor Architecture](Firewall-Anchor-Architecture) for the
full 7-phase packet flow.

---

## Go Validator

### What it does

The Go validator (`nftban validate`) reads the live kernel state via
`nft -j list ruleset` and verifies structural integrity.

| Check | What it verifies | Finding on failure |
|---|---|---|
| Table presence | `ip nftban` and `ip6 nftban` exist | VAL-TABLE-001 / VAL-TABLE-002 |
| Base chains | input, forward, output exist per family | VAL-CHAIN-001 |
| Helper chains | Module-scoped chains exist when ENABLED | VAL-CHAIN-002 |
| Chain content | Chains have > 0 rules (B80-3) | VAL-CHAIN-004 |
| Anchor presence | All 7 anchors exist | VAL-ANCHOR-001 |
| Anchor order | Anchors in correct sequence | VAL-ANCHOR-002 |
| ANCHOR_FINAL | Last anchor present | VAL-ANCHOR-003 (critical) |
| Set presence | Required sets exist per family | VAL-SET-001 |
| Service state | nftband daemon running | VAL-SERVICE-001 |
| Timer liveness | nftban timers active | VAL-TIMER-001 / VAL-TIMER-002 |
| Config-kernel consistency | ENABLED modules have kernel objects | VAL-CONS-001 |

### What it does NOT do

- Does not modify kernel state (pure read-only, zero side effects)
- Does not check rule content or correctness (only presence and count)
- Does not verify set membership (only set existence)
- Does not perform full shadowing analysis (best-effort via anchors)
- Does not read logs or journal (kernel snapshot only)

### Execution

```bash
nftban validate           # human-readable summary
nftban validate --json    # frozen JSON schema (M81-6)
```

Execution time: ~1ms. Exit codes: 0 = PROTECTED/IDLE, 1 = DEGRADED, 2 = DOWN.

---

## Named Counters

### Counter naming convention

Every counter name follows: `{scope}_{semantic}_{action}`

| Prefix | Meaning |
|---|---|
| `input_` | Counter on input chain |
| `output_` | Counter on output chain |
| `anchor_` | Pipeline phase marker |
| `total_` | Aggregation (DERIVED, not for module claims) |

| Suffix | Meaning | Evidence class |
|---|---|---|
| `_drop` | Packet dropped | ENFORCEMENT |
| `_accept` | Packet accepted | OBSERVATIONAL or ENFORCEMENT |
| `_exceeded` | Rate/limit exceeded | ENFORCEMENT |
| `_audit` | Logged for review | OBSERVATIONAL |

### Counter inventory (IPv4 — 31 counters)

**Enforcement (PRIMARY):**
`input_invalid_drop`, `input_blacklist_manual_drop`, `input_blacklist_drop`,
`input_ct_ssh_drop`, `input_ct_http_drop`, `input_ct_mail_drop`,
`input_syn_rate_exceeded`, `input_whitelist_accept` (bypass enforcement)

**Observational (SUPPORTING):**
`input_loopback_accept`, `input_established_accept`, `input_icmp_accept`,
`input_service_tcp_accept`, `input_service_udp_accept`,
`input_port_allow_tcp_accept`, `input_port_allow_udp_accept`

**Pipeline anchors (MARKER):**
`anchor_hygiene`, `anchor_trusted`, `anchor_ban`, `anchor_established`,
`anchor_detect`, `anchor_service`, `anchor_final`

**Aggregate (DERIVED — not for module claims):**
`total_input_accept`, `total_input_drop`

**IPv6** adds `input_syn_prefix_drop` (32 total). See
[Glossary §Counter Naming](Glossary-and-Vocabulary) for interpretation rules.

---

## Lifecycle Connection

The schema contract connects the install and operations phases:

1. **Installer** enforces the schema into the kernel (tables, chains, sets, anchors)
2. **Validator** verifies the kernel matches the schema after install and at runtime
3. **Timers** maintain data freshness (feeds, GeoIP) within the schema's enforcement sets
4. **Operations** use validator findings to diagnose and fix structural problems

The findings described below are used directly in operational procedures.
See [Security Operations Guide](Security-Operations-Guide) for real-world
diagnosis using these findings.

---

## Structural Validation Findings

| Code | Severity | Meaning | System impact |
|---|---|---|---|
| VAL-TABLE-001 | error | Table missing for one family | DEGRADED |
| VAL-TABLE-002 | critical | Both tables missing | DOWN |
| VAL-CHAIN-001 | error | Required base chain missing | DEGRADED |
| VAL-CHAIN-002 | error | Helper chain missing (module enabled) | DEGRADED |
| VAL-CHAIN-003 | error | Chain count dropped vs previous | DEGRADED |
| VAL-CHAIN-004 | error | Chain exists but has no rules (B80-3) | DEGRADED |
| VAL-ANCHOR-001 | error | Required anchor missing | DEGRADED |
| VAL-ANCHOR-002 | error | Anchor order incorrect | DEGRADED |
| VAL-ANCHOR-003 | critical | ANCHOR_FINAL missing | DOWN |
| VAL-ANCHOR-004 | error | Anchor truncated | DEGRADED |
| VAL-SET-001 | warn | Required set missing | DEGRADED |
| VAL-SYSTEM-001 | critical | nft command failed | DOWN |
| VAL-SYSTEM-002 | critical | nft returned empty output | DOWN |
| VAL-SYSTEM-003 | critical | Parse error | DOWN |

---

## Atomic Rebuild Safety

`nftban firewall rebuild` uses atomic operations:

1. Schema generated to temporary file
2. Go validator checks the generated schema
3. If valid: `nft -f` loads atomically (all rules or none)
4. If invalid: abort, existing ruleset preserved

Since v1.70.0, rebuild failure is **FATAL** — no fallback reload. If the
generated schema fails validation, the existing working ruleset is kept.

---

## Verification (MANDATORY)

```bash
# Check table structure
nft list tables
# Expected: "table ip nftban" and "table ip6 nftban"

# Check base chains
nft list table ip nftban | grep '^[[:space:]]*chain '
# Expected: input, forward, output + helper chains

# Check anchors
nft list chain ip nftban input | grep ANCHOR
# Expected: 7 anchors in order (HYGIENE through FINAL)

# Check set presence
nft list sets ip nftban | grep "set "
# Expected: whitelist, blacklist (both), port sets

# Run validator
nftban validate --json | jq '.status, .findings'
# status = "protected" or "idle" if healthy
# findings = [] if no issues

# Check codegen is current (CI gate G3-4)
go generate ./internal/validator/...
git diff --exit-code internal/validator/schema_generated.go
# Non-zero exit = codegen drift
```

---

## Limitations

- **Validator checks presence, not correctness.** A chain with rules is
  structurally PRESENT — the validator does not verify the rules are correct
  or effective.
- **No full shadowing analysis.** The validator checks anchor flow for gaps
  but does not perform rule-by-rule reachability analysis. A broad accept
  before a module jump could shadow the module without detection.
- **Schema generation is currently shell-based.** The schema contract is
  language-agnostic. Current implementation uses `nft_schema.sh`. Future
  versions will use Go. The contract, kernel objects,
  and validator checks are unchanged by this migration.
- **Codegen drift is possible.** If the schema definition changes without
  re-running codegen, `schema_generated.go` becomes stale. CI gate G3-4
  catches this.
