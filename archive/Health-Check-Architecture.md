# Health Check Architecture

> **Archived.** This page describes an earlier NFTBan design and is kept for reference only; it is not maintained and may not match the current release. Current guide: [Health & Validation](Health-Model).

NFTBan's health check and auto-heal system for maintaining firewall reliability.

## Table of Contents

- [Overview](#overview)
- [Health Check Flow](#health-check-flow)
- [Auto-Heal Decision Tree](#auto-heal-decision-tree)
- [Service Dependencies](#service-dependencies)
- [Configuration](#configuration)
- [Security Model](#security-model)

---

## Overview

NFTBan includes a periodic health check system that:

1. **Monitors** system components (nftables, services, configuration)
2. **Detects** issues (missing rules, stopped services, stale locks)
3. **Heals** problems automatically when safe to do so
4. **Reports** status via cache files for UI display

### Components

| Component | Purpose | Trigger |
|-----------|---------|---------|
| `nftban health check` | CLI command for health checks | Manual or timer |
| `nftban-health.service` | Systemd oneshot service | Timer activation |
| `nftban-health.timer` | Periodic timer (default: 5 min) | systemd |
| `nftban-health-fix.service` | Root-level fixes (manual only) | Admin request |

---

## Health Check Flow

This diagram shows the complete flow of a health check invocation.

```mermaid
flowchart TD
    START([Timer/Manual Trigger]) --> LOCK{Acquire Lock?}

    LOCK -->|No - Already Running| EXIT1([Exit: Lock held])
    LOCK -->|Yes| CHECK1[Check nftables Status]

    CHECK1 --> NFT{nftables Active?}
    NFT -->|No| HEAL1[Restart nftables.service]
    NFT -->|Yes| CHECK2[Check NFTBan Tables]

    HEAL1 --> CHECK2

    CHECK2 --> TABLES{Tables Exist?}
    TABLES -->|No| HEAL2[Reinitialize Tables<br/>via CAP_NET_ADMIN]
    TABLES -->|Yes| CHECK3[Check Core Services]

    HEAL2 --> CHECK3

    CHECK3 --> SVC{Services Running?}
    SVC -->|Some Stopped| HEAL3[Restart via Polkit<br/>allowlist]
    SVC -->|All Running| CHECK4[Check Lock Files]

    HEAL3 --> CHECK4

    CHECK4 --> LOCKS{Stale Locks?}
    LOCKS -->|Yes| HEAL4[Remove Stale Locks]
    LOCKS -->|No| CHECK5[Check Disk Space]

    HEAL4 --> CHECK5

    CHECK5 --> DISK{Disk OK?}
    DISK -->|Low| WARN1[Log Warning]
    DISK -->|OK| RESULT

    WARN1 --> RESULT

    RESULT[Compile Health Report] --> CACHE[Write to Cache]
    CACHE --> EXIT2([Exit with Status Code])

    style START fill:#4fc3f7
    style EXIT1 fill:#ffb74d
    style EXIT2 fill:#81c784
    style HEAL1 fill:#ef5350
    style HEAL2 fill:#ef5350
    style HEAL3 fill:#ef5350
    style HEAL4 fill:#ef5350
```

**Exit Codes:**
- `0` - All checks passed
- `1` - Warnings detected (non-critical issues)
- `2` - Errors detected (critical issues)

---

## Auto-Heal Decision Tree

The auto-heal system follows strict rules about what can be fixed automatically.

```mermaid
flowchart TD
    subgraph "Detection"
        ISSUE[Issue Detected] --> TYPE{Issue Type?}
    end

    subgraph "nftables Issues"
        TYPE -->|Tables Missing| NFT1{User has CAP_NET_ADMIN?}
        NFT1 -->|Yes| FIX_NFT[Reinitialize Tables]
        NFT1 -->|No| SKIP1[Skip - Log Only]
    end

    subgraph "Service Issues"
        TYPE -->|Service Stopped| SVC1{Service in Polkit Allowlist?}
        SVC1 -->|Yes| FIX_SVC[Restart via systemctl]
        SVC1 -->|No| SKIP2[Skip - Manual Required]
    end

    subgraph "File Issues"
        TYPE -->|Stale Lock| LOCK1{Lock Age > Threshold?}
        LOCK1 -->|Yes| FIX_LOCK[Remove Lock File]
        LOCK1 -->|No| SKIP3[Skip - Recent Lock]

        TYPE -->|Permissions| PERM1{User is root?}
        PERM1 -->|Yes| FIX_PERM[Fix Permissions]
        PERM1 -->|No| SKIP4[Skip - Use health-fix]
    end

    subgraph "System Issues"
        TYPE -->|Low Disk| DISK1[Log Warning Only]
        TYPE -->|High Memory| MEM1[Log Warning Only]
    end

    FIX_NFT --> RESULT[Log Action Taken]
    FIX_SVC --> RESULT
    FIX_LOCK --> RESULT
    FIX_PERM --> RESULT
    SKIP1 --> LOG[Log Skip Reason]
    SKIP2 --> LOG
    SKIP3 --> LOG
    SKIP4 --> LOG
    DISK1 --> LOG
    MEM1 --> LOG

    style FIX_NFT fill:#81c784
    style FIX_SVC fill:#81c784
    style FIX_LOCK fill:#81c784
    style FIX_PERM fill:#81c784
    style SKIP1 fill:#ffb74d
    style SKIP2 fill:#ffb74d
    style SKIP3 fill:#ffb74d
    style SKIP4 fill:#ffb74d
```

### Polkit Allowlist

The health service can only restart services in the Polkit allowlist.

**File:** `/usr/share/polkit-1/rules.d/10-nftban-systemd.rules`

**Allowed Services:**
- `nftban-core.service`
- `nftban-ui.service`
- `nftband.service`
- `nftban-watchdog.service`
- `nftban-suricata.service`

### Schema Protection (v1.17.5+)

The autoheal system includes schema protection that runs every 15 minutes via `nftban-maintenance.timer`.

**Checks performed:**

| Check | Action | Since |
|-------|--------|-------|
| cPanel xt-target rules | Auto-fix nftables.conf | v1.17.5 |
| Rogue tables (ip raw, ip6 raw) | Auto-delete | v1.17.6 |
| Schema validation | Log errors | v1.17.6 |

**Rogue Table Detection:**

Tables created by `iptables-nft`, Docker, or fail2ban can corrupt NFTBan schema:

```bash
# Allowed tables
table ip nftban      # NFTBan IPv4
table ip6 nftban     # NFTBan IPv6
table inet filter    # System default (OK)

# Rogue tables (auto-deleted by autoheal)
table ip raw         # Created by iptables-nft
table ip6 raw        # Created by iptables-nft
table ip filter      # Created by iptables-nft
table ip nat         # Created by Docker
```

**Manual Schema Repair:**

```bash
# Rebuild schema (keeps IPs)
nftban firewall rebuild

# Complete reset (fresh start)
nftban firewall reset --force
```

---

## Service Dependencies

The following diagram shows service startup order and dependencies.

```mermaid
flowchart TD
    subgraph "Boot Order"
        NETWORK[network.target] --> NFTABLES[nftables.service]
        NFTABLES --> INIT[nftban-firewall-init.service]
        INIT --> DAEMON[nftband.service]
        INIT --> UI[nftban-ui.service]
        INIT --> WATCHDOG[nftban-watchdog.timer]
        INIT --> HEALTH[nftban-health.timer]
    end

    subgraph "Runtime Services"
        DAEMON --> SURI[nftban-suricata.service]
        DAEMON --> LOGIN[nftban-login-monitor.service]
        UI --> AUTH[nftban-ui-auth.service]
    end

    subgraph "Timer-Activated"
        HEALTH --> HEALTH_SVC[nftban-health.service]
        WATCHDOG --> WATCH_SVC[nftban-watchdog.service]
        FEEDS_T[nftban-core-feeds.timer] --> FEEDS[nftban-core-feeds.service]
        MAINT_T[nftban-maintenance.timer] --> MAINT[nftban-maintenance.service]
    end

    style NETWORK fill:#90caf9
    style NFTABLES fill:#90caf9
    style INIT fill:#a5d6a7
    style DAEMON fill:#ffcc80
    style UI fill:#ffcc80
```

### Service Descriptions

| Service | Type | Purpose |
|---------|------|---------|
| `nftban-firewall-init.service` | oneshot | Initialize nftables rules at boot |
| `nftband.service` | daemon | IPC, metrics, event processing |
| `nftban-ui.service` | daemon | Web dashboard on port 3940 |
| `nftban-ui-auth.service` | daemon | PAM authentication helper |
| `nftban-health.service` | oneshot | Periodic health check |
| `nftban-watchdog.service` | oneshot | System metrics collection |
| `nftban-suricata.service` | daemon | Suricata EVE log processor |

---

## Configuration

### Timer Configuration

**File:** `/etc/systemd/system/nftban-health.timer`

```ini
[Timer]
OnBootSec=2min
OnUnitActiveSec=5min
RandomizedDelaySec=30s
Persistent=true

[Install]
WantedBy=timers.target
```

### Health Check Options

| Flag | Default | Description |
|------|---------|-------------|
| `--auto-heal` | off | Enable automatic fixes |
| `--cache-status` | off | Write result to cache file |
| `--verbose` | off | Detailed output |
| `--json` | off | JSON output format |

### Thresholds

| Check | Warning | Error |
|-------|---------|-------|
| Disk Space | < 20% free | < 5% free |
| Memory | > 80% used | > 95% used |
| Lock Age | > 1 hour | > 4 hours |
| Service Restarts | > 3/hour | > 10/hour |

---

## Security Model

### Privilege Separation

```mermaid
flowchart LR
    subgraph "nftban user"
        A["Health Check with CAP_NET_ADMIN"]
        B["Read Process Info"]
        C["Restart Allowed Services"]
        D["Write State Data"]
    end

    subgraph "root only"
        E["System Config Changes"]
        F["Arbitrary Service Restarts"]
        G["Permission Fixes"]
        H["Package Operations"]
    end

    A -.->|via Polkit| C
    A -->|nft list/add| NFT["nftables"]
    E -.->|health-fix service| G
```

### Capability Requirements

| Operation | Required Capability | Notes |
|-----------|-------------------|-------|
| `nft list` | CAP_NET_ADMIN | Read nftables state |
| `nft add` | CAP_NET_ADMIN | Modify rules |
| Service restart | Polkit allowlist | Limited to NFTBan services |
| Log reading | File permissions | /var/log/nftban owned by nftban |
| Cache writing | File permissions | /var/cache/nftban owned by nftban |

### Systemd Hardening

The health service includes comprehensive hardening:

```ini
# From nftban-health.service
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ProtectKernelTunables=true
ProtectKernelModules=true
ProtectControlGroups=true
RestrictSUIDSGID=true
LockPersonality=true
MemoryMax=128M
TasksMax=10
```

---

## Cache File Format

Health check results are cached for UI display.

**File:** `/var/cache/nftban/health.cache`

```json
{
  "timestamp": "2026-02-06T14:30:00Z",
  "status": "ok",
  "checks": {
    "nftables": {"status": "ok", "message": "Active with 1250 rules"},
    "services": {"status": "ok", "message": "5/5 running"},
    "disk": {"status": "warning", "message": "18% free on /var"},
    "memory": {"status": "ok", "message": "45% used"}
  },
  "last_heal": "2026-02-06T14:25:00Z",
  "heal_actions": ["Removed stale lock: /run/nftban/sync.lock"]
}
```

---

## Monitoring Integration

### Prometheus Metrics

Health status is exposed via Prometheus metrics at `/var/lib/nftban/metrics/health.prom`:

```
# HELP nftban_health_status Health check status (0=error, 1=warning, 2=ok)
# TYPE nftban_health_status gauge
nftban_health_status 2

# HELP nftban_health_checks_total Total health checks run
# TYPE nftban_health_checks_total counter
nftban_health_checks_total 1547

# HELP nftban_health_heals_total Total auto-heal actions
# TYPE nftban_health_heals_total counter
nftban_health_heals_total 12
```

### Alerting

Configure alerting based on health status:

```yaml
# Example Prometheus alert rule
- alert: NFTBanHealthError
  expr: nftban_health_status == 0
  for: 10m
  labels:
    severity: critical
  annotations:
    summary: "NFTBan health check failing"
```

---

*Documentation based on NFTBan v1.18.0 health check implementation.*
