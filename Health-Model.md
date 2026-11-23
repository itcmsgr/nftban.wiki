# Health Model

> Type: Architecture
> Scope: How NFTBan derives system health from kernel evidence
> Since: v1.80.x (4-axis model formalized in v1.81.0)
> Authority: Go validator (`nftban validate`)
> Terminology: [Glossary & Vocabulary](Glossary-and-Vocabulary)

---

## Purpose

This page describes **how** NFTBan derives health states from evidence.
It is the logic engine that connects kernel observations to the system-level
states (PROTECTED, IDLE, DEGRADED, DOWN) and module-level states defined in
the [Glossary](Glossary-and-Vocabulary).

For term definitions, see the [Glossary](Glossary-and-Vocabulary).
This page does not redefine terms — it describes how they combine.

---

## Overview

NFTBan evaluates health through a **4-axis model**. Each enabled module is
checked on four independent axes. The overall system state is derived from
the worst-case result across all enabled modules.

```
                    ┌─────────────┐
                    │  Config     │  Is the module intended to be on?
                    │  axis       │  ENABLED / DISABLED
                    └──────┬──────┘
                           │ if DISABLED → skip module entirely
                           ▼
                    ┌─────────────┐
                    │  Structural │  Do the kernel objects exist?
                    │  axis       │  PRESENT / MISSING
                    └──────┬──────┘
                           │ if MISSING → DEGRADED
                           ▼
                    ┌─────────────┐
                    │  Runtime    │  Is the required daemon running?
                    │  axis       │  RUNNING / STOPPED / ERROR
                    └──────┬──────┘  (only for daemon-dependent modules)
                           │ if STOPPED → DEGRADED
                           ▼
                    ┌─────────────┐
                    │  Effective  │  Is the module taking action?
                    │  axis       │  ENFORCING / OBSERVING / IDLE
                    └──────┬──────┘
                           │
                           ▼
                    ┌─────────────┐
                    │  Module     │  Per-module contribution
                    │  result     │  to overall health
                    └─────────────┘
```

A fifth axis, **Consistency**, checks cross-source agreement (config vs kernel).
It is evaluated after all module evaluations and can override a module-level
PASS into a system-level DEGRADED finding. Consistency findings are collected
alongside module findings before overall status derivation.

---

## Evaluation Order

The validator evaluates axes in strict order. Early failures short-circuit
later checks.

```
1. Structural axis  → if CRITICAL failure → return DOWN (stop here)
2. Runtime axis     → collect DEGRADED findings
3. Effective axis   → per enabled module, collect findings
4. Consistency axis → config vs kernel agreement checks
5. Overall status   → derive from worst-case across all findings
```

This order matters: structural problems are detected before runtime checks,
and runtime checks before effective checks. A module with MISSING structure
never reaches the effective axis.

---

## Validator vs Watchdog (Boundary Clarification)

NFTBan has two independent monitoring systems. They answer different questions
and must not be confused.

| System | Question it answers | Inputs | Outputs |
|---|---|---|---|
| **Validator** | Is the firewall protecting correctly? | Kernel state (`nft -j list ruleset`), systemd, config | PROTECTED / DEGRADED / DOWN / IDLE |
| **Watchdog** | Is the daemon running within resource bounds? | `/proc`, Go runtime, nftables (netlink) | Pressure scores, operating modes |

**Key distinction:** The validator can report PROTECTED while the watchdog is
in DEGRADED mode. This is not a contradiction — it means the firewall is
enforcing correctly but the daemon is under resource pressure.

**The validator does not:** monitor CPU/memory/disk pressure; track daemon RSS
or goroutine count; adjust daemon behavior (workers, collection intervals); read
from the watchdog.

**The watchdog does not:** evaluate kernel health or module states; compute
PROTECTED/DEGRADED/DOWN/IDLE; interpret kernel counters or set populations;
override validator health conclusions.

Both systems produce Prometheus metrics on the daemon `/metrics` endpoint.
Validator health is at `nftban_schema_validation_status` and
`nftban_health_status`. Watchdog pressure is at `nftban_pressure_score{dim}`.

---

## Axis Evaluation Rules

### Structural Axis

The structural axis checks kernel object presence.

| Condition | Result |
|---|---|
| Both nftban tables present (ip + ip6, or active family only) | PASS |
| Either expected table missing | DOWN |
| All required base chains present | PASS |
| Any required base chain missing | DEGRADED |
| All required sets present (per family) | PASS |
| Any required set missing | DEGRADED |
| All 7 anchors present in correct order | PASS |
| Any anchor missing or misordered | DEGRADED |
| ANCHOR_FINAL missing | DOWN (pipeline incomplete) |
| Helper chain exists but has 0 rules | DEGRADED (B80-3) |
| Helper chain missing when module DISABLED | PASS (valid absence) |
| Helper chain missing when module ENABLED | DEGRADED |

### Runtime Axis

The runtime axis checks daemon liveness. Only applies to daemon-dependent
modules (BotGuard, LoginMon).

| Condition | Result |
|---|---|
| nftband RUNNING | PASS |
| nftband STOPPED → BotGuard, LoginMon | DEGRADED (daemon required for new protection actions) |
| nftband STOPPED → DDoS, Portscan | PASS (kernel-only enforcement continues without daemon) |
| nftband ERROR | DEGRADED (cannot determine state) |

Kernel-only modules (DDoS, Portscan) do not require the daemon for enforcement.
Their kernel rules continue protecting even when nftband is STOPPED.

### Effective Axis

The effective axis checks whether the module is taking action. Evidence
varies per module.

| Module | ENFORCING evidence | IDLE evidence |
|---|---|---|
| BotGuard | Ban/grey/emergency set > 0 elements | All sets empty (NEUTRAL) |
| DDoS | Any DDoS drop counter > 0 | All counters = 0 (NEUTRAL) |
| Portscan | No counter exists (structural only) | Always IDLE from validator |
| LoginMon | Journal `[EVENT] banned` | No events (NEUTRAL) |
| Blacklist (manual) | `input_blacklist_manual_drop` > 0 | Counter = 0 (NEUTRAL) |

**Zero-is-neutral rule:** Counter = 0 or set empty = NEUTRAL. Never interpreted
as failure. A recently rebuilt host has all counters at zero — this is valid
IDLE, not DEGRADED.

### Consistency Axis

The consistency axis checks cross-source agreement after all module evaluations.

| Condition | Result |
|---|---|
| Config ENABLED + kernel PRESENT | PASS |
| Config ENABLED + kernel MISSING | DEGRADED (VAL-CONS-001) |
| Config DISABLED + kernel PRESENT | PASS (valid residual) |
| Config DISABLED + kernel MISSING | PASS (expected) |

**Residual state:** A module disabled in config but still present in kernel is
in a valid residual state. Kernel objects persist from a prior enable. This is
NOT a consistency failure.

---

## Overall Status Derivation

### Precedence

```
DOWN > DEGRADED > IDLE > PROTECTED
```

The worst-severity finding across all enabled modules, system checks, and
consistency checks determines the final state. A single CRITICAL finding
produces DOWN regardless of all other results.

### Algorithm

```
1. If any CRITICAL finding exists             → DOWN (immediate, no further evaluation)
2. If any ERROR finding exists                → DEGRADED
3. If all families are fully validated:
   a. If all enabled modules are IDLE         → IDLE
   b. Otherwise                               → PROTECTED
4. If any family has structural problems      → DEGRADED
```

**Note:** PROTECTED means the system is capable of enforcement — it does not
require active enforcement to be happening. A system with all axes passing
and at least one module not IDLE is PROTECTED. A system with all axes passing
and all modules IDLE is IDLE. Both are exit 0.

### Module Contribution

| Module state | Contribution to overall |
|---|---|
| DISABLED | Excluded entirely (no contribution) |
| All axes PASS + ENFORCING | PROTECTED |
| All axes PASS + OBSERVING | PROTECTED |
| All axes PASS + IDLE | IDLE |
| Any axis FAIL | DEGRADED (finding emitted) |
| All modules DISABLED | PROTECTED (base firewall only) |

**Important:** A system where all modules are DISABLED is PROTECTED (not
DEGRADED). The base nftables firewall (anchor pipeline, default drop policy,
connection tracking, whitelist bypass) provides baseline enforcement
independent of any module. Modules are additive enhancements — their absence
reduces capability but does not remove protection. A host with all modules
disabled still drops invalid packets, enforces connection limits via the
base schema, and applies the default drop policy at ANCHOR_FINAL.

---

## Daemon Dependency Model

Not all modules require the daemon. This affects how STOPPED daemon state
propagates.

| Module | Daemon required? | When daemon STOPPED |
|---|---|---|
| BotGuard | YES — daemon scores and populates sets | DEGRADED (no new classifications) |
| LoginMon | YES — daemon parses logs and issues bans | DEGRADED (no new bans possible) |
| DDoS | NO — kernel rules are self-contained | Unaffected (kernel continues enforcing) |
| Portscan | NO — kernel chain is self-contained | Unaffected (kernel continues enforcing) |

When the daemon stops:
- Existing kernel bans (timeout sets) **continue enforcing** for all modules
- No **new** bans can be issued by BotGuard or LoginMon
- DDoS rate limits and connection limits **continue working** without daemon
- The system is DEGRADED, not DOWN (kernel protection persists)

---

## Per-Module Truth Tables

These tables show the exact state derivation for each module. The Go validator
implements these tables directly.

### BotGuard (daemon-dependent, set-based evidence)

| Config | Structural | Runtime | Effective | System Contribution |
|---|---|---|---|---|
| DISABLED | — | — | — | skip |
| ENABLED | PRESENT | RUNNING | ENFORCING | PROTECTED |
| ENABLED | PRESENT | RUNNING | OBSERVING | PROTECTED |
| ENABLED | PRESENT | RUNNING | IDLE | IDLE |
| ENABLED | PRESENT | STOPPED | — | DEGRADED |
| ENABLED | MISSING | — | — | DEGRADED |

### DDoS (kernel-only, counter-based evidence)

| Config | Structural | Runtime | Effective | System Contribution |
|---|---|---|---|---|
| DISABLED | — | — | — | skip |
| DISABLED | PRESENT (residual) | — | ENFORCING | informational only |
| ENABLED | PRESENT (rules > 0) | — | ENFORCING | PROTECTED |
| ENABLED | PRESENT (rules > 0) | — | IDLE | IDLE |
| ENABLED | PRESENT (rules = 0) | — | — | DEGRADED (empty chain) |
| ENABLED | MISSING | — | — | DEGRADED |

**Residual enforcement:** When DDoS is DISABLED but chains persist in kernel,
traffic is still being rate-limited. This is valid — config lags kernel reality.
The validator reports this as informational, not DEGRADED.

### Portscan (kernel-only, no counter evidence)

| Config | Structural | Runtime | Effective | System Contribution |
|---|---|---|---|---|
| DISABLED | — | — | — | skip |
| ENABLED | PRESENT (rules > 0) | — | IDLE (always) | PROTECTED or IDLE |
| ENABLED | PRESENT (rules = 0) | — | — | DEGRADED (empty chain) |
| ENABLED | MISSING | — | — | DEGRADED |

**Known limitation:** Portscan has no dedicated kernel counter. The validator
cannot distinguish ENFORCING from IDLE for this module. Effective state is
reported as IDLE due to lack of observable evidence — this represents
"no measurable activity," not confirmed inactivity. The chain may be actively
dropping portscan traffic, but without a counter there is no kernel evidence
to prove it. Real enforcement evidence requires kernel log parsing which is
outside the validator's scope.

### LoginMon (daemon-dependent, journal-based evidence)

| Config | Structural | Runtime | Effective | System Contribution |
|---|---|---|---|---|
| DISABLED | — | — | — | skip |
| ENABLED | PRESENT | RUNNING | ENFORCING | PROTECTED |
| ENABLED | PRESENT | RUNNING | OBSERVING | PROTECTED |
| ENABLED | PRESENT | RUNNING | IDLE | IDLE |
| ENABLED | PRESENT | STOPPED | — | DEGRADED |

LoginMon shares the manual blacklist kernel set with operator `nftban ban`
commands. The `input_blacklist_manual_drop` counter cannot distinguish
LoginMon bans from operator bans. Per-source attribution requires daemon
journal evidence.

### Blacklist (composite: manual + feeds + geoban)

Blacklist does not follow the standard 4-axis model. It is split by source.

**Manual blacklist:**

| Set exists | Elements > 0 | Drops > 0 | State |
|---|---|---|---|
| YES | YES | YES | ENFORCING |
| YES | YES | NO | PRIMED (awaiting traffic) |
| YES | NO | — | IDLE |
| NO | — | — | DEGRADED |

**Feeds:**

| Feeds configured | Sync status | State |
|---|---|---|
| YES | Sync success, data loaded | LOADED |
| YES | Sync failed | DEGRADED |
| YES | Data stale (mtime > TTL) | STALE |
| NO | — | DISABLED |

**GeoBan:**

| Config | Database | State |
|---|---|---|
| ENABLED | Present + fresh | LOADED |
| ENABLED | Missing or empty | STALE (finding emitted) |
| ENABLED | Stale (> 45 days) | STALE |
| DISABLED | — | DISABLED |

As of v1.237.0 the "Database" column is the GeoIP lookup database
(`dbip-country-lite.mmdb`), not the GeoBan country files. A missing country file is not
reported here (check `nftban geoban list`), and a database warning does not by itself
mean GeoBan blocking stopped. Country coverage is IPv4 only. Planned for v1.239 (not
released): per-country, per-family checks of the country files, with a separate result
for the GeoIP database. See [GeoIP Database Guide › GeoBan health](GeoIP-Database-Guide#geoban-health-what-m81-3-checks-today).

**Shared counter rule:** `input_blacklist_drop` is shared between feeds and
geoban. It proves "blacklist-family enforcement is happening" but cannot
attribute enforcement to feeds or geoban individually.

---

## Findings

The validator emits findings with stable codes for automation.

| Code | Severity | Meaning |
|---|---|---|
| VAL-TABLE-001 | error | Table missing for one family |
| VAL-TABLE-002 | critical | Both tables missing |
| VAL-CHAIN-001 | error | Required chain missing |
| VAL-CHAIN-004 | error | Chain exists but has no rules |
| VAL-ANCHOR-001 | error | Required anchor missing |
| VAL-ANCHOR-003 | critical | ANCHOR_FINAL missing |
| VAL-SET-001 | warn | Required set missing |
| VAL-SERVICE-001 | error | nftband daemon not running |
| VAL-CONS-001 | error | Config/kernel mismatch |
| VAL-GEOBAN-001 | warn | GeoIP lookup database missing, empty or older than 45 days (not a check of the GeoBan country files) |
| VAL-SYSTEM-001 | critical | nft command failed |

Findings map to status: any CRITICAL finding → DOWN. Any ERROR finding → DEGRADED.
WARN findings alone do not change status.

---

## Firewall-transition health — inspecting and clearing a resolved alarm

As of v1.192.1, NFTBan records harm-keyed firewall-transition health in
`/var/lib/nftban/state/firewall_transition_health.json` (cumulative counters
`floor_breach_count`, `service_port_breach_count`,
`table_absent_while_committed_count`). A non-zero counter surfaces in `nftban health`
and `nftban status`:

```
Firewall Transition (CRITICAL):
  [CRITICAL] FW-TRANSITION-HEALTH: floor_breach=1
```

These counters are **cumulative** — each records that a management-floor /
service-port / table-absent condition was observed *during a past firewall
transition* (e.g. a non-atomic rebuild window). The counter does not
auto-decrement, so a single historical transient leaves the alarm latched even
after the live floor is fully restored.

As of v1.198.2 the operator verdict reflects an active transition alarm:
`nftban health` reads `Upgrade readiness: PASS_WITH_WARN` / `Action needed: WARN`
and `nftban status` qualifies its Health roll-up — the headline no longer reads
clean (`PASS`/`NONE`/green) beside a `CRITICAL` transition line. Runtime protection
may still read `PROTECTED`: the transition alarm is a health/observability signal,
not a current enforcement failure.

### Inspect

```bash
nftban firewall transition-health status
```

### Clear a RESOLVED alarm (the safe, ban-preserving path)

If the underlying condition is resolved — the live management floor (loopback,
established/related, and the SSH port) is present — acknowledge the alarm:

```bash
nftban firewall transition-health ack
```

`ack` zeroes the cumulative counters **only after a live probe verifies the
management floor is intact**. It writes through the same product state-writer the
daemon uses — it does **not** touch the nftables ruleset or any ban set, so **bans
are preserved** and the prior anomaly timestamp is kept for audit. A clean
`nftban firewall rebuild` clears a resolved alarm the same way (the rebuild
re-bases the ruleset and resets the counters on a verified-clean floor).

### Safety

- `ack` **refuses** if a current breach still exists (the live floor is not
  intact). Restore the floor first with `nftban firewall rebuild`, then retry.
- **Do NOT** run `nftban firewall reset --force` merely to clear a resolved
  transition alarm. `reset --force` flushes all sets and **drops every ban**. The
  `ack` path is the proportionate, ban-preserving way to clear a resolved alarm.

---

## Verification (MANDATORY)

```bash
# View the full 4-axis health table
nftban health truth

# View as JSON (frozen schema)
nftban health truth --json

# View raw validator output
nftban validate --json | jq '.status, .modules, .consistency, .findings'

# Verify a specific module state
nftban validate --json | jq '.modules.botguard'
# Expected: {"config":"enabled","structural":"present","runtime":"running","effective":"idle"}

# Check findings
nftban validate --json | jq '.findings[]'
# Empty array = no issues. Each finding has code + severity + message.
```

---

## Limitations

- **Portscan:** No dedicated kernel counter. Effective state reported as IDLE due to lack of observable evidence.
- **LoginMon effective:** Validator uses point-in-time snapshot. Journal event
  queries for ENFORCING/OBSERVING evidence are outside current validator scope.
- **Shared counters:** `input_blacklist_drop` cannot attribute to feeds vs geoban.
  `input_blacklist_manual_drop` cannot attribute to LoginMon vs operator bans.
- **Grace window:** No 30-second grace for daemon restart transitions. A snapshot
  during restart may show transient DEGRADED.
- **Set element counting:** Requires per-set `nft -j list set` queries (one exec
  per set). Currently covers enforcement-critical sets only.

### Health vs Pressure

The health model described on this page covers **protection correctness**.
It does not cover runtime resource management. For pressure monitoring,
operating modes (NORMAL/DEGRADED/SURVIVAL), server profiles, and adaptive
behavior under load, see [Watchdog & Profiles](Watchdog-and-Resource-Profiles).

A system can be simultaneously:
- PROTECTED (validator) + NORMAL (watchdog) — healthy and running well
- PROTECTED (validator) + DEGRADED (watchdog) — protecting but under pressure
- DEGRADED (validator) + NORMAL (watchdog) — structure broken but resources OK
- DOWN (validator) + SURVIVAL (watchdog) — both systems report problems
