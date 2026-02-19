# Project Statistics

Codebase metrics and project size evaluation.

---

## Project Size Evaluation: **LARGE**

| Size Category | Lines of Code | NFTBan |
|---------------|---------------|--------|
| Small | < 10,000 | |
| Medium | 10,000 - 50,000 | |
| **Large** | 50,000 - 250,000 | **~214,200** |
| Very Large | > 250,000 | |

---

## Code Summary

| Category | Lines |
|----------|------:|
| **Pure Code (Bash)** | ~132,200 |
| **Pure Code (Go)** | ~82,000 |
| **TOTAL PURE CODE** | **~214,200** |
| | |
| Config Files | 10,500 |
| Data (JSON/YAML) | 23,200 |
| Web (HTML/CSS/JS) | 4,000 |
| Systemd Units | 3,100 |
| **GRAND TOTAL** | **~254,000** |

---

## File Counts

| Type | Count |
|------|------:|
| Bash scripts | 242 |
| Go files | 229 |
| Config files | 49 |
| JSON/YAML | 42 |
| HTML/CSS/JS | 16 |
| Systemd units | 41 |
| **TOTAL FILES** | **619** |

---

## Language Breakdown (Code Only)

| Language | Files | Lines | Percentage | Avg Lines/File |
|----------|-------|-------|------------|----------------|
| **Bash/Shell** | 242 | ~132,200 | 61.7% | 546 lines |
| **Go** | 229 | ~82,000 | 38.3% | 358 lines |
| **TOTAL (Code)** | **471** | **~214,200** | **100%** | - |

---

## Bash Distribution (~132,200 lines)

| Category | Files | Lines | Percentage |
|----------|-------|-------|------------|
| **CLI Commands** (`cli/lib/nftban/cli/`) | 76 | 40,000+ | 33.9% |
| **Core Modules** (`cli/lib/nftban/core/`) | 48 | 50,000+ | 42.4% |
| **Exporters** (`cli/lib/nftban/exporters/`) | 8 | 4,500+ | 3.8% |
| **Libraries** (`cli/lib/nftban/lib/`) | 15 | 8,500+ | 7.2% |
| **Other** (scripts/, install/) | 74 | 15,000 | 12.7% |

**Key Bash Files:**
- `cli/sbin/nftban` - Main CLI entrypoint
- 76 command modules in `cli/lib/nftban/cli/`
- 48 core modules for firewall logic
- 8 exporters for Prometheus/Zabbix/Connectors

---

## Go Distribution (~82,000 lines)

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
| **CLI Commands** | 76 |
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
| **Git Commits** | 2,380+ |

---

## Registry Architecture

| Registry | File | Purpose |
|----------|------|---------|
| **CLI Commands** | `commands.registry.yml` | 76 commands, capabilities, RBAC |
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
| **OpenSSF Scorecard** | **7+ (enterprise-grade)** |

### OpenSSF Scorecard Achievement (v1.18.0)

NFTBan has achieved an **OpenSSF Scorecard score of 7+**, demonstrating enterprise-grade security practices:

| Check | Status |
|-------|--------|
| **Code-Review** | Enforced via branch protection |
| **Branch-Protection** | Required reviews + signed commits |
| **Signed-Releases** | SLSA Level 3 provenance |
| **Vulnerabilities** | govulncheck + Trivy CVE scanning |
| **SAST** | gosec + CodeQL analysis |
| **Secret Scanning** | gitleaks in CI pipeline |
| **Dependency Updates** | Dependabot enabled |
| **SBOM** | Syft-generated SPDX artifacts |

---

## Performance Benchmarks

| Operation | Latency |
|-----------|---------|
| Ban (IPv4) | ~50ms |
| Ban (IPv6) | ~55ms |
| Unban | ~60ms |
| Search | ~150ms |
| GeoIP lookup | 4-6 μs |
| Daemon memory | 24 MB |

---

## Architecture Breakdown

### Multi-Language Hybrid Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     NFTBAN v1.18.0                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  BASH LAYER (~132,200 lines - 61.7%)                      │
│  ├─ CLI Interface (76 commands)                            │
│  ├─ Core Modules (DDoS, Portscan, Login, Botscan, RBL)    │
│  ├─ Unified Exporter (Prometheus, Zabbix, Connectors)     │
│  ├─ Health & Auto-Heal (FHS, tmpfiles.d)                  │
│  └─ System Integration                                     │
│                                                             │
│  GO LAYER (~82,000 lines - 38.3%)                          │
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
│  WEB LAYER (~4,000 lines)                                  │
│  ├─ Dashboard UI (HTML/JS/CSS)                             │
│  ├─ REST API (25+ endpoints)                               │
│  └─ Real-time Monitoring                                   │
│                                                             │
│  CONFIGURATION (~36,800 lines)                             │
│  ├─ Config Files (49 files)                                │
│  ├─ JSON/YAML Data (42 files)                              │
│  └─ Systemd Units (41 files)                               │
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

## Metrics & Monitoring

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
| **2026-02-17** | **v1.18.0** | **~214,200** | **~254,000** | **OpenSSF Scorecard 7+, enterprise security hardening** |
| 2026-02-11 | v1.15.0 | ~214,200 | ~254,000 | Suricata optimizations, brand alignment, documentation |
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
