# Glossary & Vocabulary

> Type: Verification & Trust
> Scope: Canonical terminology for CLI, validator JSON, and wiki
> Authority: NFTBAN_VOCABULARY_REFERENCE v1.81 (FROZEN)
> Since: v1.81.0 · Last verified: v1.218.7

---

## Purpose

This page defines the authoritative vocabulary used across all NFTBan surfaces:

- CLI output (`nftban status`, `nftban health truth`)
- Validator JSON (`nftban-validate --json`)
- Wiki documentation

Every term on this page has one defined meaning. If any surface conflicts
with this vocabulary definition, the vocabulary specification
(`NFTBAN_VOCABULARY_REFERENCE_v1.81.md`) is authoritative and the conflicting
surface must be corrected.

### Casing convention

- **Wiki and documentation** use UPPERCASE symbolic form: PROTECTED, IDLE, DEGRADED, DOWN
- **CLI and JSON output** use lowercase string form: `"protected"`, `"idle"`, `"degraded"`, `"down"`

Both represent the same state. The casing difference is a surface convention,
not a semantic difference.

---

## Vocabulary Authority

The canonical vocabulary specification is:

- `NFTBAN_VOCABULARY_REFERENCE_v1.81.md` (primary authority, FROZEN)
- `CLI_OUTPUT_SPEC_v1.81.md` (CLI phrase mapping)
- `METRICS_CATALOG_v1.81.md` (counter definitions)
- `HEALTH_METRIC_DERIVATION_v1.81.md` (4-axis model, state derivation)

These documents override all wiki content on terminology conflicts.

---

## System-Level Health States

NFTBan reports one of four health states. These describe the **overall system**,
not individual modules.

| State | Exit Code | Meaning | Evidence Required |
|---|---|---|---|
| PROTECTED | 0 | All structural, runtime, and consistency axes pass. System is capable of enforcement. | Validator confirms all axes pass |
| IDLE | 0 | All axes pass but no relevant traffic observed in the current window. Not an error. | Validator confirms all axes pass + all enabled modules report zero traffic evidence |
| DEGRADED | 1 | One or more truth axes fail. System provides partial protection. | Validator reports at least one error-severity finding |
| DOWN | 2 | Critical structural or runtime failure. No viable protection. | Validator reports critical finding (missing tables, nft command failure) |

**Rules:**
- PROTECTED requires validator evidence. Never claim PROTECTED from structural presence alone.
- IDLE is exit 0. It is not an error. A quiet host with correct structure is IDLE.
- DEGRADED and DOWN require specific findings. Zero counters are NEUTRAL, not DEGRADED.
- Never default to PROTECTED from UNKNOWN. If state cannot be determined, report UNKNOWN.

---

## Module-Level States (4-Axis Model)

As of v1.81.0, every module is evaluated on four independent axes.
Module states describe **individual modules**, not the overall system.

### Config Axis

| State | Meaning | Does NOT mean |
|---|---|---|
| ENABLED | Feature turned on in configuration | Does NOT mean RUNNING, PRESENT, or ENFORCING |
| DISABLED | Feature turned off in configuration | Does NOT mean MISSING from kernel (residual objects may persist) |

### Structural Axis

| State | Meaning | Does NOT mean |
|---|---|---|
| PRESENT | Required kernel objects exist (tables, chains, sets, counters) | Does NOT mean functional or effective |
| MISSING | Required kernel objects do not exist | Does NOT mean disabled by intent (check config axis separately) |

**Note:** An object may exist with zero elements (e.g., an empty set or a
chain with no rules). This is not a distinct state — the object is structurally
PRESENT. Whether this constitutes a problem depends on context: an empty set
is valid IDLE for BotGuard (no bot traffic), but an empty helper chain is
DEGRADED (B80-3 — chain should have rules when module is ENABLED).

### Runtime Axis

| State | Meaning | Does NOT mean |
|---|---|---|
| RUNNING | Process/daemon is active (`systemctl is-active` reports `active`) | Does NOT mean effective or healthy |
| STOPPED | Process/daemon is not active (inactive, failed, dead, activating, deactivating, reloading) | Does NOT mean DOWN if kernel structure persists |
| ERROR | Runtime query itself failed (cannot determine state) | Never treat as STOPPED or RUNNING |

**Note:** DDoS and Portscan modules are kernel-only enforcement. They do not
require RUNNING daemon for packet-level protection. BotGuard and LoginMon are
daemon-dependent and require RUNNING for new protection actions.

### Effective Axis

| State | Meaning | Does NOT mean |
|---|---|---|
| ENFORCING | Module is taking protective action (drops, bans, bypasses). Requires positive kernel or runtime evidence: counter > 0, set population > 0, or verified kernel/journal evidence. | Does NOT mean the action was correct, optimal, or that the threat is neutralized |
| OBSERVING | Module is seeing traffic but has not yet taken protective action. Suspect/pending sets populated, or detection events logged. | Does NOT mean protection is active |
| IDLE | No relevant traffic observed. All counters at zero, all sets empty. | Does NOT mean broken or disabled. Zero is NEUTRAL. |

**Activity hierarchy (Rule 7):**
- ENFORCING implies ACTIVE (strongest evidence)
- OBSERVING implies ACTIVE (traffic seen, no action yet)
- IDLE is mutually exclusive with ACTIVE/OBSERVING/ENFORCING

**Effective axis precedence:** ENFORCING > OBSERVING > IDLE

A module cannot be both ENFORCING and IDLE, or both OBSERVING and IDLE.
The highest applicable state wins.

---

## Derived States

These appear in CLI and validator output but are not primary axis values.

| State | Meaning | Context |
|---|---|---|
| PRIMED | Enforcement data loaded (set populated) but no matching traffic observed yet | Blacklist: entries > 0, drops = 0 |
| LOADED | Data pipeline completed (sync success, data available for enforcement) | Feeds: sync succeeded, ranges loaded |
| STALE | Data exists but is older than its TTL | Feed data, GeoIP database older than threshold |
| UNKNOWN | State cannot be determined by any available method | Query failure, missing evidence |

**UNKNOWN propagation rule:**
- UNKNOWN must never be silently converted to PROTECTED
- UNKNOWN in any critical axis (structural, runtime) propagates to DEGRADED at system level
- UNKNOWN in the effective axis is treated as NEUTRAL (same as IDLE) — absence of evidence is not evidence of absence

---

## Evidence Classes

NFTBan uses evidence-based health derivation. Every claim about system state
must trace to one of these evidence classes.

| Class | Proves | Does NOT Prove |
|---|---|---|
| STRUCTURAL | Object exists in kernel (presence, availability) | Function, correctness, effectiveness |
| CONFIGURATIONAL | Feature is intended by configuration (operator intent) | Execution, runtime state |
| RUNTIME | Process or pipeline is operating (liveness) | Correctness of output |
| RUNTIME_INTEGRITY | NFTBan components running correctly and continuously | Protection effectiveness |
| OBSERVATIONAL | Traffic or events were seen (activity, flow) | Correctness of response |
| ENFORCEMENT | Action was taken that altered packet decision path | Attack was mitigated or threat neutralized |
| CONSISTENCY | Multiple truth sources agree (kernel, cache, CLI) | Any individual source is correct |
| DERIVED | Computed interpretation from other evidence (summaries, trends) | Primary truth (never authoritative alone) |

---

## Counter Interpretation Rules

### Rule 1: Zero is NEUTRAL

- Counter > 0 = POSITIVE evidence (something happened)
- Counter = 0 = NEUTRAL (proves nothing)

**Hard rule:** Zero counters must NEVER be interpreted as failure, degradation,
or absence of attacks without independent supporting evidence.

### Rule 2: Aggregates are not primary

`total_input_accept` and `total_input_drop` mix multiple semantic paths.
They cannot be used for module-level claims, protection claims, or
effectiveness claims. They can be used for traffic volume estimation and
anomaly detection only.

### Rule 3: Presence is not effectiveness

- Chain exists does NOT mean module is protecting
- Set exists does NOT mean enforcement is happening
- Counter nonzero does NOT mean correct module action
- Daemon running does NOT mean pipeline is functioning
- Rules loaded does NOT mean system is protected

### Rule 4: Enforcement includes accepts

Any rule that actively alters the packet decision path is ENFORCEMENT,
even if the result is an accept. The whitelist accept counter is
ENFORCEMENT because it bypasses restriction checks.

### Rule 5: Anchor counters prove pipeline continuity

Anchor counters are the ONLY counters that prove packet traversal through
pipeline phases, rule ordering correctness, and reachability (no shadowing).

If `anchor_hygiene > 0` but a later anchor = 0, the pipeline is structurally
broken between those phases.

---

## Truth Model

NFTBan derives health from a hierarchy of truth sources:

| Priority | Source | Role |
|---|---|---|
| 1 (highest) | **Kernel** (nftables) | Authoritative. What is actually enforcing. |
| 2 | **Validator** (Go binary) | Derived from kernel. Reads `nft -j list ruleset`. |
| 3 | **CLI** | Must reflect kernel or validator truth. Never computes independently. |
| 4 (lowest) | **Config files** | Operator intent only. Does NOT represent runtime state. |

**Invariant:** When truth sources disagree, kernel truth wins.

### Consistency rules

- Config ENABLED + kernel PRESENT = consistent (normal)
- Config ENABLED + kernel MISSING = mismatch (DEGRADED, finding VAL-CONS-001)
- Config DISABLED + kernel PRESENT = consistent (valid residual per Rule 8)
- Config DISABLED + kernel MISSING = consistent (expected)

### Rule 8: Residual kernel state

Config represents operator INTENT. Kernel may retain objects from a prior
enable. A module that is DISABLED in config but PRESENT in kernel is in a
valid residual state, NOT a consistency failure. DDoS and Portscan chains
commonly persist after disable because no rebuild occurred.

### Rule 9: Per-family aggregation

On dual-stack hosts: all required objects must be present in both IPv4 and
IPv6 families. Any object missing in either family = DEGRADED. On IPv4-only
hosts: only IPv4 objects are required. Family detection: check which nftban
tables exist (`table ip nftban` and/or `table ip6 nftban`).

---

## Counter Naming Conventions

### Prefixes

| Prefix | Meaning |
|---|---|
| `input_` | Counter on the input chain (inbound traffic) |
| `output_` | Counter on the output chain (outbound traffic) |
| `anchor_` | Pipeline phase boundary marker |
| `total_` | Aggregation counter (DERIVED class) |

### Suffixes

| Suffix | Meaning | Evidence Class |
|---|---|---|
| `_drop` | Packet was dropped | ENFORCEMENT |
| `_accept` | Packet was accepted | OBSERVATIONAL or ENFORCEMENT (context-dependent) |
| `_exceeded` | Rate or limit was exceeded | ENFORCEMENT |
| `_audit` | Traffic logged for review | OBSERVATIONAL |

### Naming pattern

Every counter name is parseable as: `{scope}_{semantic}_{action}`.

Example: `input_blacklist_drop` = input scope, blacklist semantic, drop action.

---

## Forbidden Terms

These terms MUST NOT appear in CLI output, validator JSON, or wiki pages:

| Banned Term | Why | Replace With |
|---|---|---|
| "active" (alone, as state) | Ambiguous: loaded? running? enforcing? | PRESENT + RUNNING, or ENFORCING, or OBSERVING (context-dependent) |
| "healthy" | Unmeasurable, no evidence standard | PROTECTED (with validator evidence) |
| "working" | Unmeasurable | Specific axis state (RUNNING, ENFORCING, etc.) |
| "OK" (in health context) | No evidence standard | PROTECTED or specific axis state |
| "rules loaded" (as protection claim) | STRUCTURAL does NOT equal PROTECTED | PRESENT (structural only) |
| "blocked" (without counter evidence) | Unverifiable claim | ENFORCING with counter reference |
| "all clear" | Absence of evidence is not evidence of absence | IDLE or omit |
| "no attacks detected" | Zero is NEUTRAL, not proof of safety | IDLE |
| "protecting your server" | PRESENT does NOT equal ENFORCING | Never use |
| "N threats blocked" | Aggregate, non-attributable | Show counter values with source labels |

---

## Forbidden Interpretations

These logical claims are NEVER valid in any NFTBan surface:

| Claim | Why It Is Wrong |
|---|---|
| "Accept counter high means system is safe" | Accept proves flow, not safety |
| "Drop counter high means attack mitigated" | Drops prove enforcement, not mitigation success |
| "Chain exists means module is active" | Presence does NOT equal effectiveness |
| "Daemon running means protection working" | Runtime does NOT equal enforcement |
| "No drops means no attacks" | Absence of evidence is not evidence of absence |
| "Counter = 0 means module broken" | Zero is NEUTRAL, not negative |
| "Total drops increased means security improved" | Aggregate has no semantic target |
| "Rules loaded means system protected" | STRUCTURAL does NOT equal PROTECTED |

---

## Verification (MANDATORY)

To verify that kernel vocabulary matches runtime state:

```bash
# Check overall health state
nftban-validate --json | jq '.status'
# Expected (lowercase in JSON): "protected", "idle", "degraded", or "down"

# Check module states
nftban health truth
# Shows 4-axis table per module

# Verify kernel structure directly
nft list tables
# Confirms table presence (STRUCTURAL evidence)

# Check a specific counter
nft list counter ip nftban input_blacklist_drop
# Counter > 0 = ENFORCEMENT evidence
# Counter = 0 = NEUTRAL (not failure)

# Check set population
nft list set ip nftban blacklist_manual_ipv4
# Elements > 0 = PRIMED or ENFORCING
# Elements = 0 = IDLE
```

---

## Vocabulary Version

Current vocabulary version: **1.1** (frozen as of v1.81.0, patched v1.82.0).

Changes to term definitions require a vocabulary version bump and explicit
migration notes. Adding a new term requires a spec update but not a version
bump. Removing or redefining an existing term requires a version bump.
No silent meaning changes are permitted.
