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
    - [Elasticsearch](#elasticsearch-connector)
    - [Kafka](#kafka-connector)
    - [NDJSON File](#ndjson-file-connector)
    - [Record Format](#connector-record-format)
    - [Advanced Configuration](#advanced-connector-configuration)
    - [CLI Commands](#connector-cli-commands)
    - [Troubleshooting](#connector-troubleshooting)
- [Zabbix Integration](#zabbix-integration)
  - [Quick Start](#quick-start)
  - [Configuration](#configuration)
  - [Templates](#templates)
  - [Metrics Reference](#metrics-reference)
  - [Low-Level Discovery](#low-level-discovery)
  - [Troubleshooting](#troubleshooting)
- [CLI Commands](#cli-commands)
- [Configuration Reference](#configuration-reference)
- [Module Resource Metrics](#module-resource-metrics-v1110)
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
    "version": "1.10.0"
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

Generic export framework for streaming metrics and events to external systems.

| Connector | Description | Use Case |
|-----------|-------------|----------|
| `elasticsearch` | Bulk API with index templates | Log aggregation, Kibana dashboards |
| `kafka` | Pure Go producer | Event streaming, SIEM pipelines |
| `file` | NDJSON with rotation | Backup, compliance, offline analysis |
| `syslog` | RFC 5424 format | Traditional log aggregation |
| `webhook` | HTTP POST | Custom integrations, serverless |

**Quick start:**

```bash
# 1. Enable connectors in /etc/nftban/nftban.conf
NFTBAN_CONNECTOR_ENABLED="true"

# 2. Configure a connector (example: Elasticsearch)
NFTBAN_CONNECTOR_ES_ENABLED="true"
NFTBAN_CONNECTOR_ES_ADDRESSES="http://elasticsearch:9200"
NFTBAN_CONNECTOR_ES_INDEX="nftban-metrics"

# 3. Test
nftban connector test elasticsearch
```

#### Elasticsearch Connector

```bash
NFTBAN_CONNECTOR_ES_ENABLED="true"
NFTBAN_CONNECTOR_ES_ADDRESSES="http://localhost:9200"

# Authentication (choose one)
NFTBAN_CONNECTOR_ES_USERNAME=""
NFTBAN_CONNECTOR_ES_PASSWORD=""
# OR
NFTBAN_CONNECTOR_ES_API_KEY=""

# TLS
NFTBAN_CONNECTOR_ES_TLS_ENABLED="false"
NFTBAN_CONNECTOR_ES_TLS_SKIP_VERIFY="false"

# Index settings
NFTBAN_CONNECTOR_ES_INDEX="nftban-metrics"
NFTBAN_CONNECTOR_ES_INDEX_PATTERN="nftban-metrics-%Y.%m.%d"

# Performance
NFTBAN_CONNECTOR_ES_BULK_SIZE="1000"
NFTBAN_CONNECTOR_ES_FLUSH_INTERVAL="5"
```

**Index template** (auto-created by connector, or manually):

```json
PUT _index_template/nftban
{
  "index_patterns": ["nftban-*"],
  "template": {
    "settings": { "number_of_shards": 1, "number_of_replicas": 0 },
    "mappings": {
      "properties": {
        "timestamp": { "type": "date" },
        "host": { "type": "keyword" },
        "type": { "type": "keyword" },
        "source": { "type": "keyword" },
        "data": { "type": "object", "dynamic": true },
        "tags": { "type": "object", "dynamic": true }
      }
    }
  }
}
```

#### Kafka Connector

```bash
NFTBAN_CONNECTOR_KAFKA_ENABLED="true"
NFTBAN_CONNECTOR_KAFKA_BROKERS="localhost:9092"
NFTBAN_CONNECTOR_KAFKA_TOPIC="nftban-metrics"

# TLS
NFTBAN_CONNECTOR_KAFKA_TLS_ENABLED="false"

# SASL Authentication
NFTBAN_CONNECTOR_KAFKA_SASL_ENABLED="false"
NFTBAN_CONNECTOR_KAFKA_SASL_MECHANISM="PLAIN"  # PLAIN, SCRAM-SHA-256, SCRAM-SHA-512
NFTBAN_CONNECTOR_KAFKA_SASL_USERNAME=""
NFTBAN_CONNECTOR_KAFKA_SASL_PASSWORD=""

# Producer
NFTBAN_CONNECTOR_KAFKA_BATCH_SIZE="16384"
NFTBAN_CONNECTOR_KAFKA_ACKS="1"  # 0, 1, -1 (all)
```

#### NDJSON File Connector

Writes metrics to local files with automatic rotation and compression.

```bash
NFTBAN_CONNECTOR_FILE_ENABLED="true"
NFTBAN_CONNECTOR_FILE_DIR="/var/log/nftban/metrics"
NFTBAN_CONNECTOR_FILE_PREFIX="nftban"
NFTBAN_CONNECTOR_FILE_ROTATE_DAILY="true"
NFTBAN_CONNECTOR_FILE_ROTATE_SIZE="104857600"  # 100MB
NFTBAN_CONNECTOR_FILE_RETENTION_DAYS="30"
NFTBAN_CONNECTOR_FILE_COMPRESS="true"
```

Output: `/var/log/nftban/metrics/nftban-2026-01-22.ndjson.gz`

```bash
# View compressed files
zcat /var/log/nftban/metrics/nftban-2026-01-22.ndjson.gz | jq .

# Filter by type
zcat /var/log/nftban/metrics/*.ndjson.gz | jq 'select(.type == "event")'
```

#### Connector Record Format

All connectors use a standardized JSON record:

```json
{
  "timestamp": "2026-01-22T10:30:00Z",
  "host": "server1.example.com",
  "type": "metrics|event|alert|discovery",
  "source": "nftban",
  "version": "1.0",
  "data": {},
  "tags": {},
  "meta": {}
}
```

| Type | Description | Data Fields |
|------|-------------|-------------|
| `metrics` | Periodic snapshot | All metric values |
| `event` | Security event (ban, unban) | ip, action, module, reason |
| `alert` | Alert condition triggered | severity, message, threshold |
| `discovery` | LLD discovery data | discovery_type, items |

#### Advanced Connector Configuration

For complex setups, use YAML config files in `/etc/nftban/connectors/`:

```yaml
# /etc/nftban/connectors/elasticsearch.yaml
name: production-es
type: elasticsearch
enabled: true

connection:
  addresses:
    - https://es1.example.com:9200
    - https://es2.example.com:9200
  username: nftban
  password: ${NFTBAN_ES_PASSWORD}
  tls:
    enabled: true
    ca_cert: /etc/nftban/certs/es-ca.crt

index:
  name: nftban-metrics
  pattern: nftban-metrics-%Y.%m.%d

bulk:
  size: 1000
  flush_interval: 5s
```

Multiple connectors can run simultaneously:

```bash
NFTBAN_CONNECTOR_ES_ENABLED="true"
NFTBAN_CONNECTOR_FILE_ENABLED="true"
```

Filter data types per connector in YAML config:

```yaml
filters:
  types: [metrics, event]
  exclude_tags: [internal]
```

#### Connector CLI Commands

```bash
# List and status
nftban connector list
nftban connector list --status
nftban connector status elasticsearch

# Test connectivity
nftban connector test elasticsearch
nftban connector test --all

# Manual push
nftban connector push
nftban connector push --connector elasticsearch
nftban connector push --dry-run

# Push test event
nftban connector event --type test --message "Test event"
```

#### Connector Troubleshooting

```bash
# Test Elasticsearch
curl -s http://localhost:9200/_cluster/health | jq .

# Test Kafka
kafkacat -b localhost:9092 -L

# Check connector logs
journalctl -u nftban -f | grep -i connector

# Debug mode
NFTBAN_CONNECTOR_DEBUG="true" nftban connector push --dry-run --verbose
```

| Issue | Cause | Solution |
|-------|-------|----------|
| Connection refused | Service not running | Start ES/Kafka service |
| Authentication failed | Wrong credentials | Verify username/password |
| Index not created | No permissions | Grant index create permission |
| Messages not appearing | Topic doesn't exist | Create topic or enable auto-create |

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

**5. Open firewall ports:**

NFTBan hosts need outbound access to Zabbix server on port 10051:

```bash
# Allow outbound to Zabbix server (trapper port)
nftban port add 10051 tcp out
```

If using Zabbix agent on the monitored host (passive checks), also allow inbound:

```bash
# Zabbix agent passive checks (server connects to us)
nftban port add 10050 tcp in

# Zabbix agent active checks (we connect to server)
nftban port add 10051 tcp out
```

**6. Test:**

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
| Connection refused | Firewall blocking | `nftban port add 10051 tcp out` |
| Host not found | Wrong hostname | Verify `NFTBAN_ZABBIX_HOSTNAME` matches Zabbix host |
| Items not updating | Template not linked | Link NFTBan template to host |
| Agent not responding | Inbound blocked | `nftban port add 10050 tcp in` |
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

## Module Resource Metrics (v1.12.6)

NFTBan tracks resource usage per-module for capacity planning and performance monitoring.

### Timer Modules (Actual Measurements)

Timer modules run as separate systemd oneshot services, enabling actual resource tracking via systemd properties.

| Metric | Type | Description |
|--------|------|-------------|
| `nftban_module_feeds_last_run_duration_seconds` | gauge | Last feeds timer execution duration |
| `nftban_module_feeds_last_run_memory_bytes` | gauge | Peak memory used (MemoryPeak) |
| `nftban_module_feeds_last_run_status` | gauge | Exit status (1=success, 0=failed) |
| `nftban_module_rbl_last_run_duration_seconds` | gauge | Last RBL timer execution duration |
| `nftban_module_rbl_last_run_memory_bytes` | gauge | Peak memory used (MemoryPeak) |
| `nftban_module_rbl_last_run_status` | gauge | Exit status (1=success, 0=failed) |

### Embedded Modules (Estimated from Ban Ratios)

Embedded modules (portscan, ddos, geoban) share the daemon process. Resource usage is estimated using ban contribution ratios.

| Metric | Type | Description |
|--------|------|-------------|
| `nftban_module_portscan_cpu_percent_estimated` | gauge | Estimated CPU % allocated to portscan |
| `nftban_module_portscan_memory_percent_estimated` | gauge | Estimated memory % allocated to portscan |
| `nftban_module_ddos_cpu_percent_estimated` | gauge | Estimated CPU % allocated to DDoS |
| `nftban_module_ddos_memory_percent_estimated` | gauge | Estimated memory % allocated to DDoS |
| `nftban_module_geoban_cpu_percent_estimated` | gauge | Estimated CPU % (static ~5% of daemon) |
| `nftban_module_geoban_memory_percent_estimated` | gauge | Estimated memory % (static ~5% of daemon) |

**Estimation method:** Ban contribution ratio = module bans / total bans. Applied to daemon CPU/memory to estimate per-module impact.

---

## References

- [CLI Commands Reference](./CLI-Commands-Reference) — All CLI commands
- [Configuration Reference](./Configuration-Reference) — Full configuration options
- [Timer Schedule](./Timer-Schedule) — Timer architecture
- [FHS Compliance](./FHS-Compliance) — File locations and permissions
