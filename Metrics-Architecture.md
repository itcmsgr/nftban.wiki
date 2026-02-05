# Metrics Architecture

NFTBan uses a file-based metrics backend with optional export adapters. No external metrics system is required.

---

## Table of Contents

- [Architecture](#architecture)
- [Native Backend](#native-backend)
- [Unified Exporter](#unified-exporter)
- [Export Adapters](#export-adapters)
  - [Prometheus](#prometheus)
  - [Zabbix](#zabbix)
  - [Connectors](#connectors)
- [Zabbix Integration](#zabbix-integration)
  - [Quick Start](#quick-start)
  - [Configuration](#configuration)
  - [Templates](#templates)
  - [Metrics Reference](#metrics-reference)
  - [Low-Level Discovery](#low-level-discovery)
  - [Troubleshooting](#troubleshooting)
- [CLI Commands](#cli-commands)
- [Configuration Reference](#configuration-reference)
- [References](#references)

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                  NATIVE BACKEND (Always Active)              │
│                                                              │
│   /var/lib/nftban/stats.json    ← Live statistics            │
│   /var/log/nftban/bans.log      ← Ban history                │
└──────────────────────┬───────────────────────────────────────┘
                       ▼
┌─────────────────────────────────────────────────────────────┐
│                  UNIFIED EXPORTER                            │
│                  nftban-unified-exporter.timer (60s)          │
│                                                              │
│   Collection Groups:                                         │
│   ├── live       (60s)   Active bans, events, daemon status  │
│   ├── extended   (5min)  Feed stats, module health            │
│   └── inventory  (1hr)   Server info, configuration state     │
└──────┬──────────────┬──────────────────┬─────────────────────┘
       ▼              ▼                  ▼
  ┌──────────┐  ┌──────────┐      ┌───────────┐
  │PROMETHEUS│  │  ZABBIX  │      │CONNECTORS │
  │(Optional)│  │(Optional)│      │(Optional) │
  │ OFF      │  │ trapper  │      │ ES, Kafka │
  │ textfile │  │ protocol │      │ syslog    │
  └──────────┘  └──────────┘      └───────────┘
```

---

## Native Backend

Always active. No configuration required.

### stats.json

**Location:** `/var/lib/nftban/stats.json`

```json
{
  "timestamp": "2026-01-25T10:30:00Z",
  "daemon": {
    "uptime": 86400,
    "status": "running",
    "version": "1.9.4"
  },
  "bans": {
    "active": 142,
    "total": 5832,
    "temporary": 98,
    "permanent": 44
  },
  "events": {
    "processed": 125000,
    "rate": 2.5
  }
}
```

### bans.log

**Location:** `/var/log/nftban/bans.log`

```
2026-01-25T10:30:15Z BAN 1.2.3.4 reason=ssh_brute module=login duration=3600
2026-01-25T10:35:22Z UNBAN 1.2.3.4 reason=timeout
```

---

## Unified Exporter

Single collection and export mechanism for all metrics targets. Replaces legacy per-adapter exporters.

**Timer:** `nftban-unified-exporter.timer`
**Interval:** 60 seconds | **Boot delay:** 45s | **Jitter:** 30s (deterministic per host)

### Collection Groups

| Group | Interval | Metrics |
|-------|----------|---------|
| live | 60s | Active bans, event rate, daemon status, queue depth |
| extended | 5min | Feed stats, module health, nftables counters |
| inventory | 1hr | Server info, CPU/memory, OS version, config state |

### Enable

```bash
systemctl enable --now nftban-unified-exporter.timer
systemctl status nftban-unified-exporter.timer
journalctl -u nftban-unified-exporter.service --since '1 hour ago'
```

---

## Export Adapters

All adapters are optional and off by default.

### Prometheus

Writes metrics in textfile format for `node_exporter` to scrape.

```bash
# Enable
nftban config set NFTBAN_EXPORT_PROMETHEUS=true

# Disable (default)
nftban config set NFTBAN_EXPORT_PROMETHEUS=false

# Check status
nftban metrics status
```

**Output file:** `/var/lib/node_exporter/textfile_collector/nftban.prom`

Requires `node_exporter` with textfile collector enabled.

### Zabbix

Uses native `zabbix_sender` trapper protocol. See [Zabbix Integration](#zabbix-integration) below.

### Connectors

Generic export to external systems.

| Connector | Description |
|-----------|-------------|
| `elasticsearch` | Elasticsearch/OpenSearch export |
| `kafka` | Apache Kafka topic export |
| `syslog` | RFC 5424 syslog export |
| `webhook` | HTTP POST to custom endpoint |
| `file` | NDJSON file export |

**Configuration:** `/etc/nftban/conf.d/connectors.conf`

```bash
nftban connector list
nftban connector add elasticsearch --url=http://es:9200 --index=nftban
nftban connector test elasticsearch
nftban connector enable elasticsearch
```

See [Connectors Guide](./Connectors-Guide) for full documentation.

---

## Zabbix Integration

Native Zabbix integration via trapper protocol with TLS/PSK encryption and Low-Level Discovery (LLD).

### Quick Start

**1. Configure Zabbix export:**

Edit `/etc/nftban/conf.d/zabbix.conf`:

```bash
NFTBAN_ZABBIX_ENABLED="YES"
NFTBAN_ZABBIX_SERVER="zabbix.example.com"
NFTBAN_ZABBIX_PORT="10051"
NFTBAN_ZABBIX_HOSTNAME=""    # Leave empty for system hostname
```

**2. Enable the unified exporter:**

```bash
systemctl enable --now nftban-unified-exporter.timer
```

**3. Import Zabbix template:**

Templates are at `/usr/share/nftban/templates/zabbix/`:

| Zabbix Version | Template File | Format |
|----------------|---------------|--------|
| 7.0+ | `nftban_template_7x.yaml` | YAML (`template_groups`) |
| 6.x | `nftban_template_6x.yaml` | YAML (`groups`) |
| 5.x | `nftban_template_5x.xml` | XML |

Import via: **Data collection > Templates > Import**

**4. Link template to host:**

**Configuration > Hosts** > Select host > **Templates** tab > Link `NFTBan` template.

**5. Test:**

```bash
nftban zabbix test
```

### Configuration

**Basic settings** (`/etc/nftban/conf.d/zabbix.conf`):

| Setting | Default | Description |
|---------|---------|-------------|
| `NFTBAN_ZABBIX_ENABLED` | `false` | Enable Zabbix export |
| `NFTBAN_ZABBIX_SERVER` | (empty) | Primary Zabbix server |
| `NFTBAN_ZABBIX_PORT` | `10051` | Trapper port |
| `NFTBAN_ZABBIX_HOSTNAME` | `auto` | Host name in Zabbix |
| `NFTBAN_ZABBIX_INTERVAL` | `60` | Push interval (seconds) |

**Multi-target / failover:**

| Setting | Default | Description |
|---------|---------|-------------|
| `NFTBAN_ZABBIX_SERVER_SECONDARY` | (empty) | Secondary server |
| `NFTBAN_ZABBIX_PORT_SECONDARY` | `10051` | Secondary port |
| `NFTBAN_ZABBIX_SEND_MODE` | `failover` | `all`, `primary`, or `failover` |

**TLS/PSK encryption:**

| Setting | Default | Description |
|---------|---------|-------------|
| `NFTBAN_ZABBIX_TLS_ENABLED` | `false` | Enable TLS |
| `NFTBAN_ZABBIX_TLS_PSK_IDENTITY` | (empty) | PSK identity string |
| `NFTBAN_ZABBIX_TLS_PSK_FILE` | (empty) | Path to PSK file |

**Advanced:**

| Setting | Default | Description |
|---------|---------|-------------|
| `NFTBAN_ZABBIX_BATCH_SIZE` | `100` | Max metrics per batch |
| `NFTBAN_ZABBIX_RETRY_COUNT` | `3` | Retry attempts |
| `NFTBAN_ZABBIX_RETRY_INTERVAL` | `5` | Seconds between retries |
| `NFTBAN_ZABBIX_LLD_INTERVAL` | `0` | LLD refresh (0 = sync with metrics) |

### Templates

Zabbix 7.0 uses `template_groups` instead of `groups` in YAML. Use the matching template version.

### Metrics Reference

**Daemon:**

| Key | Type | Description |
|-----|------|-------------|
| `nftban.daemon.uptime` | Counter | Uptime in seconds |
| `nftban.daemon.version` | Text | Version string |
| `nftban.daemon.status` | Gauge | 1=running, 0=stopped |
| `nftban.daemon.pid` | Gauge | Process ID |

**Bans:**

| Key | Type | Description |
|-----|------|-------------|
| `nftban.bans.active` | Gauge | Active bans |
| `nftban.bans.total` | Counter | Total bans since start |
| `nftban.bans.temporary` | Gauge | Temporary bans |
| `nftban.bans.permanent` | Gauge | Permanent bans |
| `nftban.bans.rate` | Gauge | Bans per minute |
| `nftban.unbans.total` | Counter | Total unbans since start |

**Events:**

| Key | Type | Description |
|-----|------|-------------|
| `nftban.events.processed` | Counter | Events processed total |
| `nftban.events.dropped` | Counter | Events dropped total |
| `nftban.events.rate` | Gauge | Events per second |
| `nftban.events.queue_size` | Gauge | Event queue size |

**Feeds:**

| Key | Type | Description |
|-----|------|-------------|
| `nftban.feeds.enabled` | Gauge | Enabled feed count |
| `nftban.feeds.loaded` | Gauge | Loaded feeds |
| `nftban.feeds.failed` | Gauge | Failed feeds |
| `nftban.feeds.ips_total` | Gauge | Total IPs from feeds |
| `nftban.feeds.last_update` | Timestamp | Last update time |

**NFTables:**

| Key | Type | Description |
|-----|------|-------------|
| `nftban.nftables.rules_total` | Gauge | Total rules |
| `nftban.nftables.sets_total` | Gauge | Total sets |
| `nftban.nftables.elements_total` | Gauge | Total set elements |
| `nftban.nftables.apply_latency` | Gauge | Apply latency (ms) |
| `nftban.nftables.apply_errors` | Counter | Apply errors |

**Server inventory:**

| Key | Type | Description |
|-----|------|-------------|
| `nftban.server.hostname` | Text | Short hostname |
| `nftban.server.fqdn` | Text | Fully qualified domain name |
| `nftban.server.os` | Text | OS identifier |
| `nftban.server.os_release` | Text | OS pretty name |
| `nftban.server.kernel` | Text | Kernel version |
| `nftban.server.arch` | Text | Architecture |
| `nftban.server.cpu_cores` | Gauge | CPU core count |
| `nftban.server.cpu_model` | Text | CPU model |
| `nftban.server.memory_total` | Gauge | Total RAM (bytes) |
| `nftban.server.memory_available` | Gauge | Available RAM (bytes) |
| `nftban.server.uptime` | Counter | Server uptime (seconds) |
| `nftban.server.primary_ip` | Text | Primary IPv4 address |
| `nftban.server.virtualization` | Text | VM type (kvm, vmware, docker, none) |
| `nftban.server.cloud_provider` | Text | Cloud provider (aws, gcp, azure) |
| `nftban.server.load_1m` | Float | 1-minute load average |
| `nftban.server.load_5m` | Float | 5-minute load average |
| `nftban.server.load_15m` | Float | 15-minute load average |

### Low-Level Discovery

Automatic discovery for dynamic entities.

| Discovery Key | Macro | Description |
|---------------|-------|-------------|
| `nftban.discovery.modules` | `{#MODULE}` | Protection modules |
| `nftban.discovery.interfaces` | `{#INTERFACE}` | Network interfaces |
| `nftban.discovery.countries` | `{#COUNTRY}` | Blocked countries |
| `nftban.discovery.feeds` | `{#FEED}` | Threat feeds |
| `nftban.discovery.timers` | `{#TIMER}` | Systemd timers |

**Item prototypes created per discovery:**

```
nftban.module.status[{#MODULE}]
nftban.module.bans[{#MODULE}]
nftban.module.events[{#MODULE}]

nftban.feed.status[{#FEED}]
nftban.feed.ips[{#FEED}]
nftban.feed.last_update[{#FEED}]
```

### Troubleshooting

```bash
# Test connectivity
nc -zv zabbix.example.com 10051

# Test with zabbix_sender directly
zabbix_sender -z zabbix.example.com -p 10051 -s "$(hostname)" -k "nftban.test" -o 1

# Check exporter logs
journalctl -u nftban-unified-exporter.service -f | grep -i zabbix

# Dry run
nftban zabbix push --dry-run --verbose
```

| Issue | Cause | Fix |
|-------|-------|-----|
| Connection refused | Firewall blocking | Allow outbound 10051/tcp |
| Host not found | Wrong hostname | Verify `NFTBAN_ZABBIX_HOSTNAME` matches Zabbix host |
| Items not updating | Template not linked | Link NFTBan template to host |
| TLS handshake failed | PSK mismatch | Verify PSK identity and key file |

---

## CLI Commands

### Metrics

```bash
nftban metrics status
nftban metrics pipeline
nftban metrics export --dry-run
nftban metrics config
```

### Zabbix

```bash
nftban zabbix status
nftban zabbix status --verbose
nftban zabbix test
nftban zabbix push
nftban zabbix push --dry-run
nftban zabbix discovery
nftban zabbix config
```

---

## Configuration Reference

**Metrics settings** (`/etc/nftban/nftban.conf`):

| Variable | Default | Description |
|----------|---------|-------------|
| `NFTBAN_EXPORT_ENABLED` | `true` | Master switch for unified exporter |
| `NFTBAN_EXPORT_PROMETHEUS` | `false` | Enable Prometheus textfile export |
| `NFTBAN_PROMETHEUS_TEXTFILE` | `/var/lib/node_exporter/textfile_collector/nftban.prom` | Prometheus output file |

**Zabbix settings** (`/etc/nftban/conf.d/zabbix.conf`): See [Configuration](#configuration) above.

### Migration from Legacy Exporters

```bash
# Disable legacy exporters
systemctl disable --now nftban-metrics-exporter.timer 2>/dev/null || true
systemctl disable --now nftban-zabbix-exporter.timer 2>/dev/null || true

# Enable unified exporter
systemctl enable --now nftban-unified-exporter.timer

# Verify
systemctl list-timers 'nftban-*'
```

---

## References

- [CLI Commands Reference](./CLI-Commands-Reference) — All CLI commands
- [Connectors Guide](./Connectors-Guide) — Elasticsearch, Kafka, syslog, webhook export
- [Configuration Reference](./Configuration-Reference) — Full configuration options
- [Timer Schedule](./Timer-Schedule) — Timer architecture
- [FHS Compliance](./FHS-Compliance) — File locations and permissions
