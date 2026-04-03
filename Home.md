# NFTBan Documentation

NFTBan is an open-source Linux Intrusion Prevention System (IPS) and firewall manager built on nftables, designed to integrate cleanly with modern Linux security stacks.

It provides automated threat detection and response with native nftables control, Polkit-based privilege separation, and real-time threat intelligence.

---

## Project Information

| Property | Value |
|----------|-------|
| **Version** | 1.68.1 |
| **License** | MPL-2.0 |
| **Repository** | [github.com/itcmsgr/nftban](https://github.com/itcmsgr/nftban) |
| **Config Path** | `/etc/nftban/` |
| **Library Path** | `/usr/lib/nftban/` |

---

---

## Documentation Index

### Project Overview
- **[Project Statistics](Project-Statistics)** - Codebase stats, language breakdown, CI/CD pipeline, security audit status

### Getting Started
- **[Installation Guide](Installation-Guide)** - Prerequisites, firewall conflicts, install, post-config

### Configuration
- **[Configuration Reference](Configuration-Reference)** - Central config file reference
- **[Registry Architecture](Registry-Architecture)** - Commands, config, reports registries
- **[Queue and Mail Contract](Queue-and-Mail-Contract)** - Task queue and mail delivery interface
- **[FHS Compliance](FHS-Compliance)** - Directory structure and permissions
- **[NFT Schema Validation](NFT-Schema-Validation)** - nftables schema, rule order, CVE detection
- **[GeoIP Database Guide](GeoIP-Database-Guide)** - Geographic blocking, database options, auto-updates

### CLI and Commands
- **[CLI Commands Reference](CLI-Commands-Reference)** - Complete command reference (all subcommands)
- **[Debug and Troubleshooting](CLI-Commands-Reference#-debug--troubleshooting)** - Debug trace and smoke tests
- **[Security Profiles](CLI-Commands-Reference#security-profiles-automated-configuration)** - Automated security configuration

### Monitoring and Export
- **[Metrics Architecture](Metrics-Architecture)** - Metrics pipeline, Prometheus, Zabbix, connectors
- **[Timer Schedule](Timer-Schedule)** - Systemd timer architecture and optimization

### Performance
- **[Performance Benchmarks](Performance-Benchmarks)** - IPC latency, netlink throughput, scalability analysis
- **[Optimization Tools and Tweaks](Optimization-Tools-and-Tweaks)** - CIDR aggregation, feed optimization
- **[Large Set Management](Large-Set-Management)** - Adaptive counting, cache-first architecture, nft operation lock

### Security
- **[Security Architecture](Security-Architecture)** - Access control, Polkit, FHS auto-heal, groups and permissions
- **[Security Operations Guide](Security-Operations-Guide)** - Hardening, portmapper, RBL monitoring, emergency procedures

### Feature Guides
- **[DNS Tunnel Suspicion](DNS-Tunnel-Suspicion)** - Advisory-only DNS tunnel detection (v1.30.0)
- **[Suricata IDS Integration](Suricata-IDS-Integration)** - Deep packet inspection setup and rules
- **[Web Panel Compatibility](Web-Panel-Compatibility)** - cPanel, DirectAdmin, Plesk, CWP integration
- **[Binary Verification (SLSA)](Binary-Verification-SLSA)** - Verify binary provenance

### Platform and CI
- **[Supported Platforms](Supported-Platforms)** - Tier 0/1/2 platform contract, CI failure classification

### Development
- **[Coding Standards](Coding-Standards)** - Bash coding standards and best practices
- **[Project Statistics](Project-Statistics)** - Codebase metrics and project size

### Legal
- **[License and Commercial Use](License-and-Commercial-Use)** - MPL-2.0 explanation, commercial use, fork policy
- **[Trademark and Branding](Trademark-and-Branding)** - Name usage, fork naming, enforcement

---

## Quick Start

```bash
# After install, check system status
nftban status
nftban health summary

# Apply a security profile
nftban profile apply standard

# Enable features as needed
nftban login enable       # Login monitoring
nftban feeds enable       # Threat intelligence feeds
nftban portscan enable    # Port scan detection
nftban ddos enable        # DDoS protection
nftban suricata enable    # Suricata IDS integration
nftban tunnel enable      # DNS tunnel suspicion (advisory-only)
nftban gui enable         # Web dashboard (port 3940)
nftban metrics enable     # Prometheus metrics
```

See the [Installation Guide](Installation-Guide) for full setup instructions.

---

## Key Features

- **Native nftables integration** - Direct kernel-level firewall control with 30 managed sets
- **Dual-set architecture** - Hash sets for interactive bans (O(1)), interval sets for bulk feeds
- **Login monitoring** - Detects brute-force on SSH, Dovecot, Postfix, Exim, FTP, DirectAdmin, cPanel, Plesk (13 services via Go daemon)
- **Threat intelligence feeds** - Automatic blocking of known malicious IPs with CIDR aggregation
- **Geographic blocking (GeoBan)** - Block/allow traffic by country
- **Port scan detection** - Automatic detection and blocking of reconnaissance
- **DDoS protection** - Rate limiting, SYN flood protection, SYNPROXY, connection limits (L1)
- **HTTP Bot Guard** - 3-clock behavioral bot detection with 12 dedicated nft sets (L2)
- **Suricata IDS integration** - Optional deep packet inspection with EVE JSON processing (L3)
- **DNS tunnel suspicion** - Advisory-only DNS tunnel detection with 5 signals and 4 parser support
- **Config Doctor** - Full system integrity audit (config vs kernel vs runtime) with L1-L4 checks
- **Lockout prevention** - 6-phase postinst pipeline with SSH port detection and authority model
- **RBL monitoring** - Real-time blackhole list checking with alerts
- **Metrics collection** - 100+ Prometheus metrics and connector exports (ES, Kafka, syslog)
- **Commit-Confirm safety** - 5-minute grace period with automatic rollback on SSH lockout

---

## Central Configuration

Main config: `/etc/nftban/nftban.conf`

```bash
# Feature toggles
NFTBAN_LOGIN_MONITOR_ENABLED="false"
NFTBAN_FEEDS_ENABLED="false"
NFTBAN_GEOIP_ENABLED="false"
NFTBAN_DDOS_ENABLED="false"
NFTBAN_PORTSCAN_ENABLED="false"

# Paths (DO NOT MODIFY)
NFTBAN_BIN="/usr/bin/nftban"
NFTBAN_LIB_DIR="/usr/lib/nftban"
NFTBAN_CONFIG_DIR="/etc/nftban"
NFTBAN_DATA_DIR="/var/lib/nftban"
NFTBAN_LOG_DIR="/var/log/nftban"
```

See [Configuration Reference](Configuration-Reference) for all options.

---

## Directory Structure (FHS Compliant)

```
/usr/bin/nftban                 # Main CLI entry point
/usr/lib/nftban/                # Libraries and modules
├── bin/                        # Go binaries (nftband, nftban-ui)
├── cli/                        # CLI command handlers
├── core/                       # Core modules
├── helpers/                    # Helper scripts
└── tests/                      # Test suites

/etc/nftban/                    # Configuration (root:nftban 750)
├── nftban.conf                 # Central config
├── conf.d/                     # Module configs
├── whitelist.d/                # Whitelist files
├── blacklist.d/                # Blacklist files
└── distros/                    # Distro-specific configs

/var/lib/nftban/                # Runtime data (nftban:nftban 750)
/var/log/nftban/                # Log files (nftban:nftban 750)
/var/cache/nftban/              # Cache files
/run/nftban/                    # Runtime (PIDs, sockets)
```

See [FHS Compliance](FHS-Compliance) for details.

---

## Need Help?

1. Check [CLI Commands Reference](CLI-Commands-Reference)
2. Run health check: `nftban health summary`
3. Run smoke test: `nftban smoke quick`
4. Check debug trace: `nftban debug trace orphans`
5. View logs: `nftban debug logs main 100`

---

## Documentation Standards

This wiki follows the NFTBan documentation style guide:

- Professional, concise tone
- FHS-compliant paths (e.g., `/etc/nftban/`, not `~/.nftban/`)
- Exact systemd unit names (e.g., `nftban-ui.service`)
- Mermaid diagrams with evidence-based relationships
- Code blocks with appropriate language tags

---

## License

Mozilla Public License 2.0 (MPL-2.0)
Copyright 2024-2026 NFTBAN Project
