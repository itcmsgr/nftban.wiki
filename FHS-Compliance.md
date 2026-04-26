# FHS Compliance

NFTBan follows the Linux Filesystem Hierarchy Standard (FHS 3.0) for all file placement, ownership, and permissions.

---

## Table of Contents

- [Purpose](#purpose)
- [Source of Truth](#source-of-truth)
- [System Users and Groups](#system-users-and-groups)
- [Directory Layout](#directory-layout)
  - [Binaries and Libraries](#binaries-and-libraries)
  - [Configuration](#configuration)
  - [Variable Data](#variable-data)
  - [Logs](#logs)
  - [Cache and Runtime](#cache-and-runtime)
  - [Shared Data](#shared-data)
- [Systemd Integration](#systemd-integration)
  - [tmpfiles.d](#tmpfilesd)
  - [sysusers.d](#sysusersd)
  - [Service Units](#service-units)
  - [Timer Units](#timer-units)
- [Permission Model](#permission-model)
  - [Ownership Rationale](#ownership-rationale)
  - [Security Hardening](#security-hardening)
  - [Permission Enforcement](#permission-enforcement)
- [Polkit Authorization](#polkit-authorization)
- [Configuration Variables](#configuration-variables)
- [Validation Commands](#validation-commands)
- [Common Errors](#common-errors)
- [References](#references)

---

## Purpose

Ensure all NFTBan files are placed according to Linux FHS 3.0 conventions for security, maintainability, and distribution compatibility. All paths, permissions, and ownership are defined in a single canonical specification and enforced at install time, runtime, and via periodic health checks.

---

## Source of Truth

All filesystem paths are defined in [`build/fhs-spec.yaml`](https://github.com/itcmsgr/nftban/blob/main/build/fhs-spec.yaml). Packaging artifacts (`tmpfiles.d`, `sysusers.d`, RPM `%files`, DEB `postinst`) are **generated** from this file. Do not manually edit generated files.

The runtime implementation is in [`cli/lib/nftban/core/nftban_fhs_spec.sh`](https://github.com/itcmsgr/nftban/blob/main/cli/lib/nftban/core/nftban_fhs_spec.sh), which provides programmatic access to paths, permissions, and validation functions.

---

## System Users and Groups

Defined in `/usr/lib/sysusers.d/nftban.conf` (generated from `fhs-spec.yaml`).

| Type | Name | Purpose |
|------|------|---------|
| Group | `nftban` | Admin/Operator group (full access, CLI, Web GUI, Polkit) |
| Group | `nftban-auditor` | Auditor group (read-only report and log access) |
| Group | `nftban-panel` | Panel integration group (limited operator actions) |
| User | `nftban` | Service account (home: `/var/lib/nftban`, shell: `/usr/sbin/nologin`) |

The `nftban` user is also a member of the `nftban-auditor` group.

---

## Directory Layout

### Binaries and Libraries

| Path | Mode | Owner | Purpose |
|------|------|-------|---------|
| `/usr/bin/nftban` | 0755 | root:root | Main CLI entry point |
| `/usr/lib/nftban/` | 0755 | root:root | Application libraries and modules |
| `/usr/lib/nftban/bin/` | 0755 | root:root | Go binaries (`nftband`, `nftban-api`). `nftban-ui` + `nftban-ui-auth` **retired in v1.100.1b.A** — see [archive/Web-GUI-and-nftban-ui-retired](archive/Web-GUI-and-nftban-ui-retired) |
| `/usr/lib/nftban/core/` | 0755 | root:root | Core modules |
| `/usr/lib/nftban/cli/` | 0755 | root:root | CLI command modules |
| `/usr/lib/nftban/lib/` | 0755 | root:root | Library modules |
| `/usr/lib/nftban/exporters/` | 0755 | root:root | Metrics exporters |
| `/usr/lib/nftban/helpers/` | 0755 | root:root | Helper scripts (trace, autoheal) |
| `/usr/lib/nftban/modules/` | 0755 | root:root | Protection modules (portscan, ddos, login) |
| `/usr/lib/nftban/sbin/` | 0755 | root:root | System helper binaries |
| `/usr/lib/nftban/health/` | 0755 | root:root | Health check modules |
| `/usr/lib/nftban/setup/` | 0755 | root:root | Setup and installation scripts |
| `/usr/lib/nftban/cron/` | 0755 | root:root | Cron/timer job scripts |
| `/usr/lib/nftban/tests/` | 0755 | root:root | Test scripts (selftest suite, validation) |
| `/usr/lib/nftban/data/` | 0755 | root:root | Static data files (registries, schemas) |
| `/usr/lib/nftban/tools/` | 0755 | root:root | Utility tools and scripts |

### Configuration

All configuration is under `/etc/nftban/`. Owned by `root:nftban` with mode `0750` so the daemon can read via group membership but cannot modify.

| Path | Mode | Owner | Purpose |
|------|------|-------|---------|
| `/etc/nftban/` | 0750 | root:nftban | Configuration root |
| `/etc/nftban/nftban.conf` | 0640 | root:nftban | Primary config (immutable, `chattr +i`) |
| `/etc/nftban/conf.d/` | 0750 | root:nftban | Module configurations |
| `/etc/nftban/conf.d/ddos/` | 0750 | root:nftban | DDoS protection configuration |
| `/etc/nftban/conf.d/portscan/` | 0750 | root:nftban | Port scan detection configuration |
| `/etc/nftban/conf.d/login/` | 0750 | root:nftban | Login monitoring configuration |
| `/etc/nftban/conf.d/panels/` | 0750 | root:nftban | Control panel configurations |
| `/etc/nftban/conf.d/botscan/` | 0750 | root:nftban | Bot scanner configuration |
| `/etc/nftban/whitelist.d/` | 0750 | root:nftban | Whitelist entries |
| `/etc/nftban/blacklist.d/` | 0750 | root:nftban | Blacklist entries |
| `/etc/nftban/ports.d/` | 0750 | root:nftban | Port whitelist entries |
| `/etc/nftban/rules.d/` | 0750 | root:nftban | Custom nftables rules |
| `/etc/nftban/patterns.d/` | 0750 | root:nftban | Detection pattern files |
| `/etc/nftban/patterns.d/botscan/` | 0750 | root:nftban | Bot scanner patterns |
| `/etc/nftban/connectors/` | 0750 | root:nftban | Connector configs (Zabbix, Elasticsearch, Kafka) |
| `/etc/nftban/distros/` | 0755 | root:root | Distribution-specific configuration |

**Distro configs** in `/etc/nftban/distros/`: `almalinux.conf`, `centos.conf`, `debian.conf`, `fedora.conf`, `rhel.conf`, `rocky.conf`, `ubuntu.conf`.

### Variable Data

Top-level `/var/lib/nftban/` is owned by `root:nftban` as a **security boundary** to prevent privilege escalation. Subdirectories where the daemon writes are `nftban:nftban`.

| Path | Mode | Owner | Purpose |
|------|------|-------|---------|
| `/var/lib/nftban/` | 0750 | root:nftban | Application state (security boundary) |
| `/var/lib/nftban/banned/` | 0750 | nftban:nftban | Banned IP state files |
| `/var/lib/nftban/whitelist/` | 0750 | nftban:nftban | Whitelist state files |
| `/var/lib/nftban/feeds/` | 0750 | nftban:nftban | Threat feed data |
| `/var/lib/nftban/geoip/` | 0750 | nftban:nftban | GeoIP databases (`.mmdb` files) |
| `/var/lib/nftban/reports/` | 0750 | nftban:nftban | Generated reports |
| `/var/lib/nftban/reports/baseline/` | 0750 | nftban:nftban | Baseline reports |
| `/var/lib/nftban/reports/watchdog/` | 0750 | nftban:nftban | Watchdog system reports |
| `/var/lib/nftban/reports/auditors/` | 0770 | root:nftban-auditor | Auditor reports (compliance access) |
| `/var/lib/nftban/metrics/` | 0750 | nftban:nftban | Metrics database |
| `/var/lib/nftban/stats/` | 0750 | nftban:nftban | Runtime statistics |
| `/var/lib/nftban/stats/history/` | 0750 | nftban:nftban | Stats history |
| `/var/lib/nftban/stats/profiles/` | 0750 | nftban:nftban | Stats profiles |
| `/var/lib/nftban/snapshots/` | 0750 | nftban:nftban | Hourly stats snapshots |
| `/var/lib/nftban/exports/` | 0750 | nftban:nftban | User data exports (JSON, CSV) |
| `/var/lib/nftban/queue/` | 0750 | nftban:nftban | Task queue root |
| `/var/lib/nftban/queue/pending/` | 0750 | nftban:nftban | Pending tasks |
| `/var/lib/nftban/queue/work/` | 0750 | nftban:nftban | In-progress tasks |
| `/var/lib/nftban/queue/dlq/` | 0750 | nftban:nftban | Dead letter queue |
| `/var/lib/nftban/mailspool/` | 0750 | nftban:nftban | Failed mail retry queue |
| `/var/lib/nftban/pro/` | 0750 | root:nftban | Pro subscription data |

### Logs

| Path | Mode | Owner | Purpose |
|------|------|-------|---------|
| `/var/log/nftban/` | 0750 | nftban:nftban | Log root |
| `/var/log/nftban/bans.log` | 0640 | nftban:nftban-auditor | Ban/unban actions |
| `/var/log/nftban/nftban-actions.log` | 0640 | nftban:nftban-auditor | Action log |
| `/var/log/nftban/portscan.log` | 0640 | nftban:nftban-auditor | Port scan detections |
| `/var/log/nftban/login_alert.log` | 0640 | nftban:nftban-auditor | Login monitoring events |
| `/var/log/nftban/cloudflare.log` | 0640 | nftban:nftban-auditor | Cloudflare integration |
| `/var/log/nftban/maintenance.log` | 0640 | nftban:nftban-auditor | Maintenance tasks |
| `/var/log/nftban/cli-errors.log` | 0640 | nftban:nftban-auditor | CLI errors |
| `/var/log/nftban/watchdog/` | 0750 | nftban:nftban | Watchdog logs |
| `/var/log/nftban/reports/` | 0750 | nftban:nftban | Report logs |
| `/var/log/nftban/rbl/` | 0750 | nftban:nftban | RBL check cache |

All log files use `nftban:nftban-auditor 0640` to ensure the auditor group has read access for compliance.

Log rotation is configured in `/etc/logrotate.d/nftban` (auto-generated by health fix if missing).

### Cache and Runtime

| Path | Mode | Owner | Purpose |
|------|------|-------|---------|
| `/var/cache/nftban/` | 0755 | nftban:nftban | Cache files |
| `/var/cache/nftban/health/` | 0750 | nftban:nftban | Health check status cache |
| `/run/nftban/` | 0755 | nftban:nftban | Runtime data (PID files, sockets, locks) |

`/run/nftban/` is managed by `tmpfiles.d` only. Do not use `RuntimeDirectory=` in unit files to avoid ownership conflicts.

### Shared Data

Read-only application data, installed by the package.

| Path | Mode | Owner | Purpose |
|------|------|-------|---------|
| `/usr/share/nftban/` | 0755 | root:root | Shared application data |
| `/usr/share/nftban/templates/` | 0755 | root:root | Templates root |
| `/usr/share/nftban/templates/mail/` | 0755 | root:root | Mail templates |
| `/usr/share/nftban/templates/reports/` | 0755 | root:root | Report templates |
| `/usr/share/nftban/templates/zabbix/` | 0755 | root:root | Zabbix import templates |
| `/usr/share/nftban/dashboards/grafana/` | 0755 | root:root | Grafana dashboard JSON files |
| `/usr/share/nftban/specs/` | 0755 | root:root | Specification files |
| `/usr/share/bash-completion/completions/nftban` | 0644 | root:root | Bash tab completion |
| `/usr/share/man/man8/nftban.8` | 0644 | root:root | Man page |

---

## Systemd Integration

### tmpfiles.d

`/usr/lib/tmpfiles.d/nftban.conf` creates and enforces runtime directories. Generated from `fhs-spec.yaml`.

```bash
# Create directories (d) and enforce ownership on existing (z)
systemd-tmpfiles --create /usr/lib/tmpfiles.d/nftban.conf
```

The `z` directive enforces ownership on **existing** directories, which is critical when `/run/nftban/` is created by `nftband.socket` before tmpfiles runs.

### sysusers.d

`/usr/lib/sysusers.d/nftban.conf` creates system users and groups. Generated from `fhs-spec.yaml`.

```bash
systemd-sysusers /usr/lib/sysusers.d/nftban.conf
```

### Service Units

All installed to `/usr/lib/systemd/system/` (or `/lib/systemd/system/` on Debian).

| Unit | Purpose |
|------|---------|
| `nftband.service` | Main daemon (single nftables writer) |
| `nftban-core.service` | Core service |
| `nftban-core-feeds.service` | Threat feed updater |
| `nftban-core-geoip.service` | GeoIP database updater |
| `nftban-health.service` | Periodic health check with auto-heal |
| `nftban-health-fix.service` | On-demand privileged health fix (root, manual) |
| `nftban-maintenance.service` | Maintenance tasks |
| `nftban-watchdog.service` | Runtime monitoring |
| `nftban-queue.service` | Queue processor |
| `nftban-unified-exporter.service` | Unified metrics exporter |
| `nftban-snapshot.service` | Stats snapshot |
| `nftban-rollback.service` | Rollback service |
| `nftban-login-monitor.service` | Login monitoring daemon |
| `nftban-suricata.service` | Suricata integration wrapper |
| `nftban-suricata-update.service` | Suricata rule updater |
| `nftban-firewall-init.service` | Firewall initialization |
| `nftban-ui.service` | Web UI server — **retired in v1.100.1b.A** (see [archive/Web-GUI-and-nftban-ui-retired](archive/Web-GUI-and-nftban-ui-retired)) |

### Timer Units

| Timer | Purpose |
|-------|---------|
| `nftban-health.timer` | Daily health check (03:00, 15min after boot) |
| `nftban-maintenance.timer` | Periodic maintenance |
| `nftban-watchdog.timer` | Periodic runtime monitoring |
| `nftban-queue.timer` | Queue processing |
| `nftban-unified-exporter.timer` | Metrics export |
| `nftban-snapshot.timer` | Hourly stats snapshot |
| `nftban-rollback.timer` | Daily rollback cleanup |
| `nftban-core-feeds.timer` | Daily threat feed update |
| `nftban-core-geoip.timer` | Monthly GeoIP update |
| `nftban-suricata-update.timer` | Daily Suricata rule update |

---

## Permission Model

### Ownership Rationale

| Path | Owner | Reason |
|------|-------|--------|
| `/etc/nftban/` | root:nftban (0750) | Config readable by daemon via group, not writable |
| `/var/lib/nftban/` | root:nftban (0750) | Security boundary: root-owned top-level prevents privilege escalation |
| `/var/lib/nftban/*/` | nftban:nftban (0750) | Subdirectories are daemon-writable |
| `/var/lib/nftban/reports/auditors/` | root:nftban-auditor (0770) | Auditor group has access for compliance |
| `/var/log/nftban/` | nftban:nftban (0750) | Daemon-written logs |
| `/var/log/nftban/*.log` | nftban:nftban-auditor (0640) | Auditor group can read logs |
| `/usr/lib/nftban/` | root:root (0755) | Read-only libraries, executable by all |

### Security Hardening

**Immutable files** (`chattr +i`):
- `/etc/nftban/nftban.conf` — prevent config tampering
- `/usr/lib/nftban/lib/nft_schema.sh` — prevent nftables command injection

The immutable attribute is set by the package `%post` script and removed by `%preun` before upgrades.

**Linux capabilities** (`setcap`):
- `/usr/lib/nftban/bin/nftban-core` — `CAP_NET_ADMIN` for non-root nftables operations

Capabilities are set by the package install script and verified by the health check.

### Permission Enforcement

Permissions are enforced through three layers:

1. **tmpfiles.d** (runtime) — Creates directories and enforces ownership on boot and timer trigger.
2. **Package scripts** (installation) — RPM `%post` / DEB `postinst` set initial ownership and permissions.
3. **Health auto-heal** (ongoing) — `nftban-health.service` periodically checks and fixes permissions. Runs as `nftban` user with `CAP_NET_ADMIN`; root-only operations (chown) are skipped gracefully.

For manual enforcement as root:

```bash
sudo nftban health fix all
```

---

## Polkit Authorization

Polkit rules control which systemd units the `nftban` group can manage without root. Rules are installed to `/etc/polkit-1/rules.d/`.

| Rule File | Group | Access Level |
|-----------|-------|-------------|
| `10-nftban-systemd.rules` | `nftban` | Start/stop/restart/reload whitelisted units |
| `20-nftban-auditor.rules` | `nftban-auditor` | Read-only status queries |
| `30-nftban-panel.rules` | `nftban-panel` | Limited reload access |

The operator rule (`10-nftban-systemd.rules`) uses **explicit unit whitelisting** only. No wildcards or prefix matching. See [Polkit](./Polkit) for the full allowlist.

---

## Configuration Variables

`/etc/nftban/nftban.conf` defines canonical path variables. Scripts must source this file and reference variables rather than hardcoding paths.

```bash
NFTBAN_BIN="/usr/bin/nftban"
NFTBAN_CORE_BIN="/usr/lib/nftban/bin/nftban-core"
NFTBAN_LIB_DIR="/usr/lib/nftban"
NFTBAN_CONFIG_DIR="/etc/nftban"
NFTBAN_DATA_DIR="/var/lib/nftban"
NFTBAN_LOG_DIR="/var/log/nftban"
NFTBAN_CACHE_DIR="/var/cache/nftban"
NFTBAN_RUN_DIR="/run/nftban"
NFTBAN_DISTRO_CONF_DIR="/etc/nftban/distros"
```

---

## Validation Commands

```bash
# Check FHS compliance status
nftban fhs status

# Fix permissions (requires root)
sudo nftban health fix permissions

# Fix all detected issues (requires root)
sudo nftban health fix all

# Run health check with auto-heal (as nftban user or root)
nftban health check --auto-heal
```

---

## Common Errors

**`Permission denied` when running CLI commands**

Cause: User is not in the `nftban` group.

```bash
sudo usermod -aG nftban $USER
# Log out and back in for group membership to take effect
```

**`/run/nftban/` owned by `root:root` after reboot**

Cause: `nftband.socket` created the directory before `tmpfiles.d` ran.

```bash
sudo systemd-tmpfiles --create /usr/lib/tmpfiles.d/nftban.conf
```

The `z` directive in `tmpfiles.d/nftban.conf` handles this automatically.

**`run as root` during health fix**

Cause: Operations like `chown` require root privileges.

```bash
sudo nftban health fix all
```

Auto-heal (`nftban-health.service`) handles non-root operations automatically. Root-only operations are skipped with a warning.

---

## References

- [build/fhs-spec.yaml](https://github.com/itcmsgr/nftban/blob/main/build/fhs-spec.yaml) — Canonical FHS specification (single source of truth)
- [cli/lib/nftban/core/nftban_fhs_spec.sh](https://github.com/itcmsgr/nftban/blob/main/cli/lib/nftban/core/nftban_fhs_spec.sh) — Runtime FHS implementation
- [install/systemd/tmpfiles.d/nftban.conf](https://github.com/itcmsgr/nftban/blob/main/install/systemd/tmpfiles.d/nftban.conf) — Directory creation (generated)
- [install/systemd/sysusers.d/nftban.conf](https://github.com/itcmsgr/nftban/blob/main/install/systemd/sysusers.d/nftban.conf) — User/group creation (generated)
- [Linux FHS 3.0 Specification](https://refspecs.linuxfoundation.org/FHS_3.0/fhs-3.0.html)
- [Configuration](./Configuration)
- [Security Architecture](./Security-Architecture#access-control-model)
- [Polkit](./Polkit)
- [Health Checks](./Health-Checks)
