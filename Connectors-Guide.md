# Connectors Guide

**Version:** 1.3.0 | **Added:** January 2026

NFTBan provides a generic connector framework for exporting metrics and events to external systems including Elasticsearch, Kafka, syslog, webhooks, and files.

---

## Overview

Connectors enable streaming NFTBan data to various backends for:

- **Centralized logging** - Aggregate security events across servers
- **SIEM integration** - Feed data to security information systems
- **Analytics** - Long-term storage for trend analysis
- **Alerting** - Trigger external alerting systems

### Supported Connectors

| Connector | Description | Use Case |
|-----------|-------------|----------|
| **Elasticsearch** | Bulk API with index templates | Log aggregation, Kibana dashboards |
| **Kafka** | Pure Go producer | Event streaming, SIEM pipelines |
| **NDJSON File** | Local file with rotation | Backup, compliance, offline analysis |
| **Syslog** | RFC 5424 format | Traditional log aggregation |
| **Webhook** | HTTP POST | Custom integrations, serverless |

---

## Quick Start

### 1. Enable Connectors

Edit `/etc/nftban/nftban.conf`:

```bash
# Enable generic connectors
NFTBAN_CONNECTOR_ENABLED="true"
```

### 2. Configure a Connector

Example: Enable Elasticsearch connector:

```bash
NFTBAN_CONNECTOR_ES_ENABLED="true"
NFTBAN_CONNECTOR_ES_ADDRESSES="http://elasticsearch:9200"
NFTBAN_CONNECTOR_ES_INDEX="nftban-metrics"
```

### 3. Test Connection

```bash
nftban connector test elasticsearch
```

---

## Elasticsearch Connector

### Configuration

```bash
# Enable Elasticsearch
NFTBAN_CONNECTOR_ES_ENABLED="true"

# Connection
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

### Index Template

The connector automatically creates an index template. Manual creation:

```json
PUT _index_template/nftban
{
  "index_patterns": ["nftban-*"],
  "template": {
    "settings": {
      "number_of_shards": 1,
      "number_of_replicas": 0
    },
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

### Kibana Dashboard

Import the pre-built dashboard from `/usr/share/nftban/dashboards/grafana/nftban-overview.json` or create custom visualizations using the indexed data.

---

## Kafka Connector

### Configuration

```bash
# Enable Kafka
NFTBAN_CONNECTOR_KAFKA_ENABLED="true"

# Brokers (comma-separated)
NFTBAN_CONNECTOR_KAFKA_BROKERS="localhost:9092"

# Topic
NFTBAN_CONNECTOR_KAFKA_TOPIC="nftban-metrics"

# TLS
NFTBAN_CONNECTOR_KAFKA_TLS_ENABLED="false"

# SASL Authentication
NFTBAN_CONNECTOR_KAFKA_SASL_ENABLED="false"
NFTBAN_CONNECTOR_KAFKA_SASL_MECHANISM="PLAIN"  # PLAIN, SCRAM-SHA-256, SCRAM-SHA-512
NFTBAN_CONNECTOR_KAFKA_SASL_USERNAME=""
NFTBAN_CONNECTOR_KAFKA_SASL_PASSWORD=""

# Producer settings
NFTBAN_CONNECTOR_KAFKA_BATCH_SIZE="16384"
NFTBAN_CONNECTOR_KAFKA_ACKS="1"  # 0, 1, -1 (all)
```

### Message Format

Messages are JSON-encoded with the following structure:

```json
{
  "timestamp": "2026-01-22T10:30:00Z",
  "host": "server1.example.com",
  "type": "metrics",
  "source": "nftban",
  "version": "1.0",
  "data": {
    "bans_active": 150,
    "bans_total": 12500,
    "events_processed": 98000
  },
  "tags": {
    "environment": "production"
  }
}
```

---

## NDJSON File Connector

Writes metrics to local files in NDJSON (Newline Delimited JSON) format with automatic rotation.

### Configuration

```bash
# Enable file connector
NFTBAN_CONNECTOR_FILE_ENABLED="true"

# Output directory
NFTBAN_CONNECTOR_FILE_DIR="/var/log/nftban/metrics"

# File prefix
NFTBAN_CONNECTOR_FILE_PREFIX="nftban"

# Rotation
NFTBAN_CONNECTOR_FILE_ROTATE_DAILY="true"
NFTBAN_CONNECTOR_FILE_ROTATE_SIZE="104857600"  # 100MB

# Retention
NFTBAN_CONNECTOR_FILE_RETENTION_DAYS="30"

# Compression
NFTBAN_CONNECTOR_FILE_COMPRESS="true"
```

### Output Files

Files are created with the pattern:
```
/var/log/nftban/metrics/nftban-2026-01-22.ndjson.gz
/var/log/nftban/metrics/nftban-2026-01-23.ndjson.gz
```

### Processing Files

```bash
# View compressed files
zcat /var/log/nftban/metrics/nftban-2026-01-22.ndjson.gz | jq .

# Count records
zcat /var/log/nftban/metrics/*.ndjson.gz | wc -l

# Filter by type
zcat /var/log/nftban/metrics/*.ndjson.gz | jq 'select(.type == "event")'
```

---

## CLI Commands

### List Connectors

```bash
# Show all configured connectors
nftban connector list

# Show with status
nftban connector list --status
```

### Connector Status

```bash
# Show status for all connectors
nftban connector status

# Show specific connector
nftban connector status elasticsearch
nftban connector status kafka
nftban connector status file
```

### Test Connectivity

```bash
# Test specific connector
nftban connector test elasticsearch
nftban connector test kafka

# Test all enabled connectors
nftban connector test --all
```

### Manual Push

```bash
# Push current metrics to all connectors
nftban connector push

# Push to specific connector
nftban connector push --connector elasticsearch

# Dry run
nftban connector push --dry-run
```

### Push Event

```bash
# Push a test event
nftban connector event --type test --message "Test event"

# Push ban event
nftban connector event --type ban --ip 192.168.1.100 --reason "Manual test"
```

---

## Record Format

All connectors use a standardized record format:

```json
{
  "timestamp": "2026-01-22T10:30:00Z",
  "host": "server1.example.com",
  "type": "metrics|event|alert|discovery",
  "source": "nftban",
  "version": "1.0",
  "data": {
    // Type-specific data
  },
  "tags": {
    // Optional tags
  },
  "meta": {
    // Optional metadata
  }
}
```

### Record Types

| Type | Description | Data Fields |
|------|-------------|-------------|
| `metrics` | Periodic metrics snapshot | All metric values |
| `event` | Security event (ban, unban) | ip, action, module, reason |
| `alert` | Alert condition triggered | severity, message, threshold |
| `discovery` | LLD discovery data | discovery_type, items |

---

## Advanced Configuration

### Connector Config Files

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
  password: ${NFTBAN_ES_PASSWORD}  # Environment variable
  tls:
    enabled: true
    skip_verify: false
    ca_cert: /etc/nftban/certs/es-ca.crt

index:
  name: nftban-metrics
  pattern: nftban-metrics-%Y.%m.%d
  pipeline: nftban-ingest

bulk:
  size: 1000
  flush_interval: 5s

retry:
  max_attempts: 3
  interval: 1s
```

### Multiple Connectors

You can enable multiple connectors simultaneously:

```bash
# Enable both ES and File
NFTBAN_CONNECTOR_ES_ENABLED="true"
NFTBAN_CONNECTOR_FILE_ENABLED="true"
```

### Filtering

Filter which data types are sent to each connector:

```yaml
# In connector config
filters:
  types:
    - metrics
    - event
  exclude_tags:
    - internal
```

---

## Troubleshooting

### Connection Issues

```bash
# Test Elasticsearch
curl -s http://localhost:9200/_cluster/health | jq .

# Test Kafka
kafkacat -b localhost:9092 -L

# Check connector logs
journalctl -u nftban -f | grep -i connector
```

### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| Connection refused | Service not running | Start ES/Kafka service |
| Authentication failed | Wrong credentials | Verify username/password |
| Index not created | No permissions | Grant index create permission |
| Messages not appearing | Topic doesn't exist | Create topic or enable auto-create |

### Debug Mode

```bash
# Enable debug logging
export NFTBAN_CONNECTOR_DEBUG="true"

# Check what would be sent
nftban connector push --dry-run --verbose
```

---

## See Also

- [Metrics Architecture](Metrics-Architecture#zabbix-integration) - Native Zabbix trapper export
- [Configuration Reference](Configuration-Reference) - Full configuration options
- [CLI Commands Reference](CLI-Commands-Reference) - Complete CLI documentation
