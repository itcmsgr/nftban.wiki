# Systemd Units Overview

Complete reference for NFTBan systemd services and timers.

## Table of Contents

- [Unit Dependency Diagram](#unit-dependency-diagram)
- [Core Services](#core-services)
- [Timer-Activated Services](#timer-activated-services)
- [Timer Schedule Table](#timer-schedule-table)
- [Security Hardening](#security-hardening)
- [Management Commands](#management-commands)

---

## Unit Dependency Diagram

```mermaid
flowchart TD
    subgraph "System Layer"
        NET[network.target]
        NFT[nftables.service]
    end

    subgraph "Core Services"
        INIT[nftban-firewall-init.service<br/>Type: oneshot]
        DAEMON[nftband.service<br/>Type: notify]
        UI[nftban-ui.service<br/>Type: notify]
        AUTH[nftban-ui-auth.service<br/>Type: simple]
    end

    subgraph "Detection Services"
        SURI[nftban-suricata.service<br/>Type: simple]
        LOGIN[nftban-login-monitor.service<br/>Type: simple]
    end

    subgraph "Timer Units"
        HEALTH_T[nftban-health.timer]
        WATCH_T[nftban-watchdog.timer]
        FEEDS_T[nftban-core-feeds.timer]
        MAINT_T[nftban-maintenance.timer]
        GEOIP_T[nftban-core-geoip.timer]
        SNAP_T[nftban-snapshot.timer]
    end

    subgraph "Oneshot Services"
        HEALTH[nftban-health.service]
        WATCH[nftban-watchdog.service]
        FEEDS[nftban-core-feeds.service]
        MAINT[nftban-maintenance.service]
        GEOIP[nftban-core-geoip.service]
        SNAP[nftban-snapshot.service]
    end

    NET --> NFT
    NFT --> INIT
    INIT --> DAEMON
    INIT --> UI
    UI --> AUTH
    DAEMON --> SURI
    DAEMON --> LOGIN

    HEALTH_T --> HEALTH
    WATCH_T --> WATCH
    FEEDS_T --> FEEDS
    MAINT_T --> MAINT
    GEOIP_T --> GEOIP
    SNAP_T --> SNAP

    style NET fill:#90caf9
    style NFT fill:#90caf9
    style INIT fill:#a5d6a7
    style DAEMON fill:#ffcc80
    style UI fill:#ffcc80
```

---

## Core Services

### nftban-firewall-init.service

Initializes nftables rules at system boot.

| Property | Value |
|----------|-------|
| **Type** | oneshot |
| **User** | root |
| **ExecStart** | `/usr/sbin/nftban firewall init` |
| **Wants** | nftables.service |
| **Before** | nftband.service, nftban-ui.service |

**Description:** Creates initial nftables tables and chains for NFTBan. Runs once at boot before other services start.

---

### nftband.service

Main NFTBan daemon for IPC and event processing.

| Property | Value |
|----------|-------|
| **Type** | notify |
| **User** | nftban |
| **ExecStart** | `/usr/sbin/nftband` |
| **Restart** | on-failure |
| **Socket** | `/run/nftban/nftband.sock` |

**Description:** Provides Unix socket IPC for CLI commands, processes events from detection services, and manages metrics export.

---

### nftban-ui.service

Web dashboard server.

| Property | Value |
|----------|-------|
| **Type** | notify |
| **User** | nftban |
| **ExecStart** | `/usr/sbin/nftban-ui --config /etc/nftban/ui.conf` |
| **Restart** | on-failure |
| **Port** | 3940/tcp (HTTPS) |

**Description:** GOTH-based web interface for NFTBan management. Provides REST API and real-time dashboard.

---

### nftban-ui-auth.service

PAM authentication helper for web UI.

| Property | Value |
|----------|-------|
| **Type** | simple |
| **User** | root |
| **ExecStart** | `/usr/sbin/nftban-ui-auth` |
| **Socket** | `/run/nftban-ui/auth.sock` |

**Description:** Handles PAM authentication requests from the web UI. Runs as root to access PAM, communicates via Unix socket.

---

### nftban-suricata.service

Suricata EVE log processor.

| Property | Value |
|----------|-------|
| **Type** | simple |
| **User** | nftban |
| **ExecStart** | `/usr/sbin/nftban suricata watch` |
| **Restart** | on-failure |

**Description:** Monitors Suricata EVE JSON logs and triggers bans based on configured filters and thresholds.

---

### nftban-login-monitor.service

Failed login detection service.

| Property | Value |
|----------|-------|
| **Type** | simple |
| **User** | nftban |
| **ExecStart** | `/usr/sbin/nftban loginmon watch` |
| **Restart** | on-failure |

**Description:** Monitors system authentication logs for failed login attempts and triggers bans.

---

## Timer-Activated Services

### nftban-health.service

Periodic health check with auto-heal.

| Property | Value |
|----------|-------|
| **Type** | oneshot |
| **User** | nftban |
| **ExecStart** | `/usr/bin/flock -n /var/cache/nftban/health.lock /usr/sbin/nftban health check --auto-heal --cache-status` |
| **Capabilities** | CAP_NET_ADMIN |

**Description:** Runs health checks and attempts automatic fixes for detected issues.

---

### nftban-watchdog.service

System resource monitoring.

| Property | Value |
|----------|-------|
| **Type** | oneshot |
| **User** | nftban |
| **ExecStart** | `/usr/sbin/nftban watchdog report --save` |

**Description:** Collects system metrics (CPU, memory, disk) and exports to Prometheus format.

---

### nftban-core-feeds.service

Threat feed updates.

| Property | Value |
|----------|-------|
| **Type** | oneshot |
| **User** | nftban |
| **ExecStart** | `/usr/sbin/nftban feeds update` |

**Description:** Downloads and processes threat intelligence feeds.

---

### nftban-maintenance.service

Periodic maintenance tasks.

| Property | Value |
|----------|-------|
| **Type** | oneshot |
| **User** | nftban |
| **ExecStart** | `/usr/sbin/nftban maintenance run` |

**Description:** Cleans old logs, rotates files, and performs garbage collection.

---

## Timer Schedule Table

| Timer | Schedule | RandomDelay | Description |
|-------|----------|-------------|-------------|
| `nftban-health.timer` | Every 5 minutes | 30s | Health checks |
| `nftban-watchdog.timer` | Every 1 minute | 10s | Resource monitoring |
| `nftban-core-feeds.timer` | Every 6 hours | 5min | Threat feed updates |
| `nftban-maintenance.timer` | Daily at 03:00 | 1h | Cleanup tasks |
| `nftban-core-geoip.timer` | Weekly on Sunday | 2h | GeoIP database update |
| `nftban-snapshot.timer` | Daily at 00:00 | 30min | State snapshots |
| `nftban-rollback.timer` | Every 15 minutes | 1min | Check pending rollbacks |
| `nftban-rbl-check.timer` | Every 12 hours | 30min | RBL status check |

### Timer Configuration Example

```ini
# /etc/systemd/system/nftban-health.timer
[Unit]
Description=NFTBan Health Check Timer

[Timer]
OnBootSec=2min
OnUnitActiveSec=5min
RandomizedDelaySec=30s
Persistent=true

[Install]
WantedBy=timers.target
```

---

## Security Hardening

All NFTBan services include systemd hardening. Example from `nftban-health.service`:

```ini
# Core hardening
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ProtectKernelTunables=true
ProtectKernelModules=true
ProtectControlGroups=true
RestrictSUIDSGID=true
LockPersonality=true

# Filesystem restrictions
ReadWritePaths=/var/lib/nftban /var/cache/nftban /var/log/nftban /run/nftban

# Network restrictions
RestrictAddressFamilies=AF_UNIX AF_NETLINK

# Resource limits
MemoryMax=128M
TasksMax=10
```

### Hardening Summary

| Service | PrivateTmp | ProtectSystem | MemoryMax | Capabilities |
|---------|------------|---------------|-----------|--------------|
| nftband | Yes | strict | 512M | CAP_NET_ADMIN |
| nftban-ui | Yes | strict | 256M | None |
| nftban-health | Yes | strict | 128M | CAP_NET_ADMIN |
| nftban-watchdog | Yes | strict | 256M | None |
| nftban-suricata | Yes | strict | 1G | CAP_NET_ADMIN |

---

## Management Commands

### Service Status

```bash
# Check all NFTBan services
systemctl list-units 'nftban-*'

# Detailed status
systemctl status nftban-ui.service

# Check logs
journalctl -u nftban-ui.service -f
```

### Timer Management

```bash
# List active timers
systemctl list-timers 'nftban-*'

# Trigger timer immediately
systemctl start nftban-health.service

# Disable a timer
systemctl disable nftban-watchdog.timer
```

### Troubleshooting

```bash
# Check for failed units
systemctl --failed | grep nftban

# View boot log for service
journalctl -b -u nftban-firewall-init.service

# Reset failed state
systemctl reset-failed nftban-suricata.service
```

### Dependency Analysis

```bash
# Show service dependencies
systemctl list-dependencies nftban-ui.service

# Show reverse dependencies
systemctl list-dependencies --reverse nftband.service

# Check boot order
systemd-analyze critical-chain nftban-ui.service
```

---

## File Locations

| Path | Description |
|------|-------------|
| `/etc/systemd/system/nftban-*.service` | Service unit files |
| `/etc/systemd/system/nftban-*.timer` | Timer unit files |
| `/usr/lib/systemd/system/nftban-*.service` | Package-installed units |
| `/etc/systemd/system/nftban-*.service.d/` | Override directories |

### Creating Overrides

```bash
# Create override directory
sudo systemctl edit nftban-ui.service

# This creates /etc/systemd/system/nftban-ui.service.d/override.conf
```

---

*Documentation for NFTBan v1.9.3 systemd integration. See source files in `/home/gituser/github/nftban/install/systemd/` for complete unit definitions.*
