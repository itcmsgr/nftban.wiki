# Project Statistics

Codebase metrics and project size evaluation.

---

## Project Size Evaluation: **LARGE**

| Size Category | Lines of Code | NFTBan |
|---------------|---------------|--------|
| Small | < 10,000 | |
| Medium | 10,000 - 50,000 | |
| **Large** | 50,000 - 250,000 | **~269,000** |
| Very Large | > 250,000 | |

---

## Code Summary

| Category | Lines |
|----------|------:|
| **Pure Code (Bash)** | ~153,000 |
| **Pure Code (Go)** | ~115,000 |
| **Pure Code (YAML)** | ~6,500 |
| **TOTAL PURE CODE** | **~269,000** |
| | |
| Config Files | 9,800 |
| Data (JSON/YAML) | 19,800 |
| Web (HTML/CSS/JS) | 3,900 |
| Systemd Units | 2,600 |
| Documentation (MD) | 29,700 |
| **GRAND TOTAL** | **~330,000** |

---

## File Counts

| Type | Count |
|------|------:|
| Bash scripts | 261 |
| Go files | 311 |
| Config files | 81 |
| JSON/YAML | 42 |
| HTML/CSS/JS | 16 |
| Systemd units | 41 |
| CI/CD workflows | 19 |
| Test files | 29 |
| Distro configs | 17 |
| **TOTAL FILES** | **796** |

---

## Language Breakdown (Code Only)

| Language | Files | Lines | Percentage | Avg Lines/File |
|----------|-------|-------|------------|----------------|
| **Bash/Shell** | 261 | ~153,000 | 57% | 586 lines |
| **Go** | 311 | ~115,000 | 43% | 370 lines |
| **YAML** | 17 | ~6,500 | 3.0% | 383 lines |
| **Config** | 81 | ~9,800 | 4.5% | 121 lines |
| **Systemd** | 41 | ~2,600 | 1.2% | 63 lines |
| **Web** | 16 | ~3,900 | 1.8% | 244 lines |
| **TOTAL (Code)** | **637** | **~269,000** | **100%** | - |

---

## Bash Distribution (~153,000 lines)

| Category | Files | Lines | Percentage |
|----------|-------|-------|------------|
| **CLI Commands** (`cli/lib/nftban/cli/`) | 76 | 40,000+ | 34.1% |
| **Core Modules** (`cli/lib/nftban/core/`) | 48 | 50,000+ | 42.6% |
| **Exporters** (`cli/lib/nftban/exporters/`) | 8 | 4,500+ | 3.8% |
| **Libraries** (`cli/lib/nftban/lib/`) | 15 | 8,500+ | 7.2% |
| **Other** (scripts/, install/) | 74 | 15,000 | 12.3% |

**Key Bash Files:**
- `cli/sbin/nftban` - Main CLI entrypoint
- 76 command modules in `cli/lib/nftban/cli/`
- 48 core modules for firewall logic
- 8 exporters for Prometheus/Zabbix/Connectors
- 2,563 shell function definitions

---

## Go Distribution (~115,000 lines)

| Package | Files | Lines | Percentage |
|---------|-------|-------|------------|
| **Commands** (`cmd/`) | 45+ | 20,000+ | 17.4% |
| **Internal** (`internal/`) | 220+ | 90,000+ | 78.3% |
| **Public** (`pkg/`) | 10+ | 5,000+ | 4.3% |

**Go Binaries (5):**
- `nftband` - Main daemon (netlink backend, IPC, modules, stats)
- `nftban-core` - CLI operations (ban, unban, check, sync, feeds, analytics)
- `nftban-loginmon` - High-performance login monitor daemon
- `nftban-ui` - Web dashboard server (port 3940)
- `nftban-ui-auth` - PAM authentication daemon

**Major Packages (71 total: 52 internal + 2 public):**
- `internal/nftbackend` - Netlink nftables backend - single point of truth
- `internal/setsync` - NFTManager with google/nftables netlink
- `internal/feeds` - Threat feed integration (14 sources)
- `internal/geoip` - DB-IP/MaxMind GeoIP2 integration
- `internal/geoban` - Geographic IP blocking (RIR data)
- `internal/loginmon` - High-performance login detection
- `internal/portscan` - Port scan detection module
- `internal/ddos` - DDoS protection module
- `internal/botguard` - HTTP Bot Guard (kernel-native suspect marking)
- `internal/suricata` - Suricata IDS integration
- `internal/metrics` - Prometheus metrics (66 promauto + 16 sampler gauges)
- `internal/analytics` - Statistics and reporting
- `internal/eventbus` - Internal event publishing (18 event types)
- `internal/whitelist` - Whitelist management with CIDR validation
- `internal/opqueue` - Async operation queue with netlink batching
- `pkg/ipc` - Unix socket JSON-RPC client/server (public API)
- `pkg/version` - Version information (public API)

---

## Feature Statistics

| Feature | Count |
|---------|-------|
| **CLI Commands** | 76 |
| **Go Packages** | 71 |
| **Config Keys** | 1,000+ |
| **Report Types** | 14 |
| **Protection Modules** | 8 |
| **Panel Integrations** | 6 |
| **Systemd Services** | 26 |
| **Systemd Timers** | 10 |
| **Systemd Sockets** | 2 |
| **Health Checks** | 32 |
| **Supported Distros** | 17 |
| **RBL Providers** | 23 |
| **API Endpoints** | 25+ |
| **Prometheus Metrics** | 100+ |
| **Zabbix Metrics** | 85+ |
| **Connector Types** | 5 |
| **Threat Feed Sources** | 14 |
| **Git Commits** | 2,577 |
| **CI Security Tools** | 13 |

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
| **Systemd Units** | 41 service/timer/socket units |
| **Test Coverage** | Smoke tests + validators |
| **Config Pattern** | Standard .conf/.conf.local |
| **OpenSSF Scorecard** | **7+ (enterprise-grade)** |

### OpenSSF Scorecard Achievement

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

## CI/CD Security Pipeline (13 Tools)

| Tool | Purpose | Workflow |
|------|---------|----------|
| govulncheck | Go vulnerability scanning | secure-go.yml |
| gosec + SARIF | Static security analysis | secure-go.yml |
| Trivy | CVE scanning | secure-go.yml |
| CodeQL | Semantic code analysis | codeql.yml |
| gitleaks | Secret detection | gitleaks.yml |
| actionlint | GitHub Actions linting | health.yml |
| OpenSSF Scorecard | Supply chain scoring | scorecard.yml |
| SLSA Level 3 | Build provenance | slsa-go-releaser.yml |
| SBOM (Syft) | Software bill of materials | release.yml |
| ShellCheck | Shell script linting | shellcheck.yml |
| OSV Scanner | Open Source Vulnerability | osv-scanner.yml |
| Semgrep | Pattern-based scanning | semgrep.yml |

---

## Performance Benchmarks

| Operation | Latency |
|-----------|---------|
| Ban (IPv4) | ~50ms |
| Ban (IPv6) | ~55ms |
| Unban | ~60ms |
| Search | ~150ms |
| GeoIP lookup | 4-6 us |
| Daemon memory | 24 MB |

---

## Architecture Breakdown

### Multi-Language Hybrid Architecture

```
+-------------------------------------------------------------+
|                     NFTBAN v1.39.0                           |
+-------------------------------------------------------------+
|                                                             |
|  BASH LAYER (~153,000 lines - 57%)                         |
|  +- CLI Interface (76 commands)                             |
|  +- Core Modules (DDoS, Portscan, Login, Botscan, BotGuard, RBL)|
|  +- Unified Exporter (Prometheus, Zabbix, Connectors)       |
|  +- Health & Auto-Heal (FHS, tmpfiles.d)                    |
|  +- 2,563 shell functions                                   |
|  +- System Integration                                      |
|                                                             |
|  GO LAYER (~115,000 lines - 43%)                            |
|  +- nftband (Main daemon - NETLINK backend, IPC, modules)   |
|  |   +- internal/nftbackend (Single point of truth)         |
|  |   +- internal/setsync/NFTManager (google/nftables)       |
|  +- nftban-core (CLI operations, feeds, analytics)          |
|  +- nftban-loginmon (High-performance login monitor)        |
|  +- nftban-ui (Web dashboard)                               |
|  +- nftban-ui-auth (PAM authentication)                     |
|  +- 71 packages (52 internal + 2 public)                    |
|  +- Analytics, GeoIP, Suricata integration                  |
|                                                             |
|  WEB LAYER (~3,900 lines)                                   |
|  +- Dashboard UI (HTML/JS/CSS)                              |
|  +- REST API (25+ endpoints)                                |
|  +- Real-time Monitoring                                    |
|                                                             |
|  CONFIGURATION (~38,700 lines)                              |
|  +- Config Files (81 files)                                 |
|  +- JSON/YAML Data (42 files)                               |
|  +- Systemd Units (41 files)                                |
|  +- CI/CD Workflows (17 files, 12 security tools)           |
|                                                             |
+-------------------------------------------------------------+
```

---

## Protection Modules

| Module | Status | Detection Method |
|--------|--------|------------------|
| **DDoS** | Active | Classic + Suricata IDS |
| **Portscan** | Active | Classic + Suricata IDS |
| **Login** | Active | Classic + Suricata IDS + Scorer |
| **Botscan** | Active | URL/User-Agent pattern matching |
| **Bot Guard** | Active | Kernel-native HTTP crawler detection |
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
- **Go 1.24+** - High-performance backend, netlink, web server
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

## Supported Distributions (17)

| Family | Distributions |
|--------|--------------|
| Debian | Debian 11, 12, 13 |
| Ubuntu | 22.04, 24.04 |
| RHEL | Rocky 8, 9, 10 |
| CentOS | CentOS 9, 10 |
| AlmaLinux | 9, 10 |
| Fedora | Latest |

---

## Statistics Per Version

| Date | Version | Pure Code | Total Lines | Notes |
|------|---------|-----------|-------------|-------|
| **2026-03-24** | **v1.39.0** | **~269,000** | **~330,000** | **Bug fixes, UX hardening, P3 quick wins, dual-set architecture** |
| 2026-03-23 | v1.38.0 | ~260,000 | ~320,000 | CI hardening, P1/P2 completion, 13 bug fixes, FHS rebuild |
| 2026-03-23 | v1.37.1 | ~258,000 | ~318,000 | Health exit code fix, stats --brief |
| 2026-03-22 | v1.37.0 | ~257,000 | ~317,000 | GOTH GUI catchup |
| 2026-03-22 | v1.36.0 | ~256,000 | ~316,000 | Public boundary hardening (48 pkg/ → internal/) |
| 2026-03-21 | v1.35.0 | ~254,000 | ~314,000 | Hardening, health intelligence, error standardization |
| 2026-03-21 | v1.34.0 | ~250,000 | ~310,000 | Periodic reconciliation, schema validation, SYNPROXY fix |
| 2026-03-21 | v1.33.0 | ~245,000 | ~305,000 | Set separation + P1 security hardening |
| 2026-03-21 | v1.32.0 | ~240,000 | ~300,000 | Cache-first counting, global nft lock |
| 2026-03-14 | v1.20.0 | ~220,000 | ~286,000 | HTTP Bot Guard: kernel-native crawler detection |
| 2026-02-23 | v1.19.0 | ~217,000 | ~282,800 | Security maintenance (12 CI tools) |
| 2026-02-17 | v1.18.0 | ~214,200 | ~254,000 | OpenSSF Scorecard 7+, enterprise security hardening |
| 2026-02-11 | v1.15.0 | ~214,200 | ~254,000 | Suricata optimizations, brand alignment |
| 2026-02-04 | v1.9.3 | ~193,500 | ~249,500 | Quick sync, perf optimizations |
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
