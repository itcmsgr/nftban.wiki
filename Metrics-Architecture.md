# NFTBan Metrics Architecture

**Version:** 1.6.0

---

## Overview

NFTBan uses a **file-based metrics backend** with optional export adapters. The architecture is simple and efficient:

- **Backend**: `stats.json` + `bans.log` (native storage)
- **Collection**: Unified exporter with collection groups
- **Export**: Optional adapters (Prometheus, Zabbix, connectors)

**Important:** NFTBan works perfectly without external metrics systems. Prometheus is an **optional adapter**, disabled by default.

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        NFTBan Metrics Architecture                       │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │                    NATIVE BACKEND (Always Active)                │   │
│   │                                                                 │   │
│   │   /var/lib/nftban/stats.json    ← Live statistics              │   │
│   │   /var/log/nftban/bans.log      ← Ban history                  │   │
│   │                                                                 │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │                    UNIFIED EXPORTER                              │   │
│   │                    nftban-unified-exporter.timer (60s)           │   │
│   │                                                                 │   │
│   │   Collection Groups:                                            │   │
│   │   ├── live       (60s)   - Active bans, events, daemon status   │   │
│   │   ├── extended   (5min)  - Feed stats, module health            │   │
│   │   └── inventory  (1hr)   - Server info, configuration state     │   │
│   │                                                                 │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│              ┌───────────────┼───────────────┐                          │
│              ▼               ▼               ▼                          │
│   ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐          │
│   │   PROMETHEUS    │ │     ZABBIX      │ │   CONNECTORS    │          │
│   │   (Optional)    │ │   (Optional)    │ │   (Optional)    │          │
│   │                 │ │                 │ │                 │          │
│   │ OFF by default  │ │ zabbix_sender   │ │ ES, Kafka, etc  │          │
│   │ textfile format │ │ trapper proto   │ │ file export     │          │
│   └─────────────────┘ └─────────────────┘ └─────────────────┘          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Native Backend

NFTBan stores all metrics data locally in simple, efficient formats:

### stats.json

Location: `/var/lib/nftban/stats.json`

Contains real-time statistics:
- Active ban count
- Total bans/unbans
- Events processed
- Module status
- Feed statistics

```json
{
  "timestamp": "2026-01-25T10:30:00Z",
  "daemon": {
    "uptime": 86400,
    "status": "running",
    "version": "1.6.0"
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

Location: `/var/log/nftban/bans.log`

Structured log of all ban events:
```
2026-01-25T10:30:15Z BAN 1.2.3.4 reason=ssh_brute module=login duration=3600
2026-01-25T10:35:22Z UNBAN 1.2.3.4 reason=timeout
```

---

## Unified Exporter

The **unified exporter** is the single collection and export mechanism for all metrics targets. It replaces multiple legacy exporters with one efficient timer.

### Timer

- **Name**: `nftban-unified-exporter.timer`
- **Interval**: 60 seconds
- **Boot delay**: 45 seconds
- **Jitter**: 30 seconds (deterministic per host)

### Collection Groups

Metrics are organized into collection groups with different frequencies:

| Group | Interval | Metrics |
|-------|----------|---------|
| **live** | 60s | Active bans, event rate, daemon status, queue depth |
| **extended** | 5min | Feed stats, module health, nftables counters |
| **inventory** | 1hr | Server info, CPU/memory, OS version, config state |

### Enable/Disable

```bash
# Enable unified exporter
systemctl enable --now nftban-unified-exporter.timer

# Check status
systemctl status nftban-unified-exporter.timer

# View recent runs
journalctl -u nftban-unified-exporter.service --since '1 hour ago'
```

---

## Export Adapters

### Prometheus (Optional - OFF by Default)

Prometheus export is an **optional adapter** that writes metrics in textfile format for node_exporter to scrape.

**Configuration:**
```bash
# /etc/nftban/nftban.conf
NFTBAN_EXPORT_PROMETHEUS="false"  # Default: OFF
```

**Enable Prometheus export:**
```bash
# Edit config
sudo sed -i 's/NFTBAN_EXPORT_PROMETHEUS="false"/NFTBAN_EXPORT_PROMETHEUS="true"/' /etc/nftban/nftban.conf

# Or use CLI
nftban config set NFTBAN_EXPORT_PROMETHEUS=true
```

**Metrics location:**
```
/var/lib/node_exporter/textfile_collector/nftban.prom
```

**Note:** You need node_exporter installed and configured to scrape textfile_collector directory.

### Zabbix (Optional)

Zabbix export uses the native `zabbix_sender` protocol to push metrics directly to Zabbix servers.

**Configuration:** `/etc/nftban/conf.d/zabbix.conf`

```bash
NFTBAN_ZABBIX_ENABLED="YES"
NFTBAN_ZABBIX_SERVER="zabbix.example.com"
NFTBAN_ZABBIX_PORT="10051"
```

See [Zabbix Integration](Zabbix-Integration) for full documentation.

### Connectors (Optional)

Generic connectors for enterprise integrations:
- Elasticsearch/OpenSearch
- Kafka
- Syslog (RFC 5424)
- Webhook
- File export (NDJSON)

**Configuration:** `/etc/nftban/conf.d/connectors.conf`

See [Connectors Guide](Connectors-Guide) for full documentation.

---

## CLI Reference

### Status Commands

```bash
# Show metrics status
nftban metrics status

# Show what would be exported (dry run)
nftban metrics export --dry-run

# Validate export pipeline
nftban metrics pipeline
```

### Configuration

```bash
# Show metrics configuration
nftban metrics config

# Enable Prometheus export
nftban config set NFTBAN_EXPORT_PROMETHEUS=true

# Disable Prometheus export
nftban config set NFTBAN_EXPORT_PROMETHEUS=false
```

---

## Configuration Reference

All metrics settings are in `/etc/nftban/nftban.conf`:

```bash
# =============================================================================
# METRICS CONFIGURATION
# =============================================================================

# Export adapters (all optional, all OFF by default)
NFTBAN_EXPORT_PROMETHEUS="false"     # Write textfile for node_exporter
NFTBAN_EXPORT_ENABLED="true"         # Master switch for unified exporter

# Collection intervals (managed by unified exporter)
# These are built-in and not typically changed:
# - live: 60s
# - extended: 5min
# - inventory: 1hr

# Prometheus textfile location (if enabled)
NFTBAN_PROMETHEUS_TEXTFILE="/var/lib/node_exporter/textfile_collector/nftban.prom"
```

| Variable | Default | Description |
|----------|---------|-------------|
| `NFTBAN_EXPORT_ENABLED` | "true" | Enable unified exporter |
| `NFTBAN_EXPORT_PROMETHEUS` | "false" | Enable Prometheus textfile export |
| `NFTBAN_PROMETHEUS_TEXTFILE` | (path) | Prometheus metrics file location |

---

## Migration from Legacy

If you were using VictoriaMetrics or multiple exporters, migrate to the unified architecture:

```bash
# 1. Disable any legacy exporters
systemctl disable --now nftban-metrics-exporter.timer 2>/dev/null || true
systemctl disable --now nftban-zabbix-exporter.timer 2>/dev/null || true
systemctl disable --now nftban-connector-exporter.timer 2>/dev/null || true

# 2. Enable unified exporter
systemctl enable --now nftban-unified-exporter.timer

# 3. Verify
systemctl list-timers 'nftban-*'
```

---

## See Also

- **[Configuration Reference](Configuration-Reference)** - Full config options
- **[CLI Commands Reference](CLI-Commands-Reference)** - All metrics commands
- **[Zabbix Integration](Zabbix-Integration)** - Zabbix export setup
- **[Connectors Guide](Connectors-Guide)** - ES, Kafka, syslog export
- **[Timer Schedule](Timer-Schedule)** - Timer architecture
