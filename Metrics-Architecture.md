# NFTBan Metrics Architecture

**Version:** 1.0.0

---

## Overview

NFTBan provides **optional** metrics collection using a flexible Agent/Storage model. You choose:
1. **Agent** - What collects/scrapes metrics
2. **Storage** - Where metrics are stored

**Important:** NFTBan works perfectly without metrics. Metrics collection is optional.

---

## Agent/Storage Model

### Agents (Scrapers)

| Agent | Description | Best For |
|-------|-------------|----------|
| **prometheus** | CNCF standard, wide ecosystem | Existing Prometheus users |
| **vmagent** | Lightweight drop-in replacement | Lower resource usage |
| **none** | No agent (use external scraper) | Existing monitoring infrastructure |

### Storage Options

| Storage | Description | Best For |
|---------|-------------|----------|
| **prometheus-local** | Prometheus TSDB (local) | Standard setups |
| **vm-local** | VictoriaMetrics (local) | Long retention, compression |
| **remote** | Ship to external backend | Centralized monitoring |

---

## Installation Modes

### Prometheus Setups

#### Mode A: Prometheus All-in-One (Simplest)

```bash
nftban metrics enable
# or explicitly:
nftban metrics enable --agent=prometheus --storage=prometheus-local
```

**Architecture:**
```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  node_exporter  │────▶│   Prometheus    │────▶│  Prometheus     │
│  :9100          │     │   (scraper)     │     │  TSDB (local)   │
├─────────────────┤     │   :9090         │     │                 │
│ nftban-metrics  │────▶│                 │     │                 │
│ exporter        │     └─────────────────┘     └─────────────────┘
└─────────────────┘
```

**Installs:** prometheus, node_exporter
**Best for:** Standard setups, existing Prometheus users

---

#### Mode C1: Prometheus + VictoriaMetrics Storage

```bash
nftban metrics enable --agent=prometheus --storage=vm-local
```

**Architecture:**
```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  node_exporter  │────▶│   Prometheus    │────▶│ VictoriaMetrics │
│  :9100          │     │   (scraper)     │     │   (storage)     │
├─────────────────┤     │   :9090         │     │   :8428         │
│ nftban-metrics  │────▶│                 │     │                 │
│ exporter        │     │   remote_write  │────▶│  10x compress   │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

**Installs:** prometheus, victoriametrics, node_exporter
**Best for:** Long retention, better compression, resource-constrained systems

---

### VictoriaMetrics Setups

#### Mode B: vmagent to Remote Backend

```bash
nftban metrics enable --agent=vmagent --storage=remote \
  --remote-write-url=https://your-backend/api/v1/write \
  --token=/etc/nftban/grafana.token \
  --labels=site=prod,env=production
```

**Architecture:**
```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  node_exporter  │────▶│    vmagent      │────▶│  Remote Backend │
│  :9100          │     │   (scraper)     │     │ (Grafana Cloud, │
├─────────────────┤     │   :8429         │     │  Mimir, etc.)   │
│ nftban-metrics  │────▶│                 │     │                 │
│ exporter        │     │   remote_write  │────▶│                 │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

**Installs:** vmagent, node_exporter
**Best for:** Centralized monitoring, cloud dashboards

**Supported Remote Backends:**
- Grafana Cloud: `https://<stack>.grafana.net/api/prom/push`
- VictoriaMetrics: `https://your-vm/api/v1/write`
- Mimir/Cortex: `https://your-mimir/api/v1/push`
- Thanos Receive: `https://your-thanos/api/v1/receive`

---

#### Mode C2: vmagent + Local VictoriaMetrics (Full VM Stack)

```bash
nftban metrics enable --agent=vmagent --storage=vm-local
```

**Architecture:**
```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  node_exporter  │────▶│    vmagent      │────▶│ VictoriaMetrics │
│  :9100          │     │   (scraper)     │     │   (storage)     │
├─────────────────┤     │   :8429         │     │   :8428         │
│ nftban-metrics  │────▶│                 │     │                 │
│ exporter        │     │   remote_write  │────▶│  10x compress   │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

**Installs:** vmagent, victoriametrics, node_exporter
**Best for:** Maximum efficiency, lowest resource usage

---

### Special Modes

#### NFTBan Pro (Managed Metrics)

```bash
nftban metrics enable --pro
```

**Features:**
- Central dashboard at pro.nftban.com
- Server inventory and benchmarking
- AI-powered recommendations
- Automatic license validation

**Requires:** Subscription token at `/etc/nftban/pro.token`

---

#### External Agent (BYO Scraper)

```bash
nftban metrics enable --agent=none --storage=remote
```

Only exposes exporters (node_exporter, nftban-metrics-exporter).
You provide your own scraper (Datadog, Telegraf, etc.).

---

## CLI Reference

### Enable Metrics

```bash
# Show all options
nftban metrics help

# Mode A - Prometheus all-in-one
nftban metrics enable

# Mode B - vmagent to remote
nftban metrics enable --agent=vmagent --storage=remote \
  --remote-write-url=https://vm.example.com/api/v1/write

# Mode C1 - Prometheus + VictoriaMetrics
nftban metrics enable --agent=prometheus --storage=vm-local

# Mode C2 - Full VM stack
nftban metrics enable --agent=vmagent --storage=vm-local

# NFTBan Pro
nftban metrics enable --pro
```

### Options

| Option | Description |
|--------|-------------|
| `--agent=<agent>` | prometheus, vmagent, none |
| `--storage=<storage>` | prometheus-local, vm-local, remote |
| `--remote-write-url=<URL>` | Remote write endpoint (required for remote) |
| `--token=<FILE>` | Bearer token file for authentication |
| `--labels=<KEY=VAL,...>` | External labels |
| `--retention=<period>` | Data retention (default: 90d) |
| `--vm-version=<ver>` | VictoriaMetrics version (default: v1.99.0) |

### Status & Validation

```bash
# Check metrics status
nftban metrics status

# Validate pipeline health
nftban metrics pipeline
nftban metrics pipeline --json
```

### Disable Metrics

```bash
nftban metrics disable
```

---

## VictoriaMetrics Enterprise

For enterprise features (clustering, downsampling, anomaly detection), contact VictoriaMetrics directly.

```bash
# Set enterprise trial key
nftban metrics enterprise-key set

# Check status
nftban metrics enterprise-key status

# Remove key
nftban metrics enterprise-key remove
```

**Important:**
- NFTBan does NOT ship Enterprise binaries
- NFTBan does NOT intermediate licensing
- Get trial keys directly from: https://victoriametrics.com/products/enterprise/

---

## Configuration

All metrics settings are in `/etc/nftban/nftban.conf`:

```bash
# Agent/Storage Model
NFTBAN_METRICS_AGENT="prometheus"
NFTBAN_METRICS_STORAGE="prometheus-local"
NFTBAN_METRICS_ENABLED="false"
NFTBAN_METRICS_RETENTION="90d"

# Endpoint addresses
NFTBAN_METRICS_PROMETHEUS_ADDR="localhost:9090"
NFTBAN_METRICS_NODE_EXPORTER_ADDR="localhost:9100"
NFTBAN_METRICS_VICTORIA_ADDR="localhost:8428"
NFTBAN_METRICS_VMAGENT_ADDR="localhost:8429"

# VictoriaMetrics version
NFTBAN_VM_VERSION="v1.99.0"

# Remote submission (when storage=remote)
NFTBAN_METRICS_REMOTE_WRITE_URL=""
NFTBAN_METRICS_REMOTE_WRITE_TOKEN_FILE=""
NFTBAN_METRICS_EXTERNAL_LABELS=""

# Enterprise key (optional)
NFTBAN_VM_ENTERPRISE_KEY_FILE="/etc/nftban/metrics/enterprise.key"
```

---

## VictoriaMetrics Benefits

Why consider VictoriaMetrics over Prometheus?

| Feature | Prometheus | VictoriaMetrics |
|---------|------------|-----------------|
| Compression | ~1.5 bytes/sample | ~0.4 bytes/sample (10x better) |
| Query Speed | Baseline | 20x faster |
| Memory Usage | Higher | Lower |
| Long-term Storage | Limited | Optimized |
| API Compatibility | Native | 100% Prometheus-compatible |

**When to use VictoriaMetrics:**
- Long retention periods (months/years)
- Resource-constrained systems
- Large cardinality metrics
- Faster query response times

---

## Licensing & Attribution

VictoriaMetrics is licensed under Apache 2.0.

NFTBan:
- Does NOT rebrand VictoriaMetrics tools
- Uses upstream service names (`vmagent.service`, `victoriametrics.service`)
- Downloads binaries from official GitHub releases at install time
- Does NOT ship VictoriaMetrics binaries

---

## See Also

- **[Configuration Reference](Configuration-Reference#metrics-configuration)** - Full config options
- **[CLI Commands Reference](CLI-Commands-Reference)** - All metrics commands
- **[Installation Guide](Installation-Guide)** - Setup instructions
