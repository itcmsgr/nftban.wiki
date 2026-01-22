# NFTBAN Project Statistics

**Last Updated:** January 22, 2026
**Version:** v1.3.0
**Status:** Production

---

## Project Size Evaluation: **LARGE**

| Size Category | Lines of Code | NFTBan |
|---------------|---------------|--------|
| Small | < 10,000 | |
| Medium | 10,000 - 50,000 | |
| Large | 50,000 - 250,000 | |
| **Very Large** | > 250,000 | **165,336** |

---

## Code Summary

| Category | Lines |
|----------|------:|
| **Pure Code (Go)** | 58,592 |
| **Pure Code (Bash)** | 106,744 |
| **TOTAL PURE CODE** | **165,336** |
| | |
| Config Files | 10,324 |
| Data (JSON/YAML) | 22,985 |
| Web (HTML/CSS/JS) | 19,156 |
| Systemd Units | 2,984 |
| **GRAND TOTAL** | **220,785** |

---

## File Counts

| Type | Count |
|------|------:|
| Go files | 179 |
| Bash scripts | 201 |
| Config files | 69 |
| JSON/YAML | 41 |
| HTML/CSS/JS | 55 |
| Systemd units | 47 |
| **TOTAL FILES** | **592** |

---

## Language Breakdown (Code Only)

| Language | Files | Lines | Percentage | Avg Lines/File |
|----------|-------|-------|------------|----------------|
| **Bash/Shell** | 201 | 106,744 | 64.6% | 531 lines |
| **Go** | 179 | 58,592 | 35.4% | 327 lines |
| **TOTAL (Code)** | **380** | **165,336** | **100%** | - |

---

## Bash Distribution (106,744 lines)

| Category | Files | Lines | Percentage |
|----------|-------|-------|------------|
| **CLI Commands** (`cli/lib/nftban/cli/`) | 55+ | 35,000+ | 32.8% |
| **Core Modules** (`cli/lib/nftban/core/`) | 50+ | 45,000+ | 42.2% |
| **Exporters** (`cli/lib/nftban/exporters/`) | 5+ | 3,000+ | 2.8% |
| **Libraries** (`cli/lib/nftban/lib/`) | 15 | 8,000+ | 7.5% |
| **Other** (scripts/, install/) | 50+ | 15,744 | 14.7% |

**Key Bash Files:**
- `cli/sbin/nftban` - Main CLI entrypoint
- 55+ command modules in `cli/lib/nftban/cli/`
- 50+ core modules for firewall logic
- Unified exporter for Prometheus/Zabbix/Connectors

---

## Go Distribution (58,592 lines)

| Package | Files | Lines | Percentage |
|---------|-------|-------|------------|
| **Commands** (`cmd/`) | 30+ | 15,000+ | 25.6% |
| **Packages** (`pkg/`) | 145+ | 43,000+ | 73.4% |
| **Internal** (`internal/`) | 4 | 592 | 1.0% |

**Go Binaries:**
- `nftban-core` - Feed processing, GeoIP lookups, ban operations, analytics
- `nftband` - Main daemon (IPC, persistence, stats)
- `nftban-ui` - Web dashboard server (port 3940)
- `nftban-ui-auth` - PAM authentication daemon

**Major Packages:**
- `pkg/feeds` - Threat feed integration
- `pkg/geoip` - DB-IP/MaxMind GeoIP2 integration
- `pkg/geoban` - Geographic IP blocking
- `pkg/firewall` - Nftables rule management
- `pkg/auth` - Authentication & authorization
- `pkg/api` - REST API handlers
- `pkg/analytics` - Statistics and reporting
- `pkg/sync` - Nftables synchronization
- `pkg/exporters/zabbix` - Native Zabbix integration (v1.3.0)
- `pkg/exporters/connectors` - ES, Kafka, NDJSON connectors (v1.3.0)

---

## Feature Statistics

| Feature | Count |
|---------|-------|
| **CLI Commands** | 60 |
| **Config Keys** | 1,000+ |
| **Report Types** | 14 |
| **Protection Modules** | 7 |
| **Panel Integrations** | 6 |
| **Systemd Services** | 29 |
| **Systemd Timers** | 18 |
| **API Endpoints** | 25+ |
| **Zabbix Metrics** | 85+ |
| **Connector Types** | 5 |

---

## Registry Architecture

| Registry | File | Purpose |
|----------|------|---------|
| **CLI Commands** | `commands.registry.yml` | 60 commands, capabilities, RBAC |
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
| **Systemd Units** | 47 service/timer units |
| **Test Coverage** | Smoke tests + validators |
| **Config Pattern** | Standard .conf/.conf.local |

---

## v1.3.0 New Features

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
| **v1.3.0** | **2026-01-22** | **220,785** | **+27%** |

---

## Architecture Breakdown

### Multi-Language Hybrid Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     NFTBAN v1.3.0                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  BASH LAYER (106,744 lines - 64.6%)                        │
│  ├─ CLI Interface (60 commands)                            │
│  ├─ Core Modules (DDoS, Portscan, Login, Botscan, RBL)    │
│  ├─ Unified Exporter (Prometheus, Zabbix, Connectors)     │
│  ├─ Nftables Integration                                   │
│  └─ System Integration                                     │
│                                                             │
│  GO LAYER (58,592 lines - 35.4%)                           │
│  ├─ nftband (Main daemon - IPC, persistence)              │
│  ├─ nftban-core (High-performance operations)              │
│  ├─ nftban-ui (Web dashboard)                              │
│  ├─ Feed Processing (Threat intelligence)                  │
│  ├─ GeoIP & Geoban (DB-IP/MaxMind)                        │
│  ├─ Zabbix Exporter (Native trapper protocol)             │
│  ├─ Connectors (ES, Kafka, NDJSON)                        │
│  └─ Analytics & Reporting                                  │
│                                                             │
│  WEB LAYER (19,156 lines)                                  │
│  ├─ Dashboard UI (HTML/JS/CSS)                             │
│  ├─ REST API (25+ endpoints)                               │
│  └─ Real-time Monitoring                                   │
│                                                             │
│  CONFIGURATION (36,293 lines)                              │
│  ├─ Config Files (69 files)                                │
│  ├─ JSON/YAML Data (41 files)                              │
│  └─ Systemd Units (47 files)                               │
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
- **Bash 5.1+** - System scripting, CLI, firewall integration
- **Go 1.22+** - High-performance backend, web server
- **HTML5/CSS3/ES6** - Modern web dashboard
- **JavaScript** - Frontend interactivity

### Key Dependencies:
- **nftables 1.0+** - Linux kernel firewall
- **systemd** - Service management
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
| **2026-01-22** | **v1.3.0** | **165,336** | **220,785** | Zabbix, Connectors, Unified Exporter |
| 2026-01-13 | v1.0.30 | 97,015 | 173,788 | Botscan, Scorer, RBL, Registries |
| 2025-12-31 | v1.0.21 | 80,000 | 135,921 | Production release |
| 2024-12-15 | v1.0.0 | 65,000 | 118,000 | Initial production |

---

**See Also:**
- [Home](Home)
- [Registry Architecture](Registry-Architecture)
- [CLI Commands Reference](CLI-Commands-Reference)
- [Configuration Reference](Configuration-Reference)
- [Zabbix Integration](Zabbix-Integration)
- [Connectors Guide](Connectors-Guide)
