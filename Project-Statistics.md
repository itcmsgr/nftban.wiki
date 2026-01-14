# NFTBAN Project Statistics

**Last Updated:** January 15, 2026
**Version:** v1.0.30
**Status:** Production

---

## Project Size Evaluation: **LARGE**

| Size Category | Lines of Code | NFTBan |
|---------------|---------------|--------|
| Small | < 10,000 | |
| Medium | 10,000 - 50,000 | |
| **Large** | 50,000 - 250,000 | **97,015** |
| Very Large | > 250,000 | |

---

## Code Summary

| Category | Lines |
|----------|------:|
| **Pure Code (Go)** | 33,143 |
| **Pure Code (Bash)** | 63,872 |
| **TOTAL PURE CODE** | **97,015** |
| | |
| Comments/Headers (Go) | 8,371 |
| Comments/Headers (Bash) | 18,867 |
| **TOTAL COMMENTS** | **27,238** |
| | |
| Config Files | 8,838 |
| Data (JSON/YAML) | 19,905 |
| Web (HTML/CSS/JS) | 18,159 |
| Systemd Units | 2,633 |
| **GRAND TOTAL** | **173,788** |

---

## File Counts

| Type | Count |
|------|------:|
| Go files | 157 |
| Bash scripts | 190 |
| Config files | 58 |
| JSON/YAML | 38 |
| HTML/CSS/JS | 53 |
| Systemd units | 43 |
| **TOTAL FILES** | **539** |

---

## Language Breakdown (Code Only)

| Language | Files | Lines | Percentage | Avg Lines/File |
|----------|-------|-------|------------|----------------|
| **Bash/Shell** | 190 | 63,872 | 65.8% | 336 lines |
| **Go** | 157 | 33,143 | 34.2% | 211 lines |
| **TOTAL (Code)** | **347** | **97,015** | **100%** | - |

---

## Bash Distribution (63,872 lines)

| Category | Files | Lines | Percentage |
|----------|-------|-------|------------|
| **CLI Commands** (`cli/lib/nftban/cli/`) | 50+ | 28,000+ | 43.8% |
| **Core Modules** (`cli/lib/nftban/core/`) | 45+ | 30,000+ | 47.0% |
| **Libraries** (`cli/lib/nftban/lib/`) | 10 | 4,000+ | 6.3% |
| **Other** (scripts/, install/) | 40+ | 1,872 | 2.9% |

**Key Bash Files:**
- `cli/sbin/nftban` - Main CLI entrypoint
- 50+ command modules in `cli/lib/nftban/cli/`
- 45+ core modules for firewall logic

---

## Go Distribution (33,143 lines)

| Package | Files | Lines | Percentage |
|---------|-------|-------|------------|
| **Commands** (`cmd/`) | 25+ | 10,000+ | 30.2% |
| **Packages** (`pkg/`) | 130+ | 23,000+ | 69.4% |
| **Internal** (`internal/`) | 2 | 143 | 0.4% |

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

---

## Feature Statistics

| Feature | Count |
|---------|-------|
| **CLI Commands** | 52 |
| **Config Keys** | 960 |
| **Report Types** | 14 |
| **Protection Modules** | 7 |
| **Panel Integrations** | 6 |
| **Systemd Services** | 29 |
| **Systemd Timers** | 14 |
| **API Endpoints** | 20+ |

---

## Registry Architecture

| Registry | File | Purpose |
|----------|------|---------|
| **CLI Commands** | `commands.registry.yml` | 52 commands, capabilities, RBAC |
| **Config Files** | `config-registry.json` | 24 config files, mode-aware activation |
| **Config Keys** | `config-schema.json` | 960 keys with types, defaults, validation |
| **Reports** | `reports-registry.json` | 14 report types, delivery, metrics |

---

## Code Quality Indicators

| Metric | Value |
|--------|-------|
| **Documentation Ratio** | 22% (27K comments / 124K total) |
| **Meta Headers** | All files have SPDX + metadata |
| **Registries** | 4 centralized registries |
| **Systemd Units** | 43 service/timer units |
| **Test Coverage** | Smoke tests + validators |

---

## Growth Over Time

| Version | Release Date | Total Lines | Change |
|---------|--------------|-------------|--------|
| v0.7.0 | 2024-Q1 | ~45,000 | - |
| v0.8.0 | 2024-Q2 | ~68,000 | +51% |
| v0.9.0 | 2024-Q3 | ~92,000 | +35% |
| v1.0.0 | 2024-Q4 | ~118,000 | +28% |
| v1.0.21 | 2025-12-31 | ~136,000 | +15% |
| **v1.0.30** | **2026-01-13** | **173,788** | **+28%** |

---

## Architecture Breakdown

### Multi-Language Hybrid Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     NFTBAN v1.0.30                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  BASH LAYER (63,872 lines - 65.8%)                         │
│  ├─ CLI Interface (52 commands)                            │
│  ├─ Core Modules (DDoS, Portscan, Login, Botscan, RBL)    │
│  ├─ Nftables Integration                                   │
│  └─ System Integration                                     │
│                                                             │
│  GO LAYER (33,143 lines - 34.2%)                           │
│  ├─ nftband (Main daemon - IPC, persistence)              │
│  ├─ nftban-core (High-performance operations)              │
│  ├─ nftban-ui (Web dashboard)                              │
│  ├─ Feed Processing (Threat intelligence)                  │
│  ├─ GeoIP & Geoban (DB-IP/MaxMind)                        │
│  └─ Analytics & Reporting                                  │
│                                                             │
│  WEB LAYER (18,159 lines)                                  │
│  ├─ Dashboard UI (HTML/JS/CSS)                             │
│  ├─ REST API (20+ endpoints)                               │
│  └─ Real-time Monitoring                                   │
│                                                             │
│  CONFIGURATION (28,743 lines)                              │
│  ├─ Config Files (58 files)                                │
│  ├─ JSON/YAML Data (38 files)                              │
│  └─ Systemd Units (43 files)                               │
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

---

## Statistics History

| Date | Version | Pure Code | Total Lines | Notes |
|------|---------|-----------|-------------|-------|
| **2026-01-13** | v1.0.30 | 97,015 | 173,788 | Botscan, Scorer, RBL, Registries |
| 2025-12-31 | v1.0.21 | 80,000 | 135,921 | Production release |
| 2024-12-15 | v1.0.0 | 65,000 | 118,000 | Initial production |

---

**See Also:**
- [Home](Home)
- [Registry Architecture](Registry-Architecture)
- [CLI Commands Reference](CLI-Commands-Reference)
- [Configuration Reference](Configuration-Reference)
