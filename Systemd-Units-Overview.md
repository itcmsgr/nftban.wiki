# Systemd Units & Timers

> Type: Architecture (Operator Reference)
> Scope: All systemd services and timers, dependencies, schedules
> Last verified: unit inventory, schedules and users against v1.237.0 (2026-11-23)
> Terminology: [Glossary & Vocabulary](Glossary-and-Vocabulary)

---

## Purpose

> See also: [Architecture](Architecture-Overview) | [Configuration](Configuration-Reference) | [Startup Lifecycle & Readiness](Startup-Lifecycle-and-Readiness)

This page lists all NFTBan systemd units, their purpose, scheduling, and
dependencies. As of v1.237.0, NFTBan ships 31 service units, 21 timer units and 1
socket unit (`install/systemd/`). The shipped unit set is the authoritative inventory;
regenerate these totals from it rather than editing them by hand.

---

## Role in System Architecture

Systemd services are the **execution layer** — they maintain and operate the
system. They do NOT define system state.

| Layer | Role |
|---|---|
| **Kernel** | Enforcement authority (packet decisions) |
| **Validator** | Truth verification (reads kernel) |
| **Systemd** | Execution layer (maintenance, sync, automation) |

A running daemon does NOT guarantee protection. Only kernel structure +
validator status define system state.

- `nftband` stopped → existing kernel rules still enforce
- Timers stopped → system degrades over time (stale feeds, no health cache)
- Kernel broken → system DOWN regardless of service status

Operators must rely on validator output (`nftban validate`), not service status.

**Failure propagation:** Timer stops → feeds become stale → blacklist data
outdated → enforcement degrades over time. This is why the validator checks
timer liveness (VAL-TIMER-001).

---

## Core Services

### `nftband.service` — Go daemon

| Property | Value |
|---|---|
| **Description** | NFTBan Daemon (Single nftables Writer) |
| **User** | root |
| **ExecStart** | `/usr/lib/nftban/bin/nftband` |
| **Requires / After** | `nftband.socket`; after network.target, nftables.service, nftban-firewall-init.service |
| **Wants** | nftables.service |
| **Type** | notify |
| **Role** | Ban/unban execution, LoginMon pipeline, BotGuard scoring, IPC |

This is the primary Go daemon. It writes to kernel sets. If it stops,
daemon-dependent modules (BotGuard, LoginMon) cannot issue new protection
actions. Existing kernel-enforced drops (e.g. DDoS meters, already-issued bans) continue during a daemon outage. Note Portscan is NOT kernel-only: its kernel chain only LOGS — new portscan detection and bans require a userspace consumer, so new portscan bans pause while that consumer is down.

### `nftban-firewall-init.service` — Boot-time schema load

| Property | Value |
|---|---|
| **Type** | oneshot |
| **When** | Boot (before nftband) |
| **Role** | Loads nftables schema at boot if not already present |

---

### `nftband.socket`

| Property | Value |
|---|---|
| **Description** | NFTBan Daemon Socket |
| **ListenStream** | `/run/nftban/nftband.sock` |
| **Role** | IPC endpoint the CLI uses to reach the daemon. The daemon's runtime state is owned here — see [Security Architecture](Security-Architecture). |

### `nftban-firewall-validate.service`

| Property | Value |
|---|---|
| **Description** | NFTBan Firewall Validation (read-only, on-demand) |
| **ExecStart** | `/usr/lib/nftban/helpers/firewall_validate_run.sh` |
| **Role** | On-demand, read-only ruleset validation. Not timer-driven; invoked when validation is requested. |

---

## Timer-Driven Services

As of v1.237.0 (`install/systemd/*.timer`). "User" is the `User=` of the service; an
empty value means the unit runs as root. "Delay" is `RandomizedDelaySec`.

### Maintenance, health and pressure

| Timer | Service | Schedule | Delay | User | Purpose |
|---|---|---|---|---|---|
| `nftban-maintenance.timer` | `nftban-maintenance.service` | every 15 min (`*:0/15`) | 5 min | root | Safety checks and housekeeping |
| `nftban-watchdog.timer` | `nftban-watchdog.service` | every 120 s (2 min after boot) | 15 s | nftban | System pressure monitoring |
| `nftban-health.timer` | `nftban-health.service` | daily 03:00; 15 min after boot | 10 min | nftban | Periodic health check. The unit runs `health check --auto-heal`; as of v1.237.0 `check` does not act on `--auto-heal`, so this unit reports and does not repair. Unreleased (v1.238.4): the unit runs `health check --cache-status` and writes the status cache; still no repair |
| `nftban-queue.timer` | `nftban-queue.service` | every 5 min (3 min after boot) | 2 min | nftban | Task queue processing |

**Maintenance does not rotate logs.** Log rotation is handled by the OS `logrotate.timer`
reading `/etc/logrotate.d/nftban`.

### Data sync

| Timer | Service | Schedule | Delay | Purpose |
|---|---|---|---|---|
| `nftban-core-feeds.timer` | `nftban-core-feeds.service` | daily 03:20; 15 min after boot | 15 min (fixed per host) | Threat feed download (`nftban feeds update`) |
| `nftban-core-geoip.timer` | `nftban-core-geoip.service` | Sunday 02:30; 30 min after boot | 30 min | GeoIP database update |
| `nftban-geoban-refresh.timer` | `nftban-geoban-refresh.service` | Monday 03:30; 30 min after boot | 30 min | GeoBan country list refresh (`nftban geoip refresh`) |
| `nftban-unified-exporter.timer` | `nftban-unified-exporter.service` | every 60 s (45 s after boot) | 30 s | Metrics export (JSON cache; Prometheus/Zabbix/connectors/portal when enabled) |

### Module timers

| Timer | Service | Schedule | User | Purpose |
|---|---|---|---|---|
| `nftban-botscan-collector.timer` | `nftban-botscan-collector.service` | every 5 min (2 min after boot) | nftban | BotScan read-authority collector |
| `nftban-botscan.timer` | `nftban-botscan.service` | every 10 min (5 min after boot) | nftban | BotScan processor |
| `nftban-tunnel.timer` | `nftban-tunnel.service` | every 5 min (`*:0/5`) | root | DNS tunnel suspicion scan |
| `nftban-rbl-check.timer` | `nftban-rbl-check.service` | 02:00 and 14:00; 10 min after boot | nftban | RBL/DNSBL check |

### System management

| Timer | Service | Schedule | User | Purpose |
|---|---|---|---|---|
| `nftban-update-check.timer` | `nftban-update-check.service` | daily 03:30 | nftban | Check for a new NFTBan version |
| `nftban-update-apply.timer` | `nftban-update-apply.service` | Sunday 04:00 | root | Apply updates when auto-update is enabled |
| `nftban-snapshot.timer` | `nftban-snapshot.service` | hourly; 10 min after boot | root | Configuration snapshot |
| `nftban-report-daily.timer` | `nftban-report-daily.service` | daily 06:00 | root | Daily report generation |
| `nftban-community-stats.timer` | `nftban-community-stats.service` | daily | root | Anonymous community statistics submission |

### Pro tier (optional)

| Timer | Service | Schedule | User | Purpose |
|---|---|---|---|---|
| `nftban-pro-license.timer` | `nftban-pro-license.service` | every 6 h; 5 min after boot | nftban | License check |
| `nftban-pro-inventory.timer` | `nftban-pro-inventory.service` | daily 04:00; 30 min after boot | root | Inventory collection and submission |

### Resilience and validation

| Timer | Service | Schedule | Purpose |
|---|---|---|---|
| `nftban-rebuild-recovery.timer` | `nftban-rebuild-recovery.service` | 60 s after boot | Deferred retry of a firewall rebuild that did not complete |
| `nftban-soak.timer` | `nftban-soak.service` | every 2 h at :17 | Soak validation: read-only checks plus one bounded rebuild |

`nftban-rebuild-recovery` matters during an incident: if a rebuild did not finish, it
retries after the next boot rather than leaving the host on a partially applied ruleset.

## Boot units (no timer)

As of v1.236.0 / v1.237.0:

| Service | Purpose (from the unit `Description=`) |
|---|---|
| `nftban-boot-bypass.service` | Emergency boot bypass (kernel parameter `nftban=disabled`), before the first NFTBan rule load |
| `nftban-boot-bypass-guard.service` | Emergency boot bypass backstop after `nftables.service`; a hit is reported as a divergence |
| `nftban-boot-normal.service` | Early boot state guard: undoes a bypass swap; a disabled NFTBan never loads at boot |
| `nftban-boot-content.service` | Loads durable bans and the whitelist into the sets before the network comes up. Unreleased (v1.238.4, #1533): its nft probe reads nft's output through a pipe and writes no capture file, so on EL9/EL10 Enforcing the unit's SELinux domain (`iptables_t`) needs no file access in `/run/nftban-writers` |
| `nftban-commit-confirm-boot.service` | Commit-confirm boot decision for a pending apply |

## Other Non-Timer Services

| Service | Type | User | Purpose |
|---|---|---|---|
| `nftban-health-fix.service` | oneshot, on demand | root | Privileged health fixer |
| `nftban-alert@.service` | template | nftban | Service-failure alert for `%i` |

Retired units no longer shipped in v1.237.0: `nftban-api.service`,
`nftban-suricata.service`, `nftban-suricata-stats.service`,
`nftban-suricata-update.timer`/`.service`, `nftban-rollback.timer`/`.service`. NFTBan
ships no Suricata service, rule-management or update timer (Suricata units retired in
v1.228.2).

> **Historical note (≤ v1.100.0).** Releases up to v1.100.0 also shipped `nftban-ui.service`, `nftban-ui-auth.service`, and `nftban-ui-auth.socket` (Web GUI + PAM auth). All three were retired in v1.100.1b.A and removed entirely by v1.100.1b.D. On upgrade from a pre-v1.100.1b.A install, package `prerm` / `%pre` hooks stop, disable, mask, and remove the orphaned units. See [archive/Web-GUI-and-nftban-ui-retired](Web-GUI-and-nftban-ui-retired).

---

## Timer Liveness (Validator Check)

Since v1.83.0, the Go validator checks timer liveness:

| Finding | Severity | Meaning |
|---|---|---|
| VAL-TIMER-001 | error | Zero nftban timers active |
| VAL-TIMER-002 | warn | Timer query failed |

If no timers are active, maintenance, feed sync, and metrics export do not
run. The system may function structurally but operational health degrades
over time (stale feeds, no health cache updates).

---

## Dependencies

```
nftables.service
    ↑ Wants
nftban-firewall-init.service
    ↑ After
nftband.service (daemon)
    ↑ After
nftban-maintenance.timer (safety checks)
nftban-watchdog.timer (pressure monitoring)
nftban-unified-exporter.timer (metrics)
nftban-core-feeds.timer (feed sync)
```

All timers depend on nftband being available but do NOT require it to be
running. Timer services handle daemon-down gracefully.

---

## Management Commands

```bash
# Check all NFTBan timers
systemctl list-timers 'nftban-*' --no-legend

# Check daemon status
systemctl status nftband

# Restart daemon
systemctl restart nftband

# Check specific timer
systemctl show nftban-maintenance.timer --property=NextElapseUSecRealtime

# View service logs
journalctl -u nftband --since "1 hour ago"
journalctl -u nftban-maintenance --since "1 hour ago"
```

---

## Verification (MANDATORY)

```bash
# Check all timers are active
systemctl list-timers 'nftban-*' --no-legend | wc -l
# The package ships 21 timers; how many are active depends on the installer's core
# timer set and on enabled modules.

# Check daemon is running
systemctl is-active nftband
# Expected: "active"

# Check validator timer finding
nftban validate --json | jq '.findings[] | select(.code | startswith("VAL-TIMER"))'
# Empty = no timer issues

# Check maintenance ran recently
journalctl -u nftban-maintenance --since "30 min ago" --no-pager | tail -3
```

---

## Limitations

- **Maintenance does not rotate logs.** Rotation is handled by OS logrotate.
- **Maintenance runs as root**, every 15 minutes (`OnCalendar=*:0/15`, up to 5 min
  random delay).
- **Watchdog timer interval is 120 s** and is set in the timer unit, not in a config
  file.
- **Timer liveness is checked by validator** but individual timer health is not.
  A specific timer can be stopped without triggering a finding — only zero
  total timers triggers VAL-TIMER-001.

> See also: [Maintenance & Scheduled Operations](Maintenance-and-Scheduled-Operations) for operational workflows (this page is the unit inventory).
