# Project Statistics

Codebase metrics and project size evaluation.

---

## Project Size Evaluation: **LARGE**

| Size Category | Lines of Code | NFTBan |
|---------------|---------------|--------|
| Small | < 10,000 | |
| Medium | 10,000 - 50,000 | |
| Large | 50,000 - 250,000 | |
| **Very Large** | > 250,000 | **~194,000** |

---

## Code Summary

| Category | Lines |
|----------|------:|
| **Pure Code (Go)** | ~81,000 |
| **Pure Code (Bash)** | ~113,000 |
| **TOTAL PURE CODE** | **~194,000** |
| | |
| Config Files | 10,500 |
| Data (JSON/YAML) | 23,200 |
| Web (HTML/CSS/JS) | 19,200 |
| Systemd Units | 3,100 |
| **GRAND TOTAL** | **~249,500** |

---

## File Counts

| Type | Count |
|------|------:|
| Go files | 228 |
| Bash scripts | 204 |
| Config files | 49 |
| JSON/YAML | 42 |
| HTML/CSS/JS | 55 |
| Systemd units | 38 |
| **TOTAL FILES** | **609** |

---

## Language Breakdown (Code Only)

| Language | Files | Lines | Percentage | Avg Lines/File |
|----------|-------|-------|------------|----------------|
| **Bash/Shell** | 204 | ~113,000 | 58.3% | 553 lines |
| **Go** | 228 | ~81,000 | 41.7% | 355 lines |
| **TOTAL (Code)** | **432** | **~194,000** | **100%** | - |

---

## Bash Distribution (~118,000 lines)

| Category | Files | Lines | Percentage |
|----------|-------|-------|------------|
| **CLI Commands** (`cli/lib/nftban/cli/`) | 54 | 40,000+ | 33.9% |
| **Core Modules** (`cli/lib/nftban/core/`) | 48 | 50,000+ | 42.4% |
| **Exporters** (`cli/lib/nftban/exporters/`) | 8 | 4,500+ | 3.8% |
| **Libraries** (`cli/lib/nftban/lib/`) | 15 | 8,500+ | 7.2% |
| **Other** (scripts/, install/) | 74 | 15,000 | 12.7% |

**Key Bash Files:**
- `cli/sbin/nftban` - Main CLI entrypoint
- 54 command modules in `cli/lib/nftban/cli/`
- 48 core modules for firewall logic
- 8 exporters for Prometheus/Zabbix/Connectors

---

## Go Distribution (~75,500 lines)

| Package | Files | Lines | Percentage |
|---------|-------|-------|------------|
| **Commands** (`cmd/`) | 45+ | 20,000+ | 26.5% |
| **Packages** (`pkg/`) | 170+ | 55,000+ | 72.8% |
| **Internal** (`internal/`) | 3 | 500 | 0.7% |

**Go Binaries (5):**
- `nftband` - Main daemon (netlink backend, IPC, modules, stats)
- `nftban-core` - CLI operations (ban, unban, check, sync, feeds, analytics)
- `nftban-loginmon` - High-performance login monitor daemon
- `nftban-ui` - Web dashboard server (port 3940)
- `nftban-ui-auth` - PAM authentication daemon

**Major Packages (41):**
- `pkg/nftbackend` - **Netlink nftables backend (v1.8.0)** - single point of truth
- `pkg/sync` - NFTManager with google/nftables netlink
- `pkg/ipc` - Unix socket JSON-RPC client/server
- `pkg/feeds` - Threat feed integration (14 sources)
- `pkg/geoip` - DB-IP/MaxMind GeoIP2 integration
- `pkg/geoban` - Geographic IP blocking (RIR data)
- `pkg/loginmon` - High-performance login detection
- `pkg/portscan` - Port scan detection module
- `pkg/ddos` - DDoS protection module
- `pkg/suricata` - Suricata IDS integration
- `pkg/metrics` - Prometheus metrics
- `pkg/analytics` - Statistics and reporting
- `pkg/eventbus` - Internal event publishing

---

## Feature Statistics

| Feature | Count |
|---------|-------|
| **CLI Commands** | 54 |
| **Go Packages** | 41 |
| **Config Keys** | 1,000+ |
| **Report Types** | 14 |
| **Protection Modules** | 7 |
| **Panel Integrations** | 6 |
| **Systemd Services** | 26 |
| **Systemd Timers** | 10 |
| **Systemd Sockets** | 2 |
| **Health Checks** | 32 |
| **Supported Distros** | 12 |
| **RBL Providers** | 23 |
| **API Endpoints** | 25+ |
| **Prometheus Metrics** | 100+ |
| **Zabbix Metrics** | 85+ |
| **Connector Types** | 5 |
| **Threat Feed Sources** | 14 |
| **Git Commits** | 2,100+ |

---

## Registry Architecture

| Registry | File | Purpose |
|----------|------|---------|
| **CLI Commands** | `commands.registry.yml` | 54 commands, capabilities, RBAC |
| **Config Files** | `config-registry.json` | 27 config files, mode-aware activation |
| **Config Keys** | `config-schema.json` | 1,000+ keys with types, defaults, validation |
| **Reports** | `reports-registry.json` | 14 report types, delivery, metrics |

---

## Code Quality Indicators

| Metric | Value |
|--------|-------|
| **Documentation Ratio** | 25% (comments / total) |
| **Meta Headers** | All files have SPDX + metadata |
| **Registries** | 4 centralized registries |
| **Systemd Units** | 38 service/timer/socket units |
| **Test Coverage** | Smoke tests + validators |
| **Config Pattern** | Standard .conf/.conf.local |

---

## v1.9.3 New Features

### Enhanced Sync Operations
- **Quick sync mode** with `--quick` flag to skip feeds/geoban during postinst
- **Performance optimizations** with pre-allocated CIDR slices to reduce memory churn
- **Improved update detection** with corrected immutable flag detection in lsattr output
- **Fixed geoban sync** with corrected field names (IPv4 not IPv4CIDRs)

### Previous: Netlink Backend Architecture (v1.8.0)
- **Direct kernel communication** via google/nftables library
- **~50x performance improvement** over CLI fork/exec
- **Single point of truth** - daemon owns all nftables writes
- **Mutex-protected** serialized operations
- **Atomic updates** - no partial rule application

### Performance (Lab Tested)
| Operation | Latency |
|-----------|---------|
| Ban (IPv4) | ~50ms |
| Ban (IPv6) | ~55ms |
| Unban | ~60ms |
| Search | ~150ms |
| GeoIP lookup | 4-6 μs |
| Daemon memory | 24 MB |

### Search Optimization
- Replaced slow bash CIDR scanning with nftban-core
- **200x faster** search operations (39s → 0.2s)
- Uses Go's netip library for efficient IP matching

### Health Auto-Heal
- FHS runtime directory detection
- systemd-tmpfiles as PRIMARY fix method
- Automatic ownership/permission correction

---

## v1.3.0 Features (Previous)

### Zabbix Integration
- Native trapper protocol support
- Multi-target with failover
- TLS/PSK encryption
- Low-Level Discovery (LLD)
- 85+ metrics
- Auto-firewall configuration

### Generic Connectors
- Elasticsearch (bulk API, ILM)
- Kafka (SASL, TLS)
- NDJSON file (rotation, compression)
- Syslog (RFC 5424)
- Webhook (HTTP POST)

### Unified Exporter
- Single metric collection
- 66% less timer overhead
- Consistent timestamps
- Smart scheduling with jitter

---

## Growth Over Time

| Version | Release Date | Total Lines | Change |
|---------|--------------|-------------|--------|
| v0.7.0 | 2024-Q1 | ~45,000 | - |
| v0.8.0 | 2024-Q2 | ~68,000 | +51% |
| v0.9.0 | 2024-Q3 | ~92,000 | +35% |
| v1.0.0 | 2024-Q4 | ~118,000 | +28% |
| v1.0.21 | 2025-12-31 | ~136,000 | +15% |
| v1.0.30 | 2026-01-13 | 173,788 | +28% |
| v1.3.0 | 2026-01-22 | 220,785 | +27% |
| v1.8.0 | 2026-01-28 | 231,318 | +5% |
| v1.9.3 | 2026-02-04 | ~249,500 | +8% |
| **v1.12.6** | **2026-02-08** | **~250,000** | **+0.2%** |

---

## Architecture Breakdown

### Multi-Language Hybrid Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     NFTBAN v1.12.6                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  BASH LAYER (~113,000 lines - 58.3%)                       │
│  ├─ CLI Interface (54 commands)                            │
│  ├─ Core Modules (DDoS, Portscan, Login, Botscan, RBL)    │
│  ├─ Unified Exporter (Prometheus, Zabbix, Connectors)     │
│  ├─ Health & Auto-Heal (FHS, tmpfiles.d)                  │
│  └─ System Integration                                     │
│                                                             │
│  GO LAYER (~81,000 lines - 41.7%)                          │
│  ├─ nftband (Main daemon - NETLINK backend, IPC, modules) │
│  │   └─ pkg/nftbackend (Single point of truth)            │
│  │   └─ pkg/sync/NFTManager (google/nftables netlink)     │
│  ├─ nftban-core (CLI operations, feeds, analytics)        │
│  ├─ nftban-loginmon (High-performance login monitor)      │
│  ├─ nftban-ui (Web dashboard)                              │
│  ├─ nftban-ui-auth (PAM authentication)                   │
│  ├─ 41 packages (protection, networking, observability)   │
│  └─ Analytics, GeoIP, Suricata integration                │
│                                                             │
│  WEB LAYER (19,200 lines)                                  │
│  ├─ Dashboard UI (HTML/JS/CSS)                             │
│  ├─ REST API (25+ endpoints)                               │
│  └─ Real-time Monitoring                                   │
│                                                             │
│  CONFIGURATION (36,800 lines)                              │
│  ├─ Config Files (49 files)                                │
│  ├─ JSON/YAML Data (42 files)                              │
│  └─ Systemd Units (38 files)                               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Protection Modules

| Module | Status | Detection Method |
|--------|--------|------------------|
| **DDoS** | Active | Classic + Suricata IDS |
| **Portscan** | Active | Classic + Suricata IDS |
| **Login** | Active | Classic + Suricata IDS + Scorer |
| **Botscan** | Active | URL/User-Agent pattern matching |
| **Geoban** | Active | Country-level IP blocking |
| **Feeds** | Active | Threat intelligence feeds |
| **RBL** | Active | Real-time blackhole list monitoring |

---

## Metrics & Monitoring (v1.3.0)

| Target | Protocol | Status |
|--------|----------|--------|
| **Prometheus** | Textfile collector | Active |
| **Zabbix** | Trapper (10051/tcp) | Active |
| **Elasticsearch** | Bulk API | Active |
| **Kafka** | Producer | Active |
| **NDJSON File** | Local export | Active |
| **Syslog** | RFC 5424 | Active |
| **Webhook** | HTTP POST | Active |

---

## Technology Stack

### Languages & Frameworks:
- **Bash 4.4+** - System scripting, CLI, firewall integration
- **Go 1.23+** - High-performance backend, netlink, web server
- **HTML5/CSS3/ES6** - Modern web dashboard
- **JavaScript** - Frontend interactivity

### Key Dependencies:
- **nftables 1.0+** - Linux kernel firewall
- **google/nftables** - Go netlink library (v1.8.0)
- **systemd** - Service management (tmpfiles.d, polkit)
- **Polkit** - Privilege separation
- **PAM** - Authentication
- **DB-IP/MaxMind GeoIP2** - IP geolocation
- **jq** - JSON processing
- **Suricata** - IDS integration (optional)
- **zabbix_sender** - Zabbix metrics (optional)

---

## Statistics History

| Date | Version | Pure Code | Total Lines | Notes |
|------|---------|-----------|-------------|-------|
| **2026-02-08** | **v1.12.6** | **~194,000** | **~250,000** | **Code consolidation, security hardening, FHS expansion** |
| 2026-02-04 | v1.9.3 | ~193,500 | ~249,500 | Quick sync, perf optimizations, bugfixes |
| 2026-01-28 | v1.8.0 | 175,318 | 231,318 | Netlink backend, search optimization |
| 2026-01-22 | v1.3.0 | 165,336 | 220,785 | Zabbix, Connectors, Unified Exporter |
| 2026-01-13 | v1.0.30 | 97,015 | 173,788 | Botscan, Scorer, RBL, Registries |
| 2025-12-31 | v1.0.21 | 80,000 | 135,921 | Production release |
| 2024-12-15 | v1.0.0 | 65,000 | 118,000 | Initial production |

---

**See Also:**
- [Home](Home)
- [Registry Architecture](Registry-Architecture)
- [CLI Commands Reference](CLI-Commands-Reference)
- [Configuration Reference](Configuration-Reference)
- [Metrics Architecture](Metrics-Architecture)
- [Metrics Architecture](Metrics-Architecture#connectors)
