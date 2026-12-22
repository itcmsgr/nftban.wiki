# CLI Commands Reference

> Type: CLI Command (comprehensive reference)
> Scope: Complete command index (generated from `commands.registry.yml`), plus
> in-depth sections on the truth-critical commands with trust levels and truth boundaries
> Since: v1.80.x
> Terminology: [Glossary & Vocabulary](Glossary-and-Vocabulary)

---

## Purpose

This page defines what each CLI command does, where its data comes from,
and what it is allowed to claim. The CLI is a presentation layer for
kernel-derived truth and operational actions — for truth-critical commands
(status, health, validate), it renders the Go validator's output and must
not compute health independently.

### Command categories

| Category | Examples | Scope |
|---|---|---|
| **Truth commands** | `status`, `health`, `validate` | Read and present kernel-derived state |
| **Module inspection** | `ddos status`, `botguard status`, `login status` | Per-module state display |
| **Action commands** | `ban`, `unban`, `firewall rebuild` | Write to kernel sets or reload schema |
| **Data pipeline** | `feeds update`, `geoban refresh`, `geoip update` | External data management |
| **Infrastructure** | `config show`, `watchdog status`, `services` | System and service information |
| **Diagnostics** | `support`, `smoke`, `selftest` | Read-only evidence collection and verification |

For the health derivation model, see [Health Model](Health-Model).
For term definitions, see [Glossary](Glossary-and-Vocabulary).
For module-specific behavior, see individual module pages.
For what the validator can and cannot observe, see [Known Limitations](Known-Limitations-and-Validation-Scope).

---

## Trust Level Classification

Every command is classified by trust level based on its data source:

| Trust Level | Data Source | Meaning |
|---|---|---|
| **KERNEL-BACKED** | Kernel-derived via Go validator (`nftban validate --json`) | Derived from nftables kernel state. Authoritative for health interpretation. |
| **DERIVED** | Computed from kernel + config + daemon state | Accurate but one step removed from kernel. |
| **CONFIG-ONLY** | Config files (`/etc/nftban/conf.d/`) | Operator intent. Does NOT reflect runtime state. |
| **PRESENTATION** | Formatting, UX display, orchestration | No truth claim. Informational only. |

**Rule:** A command at a lower trust level must never claim truth that
belongs to a higher trust level. A CONFIG-ONLY command must not say
"module is ENFORCING" — only KERNEL-BACKED commands can make that claim.

**Override prohibition:** A DERIVED or CONFIG-ONLY command must not override
or contradict KERNEL-BACKED truth under any condition. If the validator says
DEGRADED, no other command may display PROTECTED.

---

## CLI ↔ Validator Alignment Rule

CLI output must match `nftban validate --json` for all truth fields.
Any mismatch between CLI text and validator JSON is a bug (INV-CONS-001).

| CLI shows | Must match validator field |
|---|---|
| Overall protection state | `.status` |
| Module config state | `.modules.{mod}.config` |
| Module structural state | `.modules.{mod}.structural` |
| Module runtime state | `.modules.{mod}.runtime` |
| Module effective state | `.modules.{mod}.effective` |
| Findings | `.findings[]` |
| Consistency | `.consistency.kernel_vs_validator` |

---

## Primary Commands

### `nftban status`

> Trust Level: KERNEL-BACKED (protection state from Go validator)
> + DERIVED (service details, timer schedule)
> + PRESENTATION (formatting, banner)

**What it does:** Displays overall system status including protection state,
services, modules, timers, and operational summary.

**Version-sensitive behavior:**

| Change | Version | PR | Type |
|---|---|---|---|
| Validator is sole authority for protection state — shell no longer overrides PROTECTED→DEGRADED independently | v1.83.0 | #389 | Safety/truth-boundary |
| Validator JSON cached in-process — single binary call serves status + banner + render | v1.83.0 | #393 | Performance |
| All systemctl `is-active` queries batched into single call (~35→1) | v1.83.0 | #394 | Performance |
| Timer liveness checked by Go validator (VAL-TIMER-001/002) — shell timer count check removed | v1.83.0 | #388 | Safety/truth-boundary |
| Legacy fallback emits deprecation warning when Go binary missing | v1.83.0 | #391 | Safety |

**Truth mapping:**

| Output field | Source | Trust Level |
|---|---|---|
| Protection state (PROTECTED/DEGRADED/DOWN) | Go validator `.status` (sole authority since v1.83.0, PR #389) | KERNEL-BACKED |
| Daemon state | Primary: Go validator `.service_state.nftband`. Secondary: batch systemctl query for UX detail (v1.83.0, PR #394). | KERNEL-BACKED |
| Timer status + schedule | `systemctl show` per timer (UX detail only — liveness checked by validator since v1.83.0, PR #388) | DERIVED |
| Module presence (DDoS, Portscan, BotGuard) | Go validator `.modules.*` via cached JSON (v1.83.0, PR #393) | KERNEL-BACKED |
| Config divergence hint | Go validator `.findings[]` (VAL-CONS-001) | KERNEL-BACKED |
| Rule count | `nft -a list table` (independent query) | DERIVED |
| Feature status (GUI, Pro, metrics) | Batch systemctl (v1.83.0, PR #394) | PRESENTATION |

**What it MUST claim:**
- Protection state exactly as the validator reports it
- DEGRADED with finding-based reason code when validator says degraded

**What it MUST NOT claim:**
- PROTECTED when validator says DEGRADED or DOWN
- Module-specific enforcement from shared counters
- "All systems healthy" or "No attacks detected"

**Incorrect output example:**
```
Protection: PROTECTED
  DDoS: ENABLED (42 threats blocked)     ← wrong: "threats blocked" is interpretation
  LoginMon: ACTIVE (protecting SSH)       ← wrong: "ACTIVE" banned, "protecting" overclaim
```

**Correct output example:**
```
Protection: PROTECTED
  DDoS: ENABLED, Present, Enforcing (syn_rate: 927 packets)
  LoginMon: Enabled, Running, Idle (0 events/1h)
```

**Exit codes:** 0 = PROTECTED or IDLE, 1 = DEGRADED, 2 = DOWN

---

### `nftban health`

> Trust Level: KERNEL-BACKED (reads Go validator directly)

**What it does:** Displays the 4-axis health truth table per module.
This is the primary operator health surface since v1.83.

**Version-sensitive behavior:**

| Change | Version | PR | Type |
|---|---|---|---|
| Default `nftban health` changed from 51-check shell scan to Go-backed 4-axis truth table | v1.83.0 | #390 | Semantic |
| Old 51-check scan moved to `nftban health diagnostics` | v1.83.0 | #390 | Semantic |
| Argument leak fixed — `--json` no longer corrupts `--auto-heal` or `--quiet` forwarding | v1.83.0 | #392 | Safety |
| Fallback to diagnostics when Go binary missing emits deprecation warning | v1.83.0 | #391 | Safety |
| Schema version guard warns if validator binary version mismatches expected | v1.83.0 | #391 | Safety |

**Subcommands:**

| Subcommand | What it does | Trust Level |
|---|---|---|
| `nftban health` (default) | 4-axis truth table from Go validator | KERNEL-BACKED |
| `nftban health truth` | Explicit alias for default truth view | KERNEL-BACKED |
| `nftban health --json` | Canonical JSON output (frozen schema subset) | KERNEL-BACKED |
| `nftban health json` | Alias for `--json` (same output) | KERNEL-BACKED |
| `nftban health diagnostics` | 51 environment checks (shell) | DERIVED |
| `nftban health diagnostics --auto-heal` | Environment checks + auto-fix | DERIVED + side effects |
| `nftban health summary` | One-line summary | DERIVED |

**Canonical forms:** `nftban health` (text truth) and `nftban health --json`
(JSON truth). `truth` and `json` are convenience aliases — they produce
identical output to the canonical forms.

**Truth mapping (default/truth subcommand):**

| Output field | Source | Trust Level |
|---|---|---|
| Overall state | Go validator `.status` | KERNEL-BACKED |
| Daemon state | Go validator `.service_state.nftband` | KERNEL-BACKED |
| Consistency | Go validator `.consistency` | KERNEL-BACKED |
| Per-module config/structural/runtime/effective | Go validator `.modules.*` | KERNEL-BACKED |
| Blacklist sub-states | Go validator `.modules.blacklist.*` | KERNEL-BACKED |
| Findings | Go validator `.findings[]` | KERNEL-BACKED |

**What it MUST NOT do:**
- Compute health independently (it reads validator output, never derives)
- Soften or reinterpret a DEGRADED/DOWN verdict
- Show "OK" or "healthy" in health context

**Diagnostics vs truth boundary:**
- `nftban health` = truth (Go validator, read-only, no side effects)
- `nftban health diagnostics` = environment audit (shell, checks permissions/binaries/integrations)
- These are distinct responsibilities. Diagnostics cannot override truth.

---

### `nftban validate`

> Trust Level: KERNEL-BACKED (this IS the validator)

**What it does:** Reads kernel state via `nft -j list ruleset`, evaluates
4-axis health per module, checks consistency, and emits findings.

**Version-sensitive behavior:**

| Change | Version | PR | Type |
|---|---|---|---|
| Timer liveness check added (VAL-TIMER-001 if zero timers, VAL-TIMER-002 if critical timers missing) | v1.83.0 | #388 | Semantic |
| Schema version bumped to 1.83.0 | v1.83.0 | #388 | Schema |

**Usage:**

| Invocation | Output |
|---|---|
| `nftban validate` | Human-readable summary |
| `nftban validate --json` | Frozen JSON schema (M81-6) |

**This is the single source of truth for derived health state.** All other
commands that report health must read from this binary's output. Since v1.83.0
(PR #389), no shell command may override or contradict the validator's verdict.

**JSON schema version:** `1.83.0` (frozen per M81-6)

**Exit codes:** 0 = PROTECTED or IDLE, 1 = DEGRADED, 2 = DOWN

**Finding codes added in v1.83.0:**

| Code | Severity | Meaning |
|---|---|---|
| VAL-TIMER-001 | error | Zero nftban timers active |
| VAL-TIMER-002 | warn | Timer query failed |

---

### `nftban validate` — output contract

> Trust Level: KERNEL-BACKED (delegates to Go validator via shell shim)

**What it does:** Shell wrapper that calls `validate_structure()` which
delegates to the Go validator binary.

**Truth mapping:**

| Output field | Source | Trust Level |
|---|---|---|
| Structural validation result | Go validator | KERNEL-BACKED |
| Finding codes | Go validator findings | KERNEL-BACKED |

---

## Module Commands

### `nftban ddos status`

> Trust Level: KERNEL-BACKED + CONFIG-ONLY

| Output field | Source | Trust Level |
|---|---|---|
| ENABLED/DISABLED | Config file | CONFIG-ONLY |
| Chain presence | `nft list chain` | KERNEL-BACKED |
| Counter values | `nft list counter` | KERNEL-BACKED |

**Must NOT claim:**
- "X attacks blocked" (counter value is packet-level evidence, not attack classification)
- Interpretation of intent beyond kernel evidence

---

### `nftban botguard status`

> Trust Level: KERNEL-BACKED + DERIVED

| Output field | Source | Trust Level |
|---|---|---|
| ENABLED/DISABLED | Config file | CONFIG-ONLY |
| Set element counts | `nft list set` per set | KERNEL-BACKED |
| Chain presence | `nft list chain` | KERNEL-BACKED |
| Daemon module registration | Journal query | DERIVED |

**Must NOT claim:** "Bots blocked" without set population evidence.
Empty sets = IDLE, not broken.

---

### `nftban portscan status`

> Trust Level: KERNEL-BACKED (structure) + DERIVED (detection history)

| Output field | Source | Trust Level |
|---|---|---|
| ENABLED/DISABLED | Config file | CONFIG-ONLY |
| Chain presence | `nft list chain` | KERNEL-BACKED |
| Recent detections | Kernel log / portscan log | DERIVED |

**Must NOT claim:** "Port scans blocked" — no dedicated counter exists.
Chain logs traffic; detection and banning are userspace operations.

---

### `nftban login enable` / `disable`

As of v1.237.0 these write the setting files and do not apply the change; restart the
daemon with `systemctl restart nftband` (allowed for the `nftban` group by the packaged
polkit rule, as of v1.240.0; a reload does not reconfigure LoginMon).
`disable` can report success without writing `LOGIN_ENABLED` on a host without
`conf.d/login/main.conf.local`; see [Login Monitoring](Login-Monitoring#cli-commands).

**As of v1.238.4 (#1500):**
- `nftban login enable` / `disable` write `LOGIN_ENABLED`, creating
  `conf.d/login/main.conf.local` when it does not exist.
- They restart `nftband` (a reload does not apply module changes) and report success only
  when `nftband` confirms the module state.
- With `nftband` stopped, `disable` saves the setting and `enable` fails.
- Existing bans are not changed by either command.

### `nftban login status`

> Trust Level: CONFIG-ONLY + service state (as of v1.237.0)

| Output field | Source | Trust Level |
|---|---|---|
| Enabled, Monitoring (SSH/SU/SUDO/Console) | `conf.d/login_alert.conf[.local]` — login **alert** keys, not `LOGIN_ENABLED` | CONFIG-ONLY |
| Daemon running | `systemctl is-active nftband` | DERIVED |
| Mail services, Active Mode | shell engine detection, not the daemon | DERIVED |
| Log File | `NFTBAN_LOGIN_ALERT_LOG` line count | DERIVED |

For the daemon's detection mode, tracked IPs, detections and bans, use
`nftban login stats` (daemon IPC `modules`). For LoginMon enablement, check
`LOGIN_ENABLED` and the journal line `Module disabled in config`.

**Must NOT claim:** Enforcement from `input_blacklist_manual_drop` counter
alone — it is shared with operator bans and portscan bans.

---

## Ban / Unban Commands

### `nftban ban <ip> [--timeout SECONDS]`

> Trust Level: KERNEL-BACKED (writes to kernel set)

As of v1.237.0 (`cmd_ban.sh`). Requires root.

```bash
nftban ban <ip> [--reason "TEXT"] [--timeout SECONDS] [--source SOURCE] [--dry-run] [--yes] [--async|--wait] [--json]
nftban ban --file <path> [--reason "TEXT"] [--timeout SECONDS] [--source SOURCE]
```

- Without `--timeout` the ban is **permanent** and the command asks for confirmation
  (`--yes` skips it). With `--timeout SECONDS` it expires.
- One address per command; a second positional address is rejected. Use `--file` for
  bulk bans (one address per line, `#` comments allowed).
- By default the command waits for kernel-set confirmation (`--wait`); `--async`
  returns after sending the request to the daemon.

**What it does:** Adds the IP to `blacklist_manual_ipv4/ipv6`.

| Action | Evidence |
|---|---|
| IP added | `nft list set ip nftban blacklist_manual_ipv4` shows entry |
| IP enforced | `input_blacklist_manual_drop` counter increments on matching traffic |

### `nftban unban <ip>`

> Trust Level: KERNEL-BACKED (removes from kernel set)

```bash
nftban unban <ip> [--json] [--compact] [--yes]
```

Removes the address from the kernel sets and from `blacklist.d` files (the supported
removal path; see [Blacklist & Threat Intelligence](Blacklist-and-Threat-Intelligence)).

---

## Feed / GeoBan Commands

### `nftban feeds list`

> Trust Level: CONFIG-ONLY + DERIVED

| Output field | Source | Trust Level |
|---|---|---|
| Configured feeds, enabled state | `conf.d/feeds.conf` + `nftban.conf.local` (`FEED_*` variables) | CONFIG-ONLY |
| Entry count per feed | line count of `/var/lib/nftban/feeds/<name>.txt` | DERIVED (local file, not the kernel set) |
| Interval | `FEED_<NAME>_INTERVAL` (display only; one daily timer refreshes all feeds) | CONFIG-ONLY |

As of v1.237.0. Kernel truth: `nft list set ip nftban blacklist_ipv4` (shared with GeoBan).

**Must NOT claim:** "Feeds are blocking threats" — shared counter, no attribution.

### `nftban geoban status`

> Trust Level: CONFIG-ONLY + DERIVED

| Output field | Source | Trust Level |
|---|---|---|
| ENABLED/DISABLED | Config file | CONFIG-ONLY |
| GeoIP database status | File existence + mtime | DERIVED |
| Countries configured | `/etc/nftban/geoban.d/50-ban-*.conf` files | CONFIG-ONLY |

**Must NOT claim:** "Countries blocked" — shared counter with feeds.

---

## Infrastructure Commands

### `nftban firewall rebuild`

> Trust Level: KERNEL-BACKED (generates schema, validates, loads atomically)

**What it does:** Regenerates the full nftables schema and loads it atomically.

**Invariant:** If validation fails, the existing ruleset is preserved.
No partial state.

**As of v1.238.4 (#1536).** After the schema load, the rebuild re-applies the
DDoS, PortScan and BotGuard rules by running each module's re-apply as a child process.
- A failed re-apply is named in the final status line:
  `Final status: <STATUS> (firewall checks passed; module re-apply FAILED: portscan)`
  instead of `(all checks passed)`.
- An operator rebuild then exits with status 1 and prints `REBUILD INCOMPLETE: …` for
  each failed module with the command that shows the reason (`nftban ddos reload`,
  `nftban portscan reload` or `nftban botguard apply`).
- Rebuilds run by the installer or by `nftban update apply` keep exit status 0 and
  their result record.
- The child processes now receive every helper function they call. In the
  unpublished v1.238.1 candidate, a PortScan re-apply after a mode switch failed with
  `_nftban_module_central_wins: command not found` while the rebuild reported
  `all checks passed` and exit status 0.

```bash
nftban firewall rebuild; echo "rc=$?"
```

### `nftban check <ip|port>`

> Trust Level: KERNEL-BACKED

**What it does:** Checks if a specific IP or port is allowed/blocked by
tracing it through the kernel ruleset.

### `nftban search <ip|port>`

> Trust Level: KERNEL-BACKED

**What it does:** Reports which kernel set an IP (or port) falls in —
`whitelist`, `blacklist (manual)`, or `blacklist` — using CIDR-containment
matching. Read-only; never changes state. Flags: `--json`, `--no-interactive`.

```bash
nftban search 203.0.113.100
nftban search 2001:db8::1
nftban search 203.0.113.0/24
nftban search 203.0.113.100 --json
```

For the full forensic workflow (which module banned an IP, `bans.log` fields,
and the `nft list set` kernel-truth checks) see the operator contract:
[Ban forensics](https://github.com/itcmsgr/nftban/blob/main/docs/operator/BAN_FORENSICS.md).

### `nftban list`

> Trust Level: KERNEL-BACKED

**What it does:** Lists banned IPs from kernel sets.

### `nftban watchdog status`

> Trust Level: DERIVED

**What it does:** Shows system pressure monitoring state.

### `nftban config show`

> Trust Level: CONFIG-ONLY

**What it does:** Shows current configuration values.

**Must explicitly state:** "Shows configured values, not runtime state."

### `nftban support`

> Trust Level: MIXED — the bundle contains both kernel-backed live observations and
> log-derived historical evidence, each labelled with what it is bound to.

**What it does:** Collects a read-only diagnostic bundle from the host. It never
mutates the host being diagnosed.

```bash
nftban support                              # bundle to /tmp
nftban support --output DIR                 # bundle to DIR  (see version note)
nftban support --email admin@example.com    # create the bundle AND email it
nftban support --email                      # email the default recipient
nftban support --quick                      # terminal diagnostics only, no file
nftban support --network                    # also include ip addr / routes / ports
```

> **`--output` on v1.229.11 and earlier** exits 1 and produces no bundle; use plain
> `nftban support` and move the tarball from `/tmp`. Fixed in v1.229.12 (works in v1.237.0).

`nftban support-bundle` is an accepted alias.

**Output:** `nftban-support-YYYYMMDD-HHMMSS.tar.gz` in the output directory
(default `/tmp`).

**`--email` is transport, not authority.** The bundle is written to disk before any
mail is attempted; a delivery failure does not mean no bundle was produced.

**Evidence semantics.** The bundle distinguishes `UNKNOWN`, `UNAVAILABLE`, `EMPTY`,
and `DANGLING` from zero. A failed query is recorded as `UNKNOWN` with the error —
never as a count — so a tool failure can never read as evidence that protections were
destroyed.

**Sensitivity.** Redaction removes **known secret patterns** and is fail-closed. Review
the bundle before sharing it outside your organization, because diagnostic data may still
contain identifying or environment-specific information. No pattern-based redactor can
guarantee that arbitrary sensitive material is absent.

For how to read each file, see
[Support Bundle & Incident Diagnostics](Support-Bundle-and-Incident-Diagnostics) and the
operator contract
[Support bundle and incident evidence](https://github.com/itcmsgr/nftban/blob/main/docs/operator/SUPPORT_BUNDLE_AND_INCIDENT_EVIDENCE.md).

---

## Complete command index

Every command registered in `commands.registry.yml` — the CLI's declared single source
of truth, which also drives CLI help, bash completion and RBAC. **72 commands.**

The sections above cover the truth-critical commands in depth. This index covers the
whole surface, so a command can be found here even when it has no detailed section above.

`root` = requires root · `mutates` = changes state (`cond.` = depends on subcommand) ·
`json` = has a `--json` output mode

### Setup & discovery

| Command | What it does | root | mutates | json |
|---|---|---|---|---|
| `nftban health` | System health check and auto-repair diagnostics | no | cond. | yes |
| `nftban menu` | Interactive TUI menu for system management | no | no | — |
| `nftban modes` | Show detection modes overview across all protection modules | no | no | yes |
| `nftban preflight` | Pre-installation system checks and compatibility validation | no | no | yes |
| `nftban setup` | Initial system setup and configuration | yes | yes | yes |
| `nftban status` | Global system status overview | no | no | yes |
| `nftban sync` | Synchronize and apply firewall rules | yes | yes | — |
| `nftban validate` | Validate firewall structure and configuration | no | no | yes |
| `nftban version` | Display NFTBan version information | no | no | yes |
| `nftban wizard` | Interactive setup wizard for first-time configuration | yes | yes | — |

### Immediate action

| Command | What it does | root | mutates | json |
|---|---|---|---|---|
| `nftban ban` | Ban an IP address immediately | yes | yes | yes |
| `nftban blacklist` | Manage IP blacklist (add, remove, list, flush) | yes | cond. | yes |
| `nftban check` | Check if IP or port is blocked | no | no | yes |
| `nftban cleanup` | Manage and evict old permanent bans to free memory ([Permanent Ban Cleanup](Permanent-Ban-Cleanup)) | yes | cond. | yes |
| `nftban flush` | Emergency flush/reset of nftables sets | yes | yes | yes |
| `nftban list` | List banned/whitelisted IPs | no | no | yes |
| `nftban protect` | Mark a permanent ban as protected from auto-eviction | yes | yes | yes |
| `nftban search` | Search for an IP across nftables sets, threat feeds, ports and GeoIP (does not search logs) | no | no | yes |
| `nftban unban` | Remove IP ban | yes | yes | yes |
| `nftban unprotect` | Remove protection from a permanent ban to allow auto-eviction | yes | yes | yes |
| `nftban whitelist` | Manage the IP whitelist (accepted before the ban check while the entry is active) | yes | yes | yes |
| `nftban whitelist-system` | Auto-whitelist system infrastructure IPs | yes | yes | yes |

### Active protection

| Command | What it does | root | mutates | json |
|---|---|---|---|---|
| `nftban botguard` | HTTP Bot Guard — automated crawler detection & protection | yes | cond. | yes |
| `nftban botscan` | Bot scanner detection (webshell probes, bad bots) | yes | cond. | yes |
| `nftban country` | Geographic blocking by country code (alias for geoban) | yes | cond. | — |
| `nftban ddos` | DDoS protection and rate limiting | yes | cond. | yes |
| `nftban feeds` | Threat intelligence feeds management | yes | cond. | yes |
| `nftban geoban` | Geographic IP blocking and whitelisting | yes | cond. | yes |
| `nftban login` | Login abuse monitoring (SSH/su/sudo brute-force protection) | yes | cond. | yes |
| `nftban portscan` | Port scan detection and blocking | yes | cond. | yes |
| `nftban rbl` | RBL monitoring for server IP reputation | no | cond. | yes |
| `nftban trust` | Trusted provider IP ranges (CDN, cloud). NOTE: 'cloudflare' is a legacy top-level alias of 'trust' (sbin/nftban dispatch); kept for discovery/back-compat. | yes | cond. | yes |

### Infrastructure

| Command | What it does | root | mutates | json |
|---|---|---|---|---|
| `nftban config` | Configuration file management | no | cond. | yes |
| `nftban firewall` | Firewall structure validation, statistics, and log analysis | no | cond. | yes |
| `nftban firewall-logs` | On-demand firewall log viewer (alias for firewall logs) | no | cond. | yes |
| `nftban logs` | Log-retention visibility: effective policy, budget, and per-family retention | no | no | yes |
| `nftban nftables` | nftables service management | yes | cond. | yes |
| `nftban panel` | Hosting panel firewall integration (port management) | yes | cond. | — |
| `nftban permissions` | File and directory permissions audit and fix | yes | cond. | yes |
| `nftban polkit` | Polkit authorization validation and group management | no | cond. | — |
| `nftban port` | Port allow/block management with protocol and direction control (IPv4+IPv6 applied automatically) | yes | cond. | yes |
| `nftban profile` | Security profile management (basic/standard/advanced) | yes | cond. | — |

### Intelligence & reporting

| Command | What it does | root | mutates | json |
|---|---|---|---|---|
| `nftban connector` | Generic connector export (Elasticsearch, Kafka, etc.) | no | cond. | yes |
| `nftban export` | Export a stats snapshot — convenience top-level alias of 'nftban stats export' (sbin dispatch). | no | no | yes |
| `nftban geoip` | GeoIP database and lookup utilities | no | cond. | yes |
| `nftban mail` | Email notification configuration and testing | no | cond. | yes |
| `nftban metrics` | Metrics collection with Prometheus/VictoriaMetrics | yes | cond. | yes |
| `nftban pro` | NFTBan Pro subscription management and remote metrics | yes | cond. | yes |
| `nftban report` | Generate security reports | no | cond. | yes |
| `nftban scale` | Display nftables set scale levels and daemon counter status | no | no | yes |
| `nftban services` | Systemd services status overview. NOTE: 'service' (singular) is a legacy top-level alias of 'services' (sbin/nftban dispatch); kept for discovery/back-compat. | no | no | yes |
| `nftban stats` | Traffic and ban statistics | no | no | yes |
| `nftban suricata` | Report the state of the Suricata integration (DORMANT — reserved for a future release, not an active protection module; NFTBan ships no Suricata service, rule management or update timer) | no | no | yes |
| `nftban tunnel` | DNS tunnel suspicion monitoring (advisory-only) | no | cond. | yes |
| `nftban watchdog` | System resource monitoring, daemon stats, and profiling | no | cond. | yes |
| `nftban zabbix` | Zabbix trapper export with multi-target support and LLD (registry text; as of v1.237.0 only the primary server receives data and the push carries no LLD — see [Zabbix limitations](Exports-and-Integrations-v190#limitations)) | no | cond. | yes |

### Diagnostics

| Command | What it does | root | mutates | json |
|---|---|---|---|---|
| `nftban smoke` | Registry-driven non-destructive smoke tests for system integrity | yes | no | yes |

### Developer / sysadmin

| Command | What it does | root | mutates | json |
|---|---|---|---|---|
| `nftban benchmark` | Performance benchmarking of NFTBan components | yes | no | yes |
| `nftban debug` | Debug mode and verbose logging control | no | cond. | — |
| `nftban emulate` | Simulate firewall rule evaluation (test inbound and outbound packets) | no | no | yes |
| `nftban fhs` | Filesystem Hierarchy Standard compliance check | no | no | yes |
| `nftban module` | Module inspection and diagnostics | no | no | yes |
| `nftban queue` | Task queue and dead-letter queue (DLQ) management | no | cond. | yes |
| `nftban rollback` | Restore previous NFTBan version from backup | yes | yes | yes |
| `nftban selftest` | Extended system validation — includes controlled state changes — may perform controlled mutation tests | yes | yes | — |
| `nftban snapshot` | Create configuration and statistics snapshots | no | no | — |
| `nftban support` | Collect diagnostic information (support bundle) | yes | no | — |
| `nftban system` | System-level operations and diagnostics | yes | cond. | — |
| `nftban test` | Test harness for components | no | no | yes |
| `nftban timers` | Systemd timer management | yes | cond. | — |
| `nftban update` | Multi-source updates with backup and rollback | yes | cond. | — |

### Other

| Command | What it does | root | mutates | json |
|---|---|---|---|---|
| `nftban _metadata` | CLI registry for Zabbix and help generation | no | None | — |

---

## Version-Sensitive Command Behavior

Command semantics are anchored to the v1.80.x design baseline, v1.81
vocabulary, and v1.82 truth model. When command behavior changed after
this baseline, the change is scoped to an exact version.

**Rule:** Use exact version (e.g., v1.83.0) when behavior changed. Use
v1.80.x when describing behavior stable across the series.

### Summary of v1.83.0 changes to command semantics

| Command | Change | PR | Type |
|---|---|---|---|
| `nftban status` | Validator is sole authority — shell truth override removed | #389 | Truth-boundary |
| `nftban status` | Validator JSON cached in-process (1 binary call, not 3) | #393 | Performance |
| `nftban status` | systemctl calls batched (~35→1) | #394 | Performance |
| `nftban health` | Default changed from 51-check scan to Go-backed truth table | #390 | Semantic |
| `nftban health diagnostics` | New subcommand — old 51-check scan relocated here | #390 | Semantic |
| `nftban health --auto-heal` / `--quiet` | Argument leak fixed (F1-F3) | #392 | Safety |
| `nftban validate` | Timer liveness findings (VAL-TIMER-001/002) | #388 | Semantic |
| All truth commands | Fallback warning when Go binary missing | #391 | Safety |
| All truth commands | Schema version guard warns on binary/CLI version mismatch | #391 | Safety |

### What did NOT change in v1.83.0

- Module command semantics (`ddos status`, `botguard status`, etc.) — unchanged
- Action commands (`ban`, `unban`, `firewall rebuild`) — unchanged
- Data pipeline commands (`feeds update`, `geoban update`) — unchanged
- Config commands (`config show`) — unchanged
- Trust level classification model — unchanged (defined in v1.82)
- CLI ↔ validator alignment rule (INV-CONS-001) — unchanged (defined in v1.80.x)

---

## Forbidden Patterns (All Commands)

These patterns MUST NOT appear in any command output:

| Pattern | Why forbidden | Reference |
|---|---|---|
| "healthy" | Banned term | Glossary §Forbidden Terms |
| "working" | Banned term | Glossary §Forbidden Terms |
| "OK" (health context) | Banned term | Glossary §Forbidden Terms |
| "active" (alone, as state) | Banned term — ambiguous | Glossary §Forbidden Terms |
| "N threats/attacks blocked" | Counter interpretation | Glossary §Forbidden Interpretations |
| "protecting your server" | PRESENT does not equal ENFORCING | Glossary §Forbidden Interpretations |
| "all clear" / "no attacks" | Zero = NEUTRAL, not safety proof | Glossary §Counter Rules |
| PROTECTED without validator | Structure alone does not prove protection | Health Model §Overall Status |
| Module ENFORCING from shared counter | Attribution requires specific evidence | Module pages §Limitations |

---

## Verification (MANDATORY)

```bash
# Verify CLI agrees with validator (INV-CONS-001)
nftban validate --json | jq '.status'
nftban health truth
# Both must show the same protection state

# Verify no banned terms in CLI output
nftban status 2>&1 | grep -iE "healthy|working|all clear|no attacks"
# Expected: no matches

# Verify trust boundaries
nftban config show
# Must say "configured values" — never claim runtime truth

# Verify module states match validator
nftban validate --json | jq '.modules.ddos'
nftban ddos status
# Both must agree on ENABLED/DISABLED + PRESENT/MISSING
```

---

## Limitations

- **CLI cannot prove enforcement without kernel evidence.** If the validator
  reports IDLE, the CLI must report IDLE — even if config says ENABLED.
- **Shared counter attribution is not possible from CLI.** `input_blacklist_drop`
  cannot be split between feeds and geoban. `input_blacklist_manual_drop`
  cannot be split between LoginMon, portscan, and operator bans.
- **Portscan effective state is reported as IDLE by the validator** due to
  lack of observable kernel evidence. The CLI cannot claim portscan is
  ENFORCING because no kernel counter proves it.
- **LoginMon effective state is reported as IDLE by the validator** because
  journal evidence is outside its current evaluation scope. `nftban login stats`
  shows the daemon's detection and ban counters, but the validator's effective field
  reports IDLE. This is a validator limitation, not a statement about actual
  module activity.
- **Legacy fallback is deprecated (since v1.83.0, PR #391).** If the Go
  validator binary is missing, the CLI falls back to shell-based detection
  with a visible deprecation warning. This fallback is scheduled for removal
  in v1.84.
- **Schema version guard (since v1.83.0, PR #391).** The CLI warns if the
  validator binary's schema version does not match the expected version.
  This prevents silent breakage when the binary is from a different release.

---

**Validation:** the command names, first subcommands and long options on this page were compared with the v1.240.0 command registry and source, 2026-12-22. Values and deeper subcommands were not compared. Output and exit codes on a host: not yet verified for v1.240.0.
