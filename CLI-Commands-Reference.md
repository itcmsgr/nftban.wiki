# NFTBan CLI Commands Reference

**Complete command reference for NFTBAN v1.9.3**

> **NFTBAN** is an enterprise-grade firewall management engine built on Linux nftables. This reference covers all CLI commands for managing your nftables-based firewall.

---

## Command Overview

```
USAGE:
  nftban <command> [subcommand] [options]

CORE:
  status           Show global system status (quick overview)
  health           System diagnostics (binaries, services, permissions)
  validate         Firewall validation (tables, sets, chain policies)
  config           Manage configuration settings
  sync             Atomic reload of nftables rules
  version          Show version and component info
  help             Show this help

FIREWALL & SECURITY:
  firewall         Manage nftables (init, reload, status, reset)
  nftables         Direct nftables control (start, stop, reload)
  ban              Ban IP address (--timeout 1h for temporary)
  unban            Unban IP address
  list             List banned/whitelisted IPs
  check            Check if IP/port is allowed or blocked
  search           Search IP across sets, feeds, geoban
  whitelist        Manage whitelists (add, remove, list)
  whitelist-system Auto-whitelist essential IPs (gateway, DNS)
  profile          Apply security profile (basic, standard, advanced)
  panel            Web hosting panel integration (DirectAdmin, cPanel, Plesk)
  permissions      Audit & enforce file permissions
  port             Port management (add, remove, block, unblock)
  cloudflare       Cloudflare integration (alias for: trust CLOUDFLARE)

PROTECTION MODULES:
  ddos             DDoS protection (SYN flood, rate limiting)
  portscan         Port-scan detection (Suricata or kernel logs)
  login            SSH login monitor (alerts, auto-ban)
  botscan          Bot/crawler detection (User-Agent patterns)
  feeds            Threat feeds (list, enable, disable, update)
  rbl              RBL monitoring (check, watchlist, critical IPs)
  suricata         Suricata IDS management (install, rules, profiles)
  modes            Detection modes overview (auto/classic/suricata/hybrid)
  trust            Trusted providers (Cloudflare, AWS, Google, Azure, etc.)
  country          Country blocking (enable/disable by ISO code)
  geoip            IP geolocation lookup (DB-IP or MaxMind)
  geoban           Geographic IP blocking (ban/unban by country)

MONITORING & REPORTING:
  gui              Web GUI (nftban-ui on port 8443)
  metrics          Metrics status and export
  zabbix           Zabbix trapper export
  connector        Generic connectors (ES, Kafka, syslog, webhook)
  stats            Statistics (top IPs, recent bans, trends)
  watchdog         System resource monitoring (load, memory, I/O)
  report           Security reports (HTML, email)
  services         System services status
  timers           Systemd timer management
  mail             Email notifications

DEBUG & TESTING:
  debug            Debug mode (verbose logging)
  smoke            Run smoke tests (quick validation)
  test             Run test suite (validation tests)
  emulate          Simulate packet decision (test rules)
  setup            Initial system setup
  wizard           Interactive setup wizard
  menu             Interactive TUI menu

UTILITY:
  module           Module inventory and validation
  fhs              FHS compliance reporting
```

---

## Quick Navigation

- [Installation & Setup](#installation--setup)
- [Metrics & Monitoring](#metrics--monitoring)
- [GUI Mode](#gui-mode)
- [Health & Diagnostics](#health--diagnostics)
- [Firewall Management](#firewall-management)
- [Protection Modules](#protection-modules)
- [RBL Monitoring](#rbl-monitoring)
- [Suricata IDS](#suricata-ids)
- [Detection Modes](#detection-modes)
- [Reporting](#reporting--monitoring)
- [Debug & Troubleshooting](#debug--troubleshooting)

---

## Installation & Setup

### Quick Install (Package)

```bash
# Rocky / AlmaLinux / RHEL / CentOS Stream 9
sudo dnf install -y epel-release && sudo dnf config-manager --set-enabled crb
wget https://github.com/itcmsgr/nftban/releases/latest/download/nftban-el9-x86_64.rpm
sudo dnf install -y nftban-el9-x86_64.rpm && sudo nftban enable

# Rocky / AlmaLinux / RHEL / CentOS Stream 10
sudo dnf install -y epel-release && sudo dnf config-manager --set-enabled crb
wget https://github.com/itcmsgr/nftban/releases/latest/download/nftban-el10-x86_64.rpm
sudo dnf install -y nftban-el10-x86_64.rpm && sudo nftban enable

# Fedora 42
wget https://github.com/itcmsgr/nftban/releases/latest/download/nftban-fc42-x86_64.rpm
sudo dnf install -y nftban-fc42-x86_64.rpm && sudo nftban enable

# Fedora 43
wget https://github.com/itcmsgr/nftban/releases/latest/download/nftban-fc43-x86_64.rpm
sudo dnf install -y nftban-fc43-x86_64.rpm && sudo nftban enable

# Ubuntu 22.04
wget https://github.com/itcmsgr/nftban/releases/latest/download/nftban-ubuntu22.04-amd64.deb
sudo apt update && sudo apt install -y ./nftban-ubuntu22.04-amd64.deb && sudo nftban enable

# Ubuntu 24.04
wget https://github.com/itcmsgr/nftban/releases/latest/download/nftban-ubuntu24.04-amd64.deb
sudo apt update && sudo apt install -y ./nftban-ubuntu24.04-amd64.deb && sudo nftban enable

# Debian 12
wget https://github.com/itcmsgr/nftban/releases/latest/download/nftban-debian12-amd64.deb
sudo apt update && sudo apt install -y ./nftban-debian12-amd64.deb && sudo nftban enable

# Debian 13
wget https://github.com/itcmsgr/nftban/releases/latest/download/nftban-debian13-amd64.deb
sudo apt update && sudo apt install -y ./nftban-debian13-amd64.deb && sudo nftban enable
```

### Enable/Disable NFTBan

```bash
# Enable all services
sudo nftban enable

# Disable all services
sudo nftban disable

# Check status
nftban status
```

### Security Profiles

```bash
# List available profiles
nftban profile list
# Profiles: basic, standard, advanced, enterprise

# Apply profile
nftban profile apply basic
nftban profile apply advanced

# Show current profile
nftban profile show
```

---

## Metrics & Monitoring

### Metrics Architecture

NFTBan uses a **file-based metrics backend** with optional export adapters:

- **Backend**: `stats.json` + `bans.log` (native storage)
- **Collection**: Unified exporter with collection groups
- **Export**: Optional adapters (Prometheus, Zabbix, connectors)

**Important:** Prometheus export is **OFF by default**. NFTBan works without external metrics systems.

### Metrics Commands

```bash
# Show metrics status
nftban metrics status

# Show export pipeline status
nftban metrics pipeline

# Export metrics (dry run)
nftban metrics export --dry-run

# Show metrics configuration
nftban metrics config

# Show help
nftban metrics help
```

### Enable Prometheus Export

```bash
# Prometheus export is OFF by default
# To enable textfile export for node_exporter:
nftban config set NFTBAN_EXPORT_PROMETHEUS=true

# Check status
nftban metrics status
```

### Metrics Locations

| Data | Location |
|------|----------|
| Live statistics | `/var/lib/nftban/stats.json` |
| Ban history | `/var/log/nftban/bans.log` |
| Prometheus textfile | `/var/lib/node_exporter/textfile_collector/nftban.prom` |

### Collection Groups

The unified exporter collects metrics at different intervals:

| Group | Interval | Metrics |
|-------|----------|---------|
| **live** | 60s | Active bans, event rate, daemon status |
| **extended** | 5min | Feed stats, module health |
| **inventory** | 1hr | Server info, configuration state |

### Zabbix Integration

Export metrics to Zabbix monitoring using native trapper protocol.

```bash
# Interactive setup wizard
nftban zabbix setup

# Check Zabbix configuration
nftban zabbix status

# Test connectivity
nftban zabbix test

# Force metrics push
nftban zabbix push

# Send LLD discovery data
nftban zabbix discovery

# Show current config
nftban zabbix config
```

| Option | Description |
|--------|-------------|
| `--server=<host>` | Zabbix server address |
| `--port=<port>` | Zabbix trapper port (default: 10051) |
| `--host=<name>` | Hostname in Zabbix |
| `--tls` | Enable TLS encryption |
| `--psk` | Use PSK authentication |

**[Full Zabbix Integration Guide](Zabbix-Integration)**

### Connector Framework

Export metrics and events to external systems (Elasticsearch, Kafka, syslog, webhook, file).

```bash
# List configured connectors
nftban connector list
nftban connector list --status

# Add a new connector
nftban connector add elasticsearch --url=http://es:9200 --index=nftban

# Test connector
nftban connector test elasticsearch

# Enable/disable connector
nftban connector enable elasticsearch
nftban connector disable elasticsearch

# Force push to all enabled connectors
nftban connector push

# Show connector details
nftban connector show elasticsearch
```

| Connector | Description |
|-----------|-------------|
| `elasticsearch` | Elasticsearch/OpenSearch export |
| `kafka` | Apache Kafka topic export |
| `syslog` | RFC 5424 syslog export |
| `webhook` | HTTP POST to custom endpoint |
| `file` | NDJSON file export |

**[Full Connectors Guide](Connectors-Guide)**

**[Full Metrics Architecture Guide](Metrics-Architecture)**

---

## GUI Mode

### Enable/Disable GUI

```bash
# Enable GUI + Go binaries
sudo nftban gui enable

# Disable GUI mode (keep firewall running)
sudo nftban gui disable

# Check GUI status
nftban gui status
```

### GUI Access

| Component | URL |
|-----------|-----|
| Web GUI | https://your-server:8443 |
| Grafana | http://your-server:3000 |

---

## Health & Diagnostics

### Health Check

```bash
# Comprehensive health check
nftban health check

# Auto-heal mode (fixes issues automatically)
nftban health check --auto-heal

# One-line summary
nftban health summary

# JSON output
nftban health json
```

### Health Subcommands

| Subcommand | Description |
|------------|-------------|
| `check` | Run comprehensive health check (default) |
| `summary` | Show one-line summary |
| `json` | Output JSON format |
| `report [format]` | Generate health report (terminal/html/json) |
| `fix [target]` | Auto-fix issues (permissions/directories/services/all) |
| `services` | Check systemd services status |
| `modules` | Check loaded modules |
| `binaries` | Check required binaries |
| `permissions` | Check file permissions |
| `geoip` | Check GeoIP system status |
| `pro` | Check NFTBan Pro subscription status |
| `registries` | Check registry files validity |
| `install` | Verify installation completeness |
| `conflicts` | Detect conflicting firewalls |
| `config` | Show module and config status |
| `rbl` | Check RBL monitoring health |
| `gui` | Check GUI/UI status |
| `help` | Show help message |

### Health RBL Check

```bash
# Check RBL monitoring system health
nftban health rbl
```

Output shows:
- RBL enabled status
- Timer status (active/inactive)
- Last check timestamp
- Cache directory status
- Alert email configuration

### Banner Health Indicator

The CLI banner displays a health indicator:

| Icon | Status | Meaning |
|------|--------|---------|
| [OK] | OK | System healthy, all checks passed |
| [WARN] | WARNING | Minor issues detected |
| [ERR] | ERROR | Critical issues found |
| [?] | UNKNOWN | Health check not run yet |

Health status is updated by `nftban-health.timer` (runs daily).

### Configuration Status

```bash
# Show enabled modules and config status
nftban health config

# Verbose with file paths
nftban health config --verbose
```

Output shows:
- Module enabled/disabled status (ON / OFF)
- Service status (running, stopped, timer)
- Config status (current, CHANGED, default)
- Reload hint when needed

### Conflict Detection

```bash
# Detect conflicting firewalls
nftban health conflicts

# Auto-fix conflicts (remove them)
nftban health conflicts --fix

# Auto-confirm removal
nftban health conflicts --fix --yes
```

Detects: fail2ban, ufw, firewalld, CSF, iptables

---

## Configuration Management

### Config Commands

```bash
# Show merged configuration (defaults + overrides)
nftban config show

# Get specific module config
nftban config get portscan
nftban config get portscan --json

# Set a value (writes to .conf.local)
sudo nftban config set portscan PORTSCAN_BAN_THRESHOLD=20

# Reset to default
sudo nftban config reset portscan PORTSCAN_BAN_THRESHOLD

# Validate configuration
nftban config test
nftban config test --verbose

# Show config differences
nftban config diff
```

### Config Reload

Apply configuration changes to running services:

```bash
# Reload all services
sudo nftban config reload

# Reload specific module
sudo nftban config reload portscan
sudo nftban config reload login

# Check status before reload
nftban config status
```

**Module to Service Mapping:**

| Module | Service | Reload |
|--------|---------|--------|
| portscan, ddos, geoban | nftband | SIGHUP |
| login | nftban-login-monitor | SIGHUP |
| feeds, zabbix | Timer-based | Auto |

---

## Firewall Management

### nftables Control

```bash
# Start/stop/restart nftables
nftban nftables start
nftban nftables stop
nftban nftables restart
nftban nftables reload
nftban nftables status

# Validate configuration
nftban nftables validate

# Backup/restore
nftban nftables backup
nftban nftables restore
```

### IP Ban/Unban

```bash
# Ban an IP
nftban ban 1.2.3.4
nftban ban 1.2.3.4 --reason "Manual block"
nftban ban 1.2.3.4 --timeout 1h    # Temporary ban

# Unban an IP
nftban unban 1.2.3.4

# List all banned IPs
nftban list
nftban list --json

# Search for specific IP
nftban search 1.2.3.4
```

### Whitelist Management

```bash
# Add to whitelist
nftban whitelist add 10.0.0.1
nftban whitelist add 10.0.0.0/24 --comment "Office network"

# Remove from whitelist
nftban whitelist remove 10.0.0.1

# List whitelist
nftban whitelist list

# Auto-whitelist system IPs (prevents lockout)
nftban whitelist-system sync
```

---

## Protection Modules

### DDoS Protection

```bash
# Enable/disable DDoS module
nftban ddos enable
nftban ddos disable
nftban ddos status
```

### Portscan Detection

```bash
# Enable/disable portscan detection
nftban portscan enable
nftban portscan disable
nftban portscan status
```

### Threat Feeds

```bash
# List available feeds
nftban feeds list

# Enable a feed
nftban feeds enable FIREHOL_LEVEL1

# Update feeds manually
nftban feeds update

# Show feed statistics
nftban feeds stats
```

### Trust Module (CDN/Cloud Provider Whitelisting)

Automatically whitelist IP ranges from trusted CDN and cloud providers.

**Supported Providers:**
- `CLOUDFLARE` - Cloudflare CDN/Proxy
- `AWS` - Amazon Web Services
- `GOOGLE` - Google Cloud Platform
- `AZURE` - Microsoft Azure
- `DIGITALOCEAN` - DigitalOcean
- `FASTLY` - Fastly CDN

```bash
# List all available providers
nftban trust list

# Enable a provider
sudo nftban trust enable CLOUDFLARE
sudo nftban trust enable AWS

# Disable a provider
sudo nftban trust disable CLOUDFLARE

# Update IP ranges (all enabled providers)
sudo nftban trust update

# Update specific provider
sudo nftban trust update CLOUDFLARE

# Check status
nftban trust status
nftban trust status CLOUDFLARE

# Cloudflare shortcut (backward compatible)
sudo nftban cloudflare enable
sudo nftban cloudflare update
nftban cloudflare status
```

**Configuration:** `/etc/nftban/conf.d/trust.conf`
**Whitelist files:** `/etc/nftban/whitelist.d/30-trust-*.conf`

### GeoIP & Country Blocking

```bash
# Update GeoIP database (DB-IP Lite by default)
nftban geoip update

# Check database status
nftban geoip status

# Lookup IP location
nftban geoip lookup 1.2.3.4
nftban geoip lookup 1.2.3.4 --json

# Configure GeoIP provider
nftban geoip config show                    # Show current config
nftban geoip config set-source dbip         # Use DB-IP (default)
nftban geoip config set-source maxmind      # Use MaxMind
nftban geoip config set-key YOUR_KEY        # Set MaxMind license key
nftban geoip config test-download           # Test download

# Block countries
nftban geoban block CN RU KP

# Allow countries
nftban geoban allow US CA GB

# List blocked countries
nftban geoban list
```

### Login Monitor

The login monitor automatically detects and protects against brute-force attacks on multiple services.

**Monitored Services (auto-detected):**

| Category | Services |
|----------|----------|
| **System** | SSH, SU, SUDO |
| **Email MTA** | Postfix, Exim |
| **Email IMAP/POP** | Dovecot |
| **Webmail** | Roundcube |
| **CMS** | WordPress (wp-login + xmlrpc) |
| **FTP** | Pure-FTPd, vsftpd, ProFTPD |
| **Panel** | DirectAdmin, cPanel, Plesk, CWP, CyberPanel |

**Ban Threshold:**
- **Default:** 10 failed attempts in 5 minutes = Auto-ban
- Same threshold for all services (simple approach)

```bash
# Enable login monitoring (auto-detects services)
sudo nftban login enable

# Check status (shows detected services)
nftban login status

# Disable login monitoring
sudo nftban login disable

# View logs
nftban login logs 100

# Test alert email
nftban login test
```

**Configuration** (`/etc/nftban/conf.d/login_alert.conf`):

```bash
# Threshold settings
LOGIN_FAIL_THRESHOLD=10     # Failed attempts before ban
LOGIN_FAIL_WINDOW=300       # Time window (5 minutes)

# Per-service override (optional)
LOGIN_SERVICE_SSH_FAIL_THRESHOLD=3        # Stricter for SSH
LOGIN_SERVICE_WORDPRESS_FAIL_THRESHOLD=10 # More lenient for WP
```

---

## RBL Monitoring

RBL (Real-time Blackhole List) monitoring checks your server IPs against email blacklists.

### RBL Commands

```bash
# Check server IPs against RBL providers
nftban rbl check

# Check specific IP
nftban rbl check --ip 1.2.3.4

# Force fresh check (ignore cache)
nftban rbl check --fresh

# Full server check (all IPs + hostname)
nftban rbl server check

# Show RBL monitoring status
nftban rbl status

# List configured RBL providers
nftban rbl list
```

### RBL Subcommands

| Subcommand | Description |
|------------|-------------|
| `check` | Check IPs against RBL servers |
| `server` | Check full server (all IPs + hostname) |
| `status` | Show RBL monitoring status |
| `list` | List configured RBL providers |
| `enable` | Enable scheduled RBL checks |
| `disable` | Disable scheduled RBL checks |
| `cache` | Manage RBL cache (purge, show) |
| `alert` | Test alert system |
| `critical` | Manage critical IPs (mail, web, panel servers) |
| `watchlist` | Monitor external IPs of interest |

### Critical IPs

```bash
# List critical IPs
nftban rbl critical list

# Add mail server as critical IP
nftban rbl critical add 203.0.113.10 mail

# Add web server
nftban rbl critical add 198.51.100.5 web

# Remove critical IP
nftban rbl critical remove 203.0.113.10
```

**Tags:** mail, web, panel, smtp, dns

### Watchlist (External IPs)

Monitor customer or partner IPs for blacklisting.

```bash
# List watched IPs
nftban rbl watchlist list

# Add customer server to watchlist
nftban rbl watchlist add 198.51.100.5 "Customer ABC mail server"

# Check all watched IPs
nftban rbl watchlist check

# Check with alerts
nftban rbl watchlist check --alert

# Remove from watchlist
nftban rbl watchlist remove 198.51.100.5
```

### Check Options

| Option | Description |
|--------|-------------|
| `--ip IP` | Check specific IP address |
| `--fresh` | Ignore cache, force fresh check |
| `--json` | Output in JSON format |
| `--verbose` | Show all results (including clean) |
| `--quiet` | Minimal output (for cron) |
| `--alert` | Send alert email if listings found |
| `--sequential` | Use sequential DNS (default: parallel) |

**Configuration:**
- `/etc/nftban/conf.d/rbl/main.conf` - Main configuration
- `/etc/nftban/conf.d/rbl/rbls.conf` - RBL providers list
- `/etc/nftban/conf.d/rbl/watchlist.conf` - Watched IPs

---

## Suricata IDS

NFTBan integrates with Suricata IDS for intelligent threat detection.

### Suricata Commands

```bash
# Install Suricata (automated)
sudo nftban suricata install

# Enable and start
sudo nftban suricata enable

# Disable and stop
sudo nftban suricata disable

# Check status
nftban suricata status
```

### Suricata Subcommands

| Subcommand | Description |
|------------|-------------|
| `install` | Install Suricata IDS (automated) |
| `enable` | Enable and start Suricata service |
| `disable` | Stop and disable Suricata service |
| `status` | Show Suricata status and recent alerts |
| `eve` | EVE JSON log health check |
| `profile` | Manage performance profiles |
| `scan` | Scan services and auto-configure |
| `services` | Manage service configuration |
| `rules` | Manage Suricata rules |
| `category` | Manage rule categories |
| `sid` | SID enable/disable and stats |
| `local` | Manage local user rules |
| `custom` | Manage nftban auto-rules |
| `recommend` | Get intelligent rule recommendations |

### Rule Management

```bash
# View ruleset status
nftban suricata rules status

# Update rules from ET/Open
sudo nftban suricata rules update

# Apply pending changes
nftban suricata rules apply

# List available backups
nftban suricata rules list-backups

# Rollback to backup
nftban suricata rules rollback 20260202-120000

# Generate rules list
nftban suricata rules generate
```

### Profile Management

```bash
# Auto-detect optimal profile
nftban suricata profile detect

# Apply specific profile
sudo nftban suricata profile set standard

# Show current profile
nftban suricata profile show

# Validate profile
nftban suricata profile validate
```

**Profiles:**

| Profile | CPU/RAM | Use Case |
|---------|---------|----------|
| `minimal` | 2 cores / 2 GB | Tiny VPS, stability first |
| `standard` | 4 cores / 4-8 GB | Most servers (default) |
| `maximum` | 8+ cores / 8-16 GB | High traffic, deep inspection |

### SID Management

```bash
# Disable a noisy rule
nftban suricata sid disable 2100498

# Force-enable a rule
nftban suricata sid enable 2024792

# List all SID overrides
nftban suricata sid list

# View top triggered SIDs
nftban suricata sid top

# Get SID details
nftban suricata sid info 2100498

# Recent SID triggers
nftban suricata sid recent
```

### Category Management

```bash
# List rule categories
nftban suricata category list

# Enable category
nftban suricata category enable emerging-malware

# Disable category
nftban suricata category disable emerging-policy
```

### Service Scanning

```bash
# Quick port scan
nftban suricata scan

# Deep scan with protocol detection
nftban suricata scan deep
```

---

## Detection Modes

The `modes` command provides a unified overview of detection modes across all protection modules.

### Modes Command

```bash
# Show detection modes overview
nftban modes

# JSON output
nftban modes --json

# Show help
nftban modes help
```

### Detection Modes

Each protection module (Portscan, DDoS, Login) can operate in different modes:

| Mode | Description |
|------|-------------|
| `auto` | Automatically choose based on Suricata availability |
| `classic` | Traditional log-based detection (no IDS) |
| `suricata` | Use Suricata IDS for intelligent detection |
| `hybrid` | Use both classic and Suricata together |

### Output Columns

| Column | Description |
|--------|-------------|
| Module | Protection module name |
| Config | Configured mode (from conf.d/<module>/main.conf) |
| Effective | Actual mode in use after auto-detection |
| Reason | Why this effective mode was chosen |

### Changing Modes

```bash
# Change portscan mode
nftban portscan mode set suricata

# Change DDoS mode
nftban ddos mode set classic
```

---

## Reporting & Monitoring

### Statistics

```bash
# Show statistics dashboard
nftban stats
nftban stats dashboard

# JSON output
nftban stats --json
```

### Status

```bash
# Overall system status
nftban status
nftban status --json
```

### Reports

```bash
# Generate full system report
nftban report generate

# Email report
nftban report mail admin@example.com
```

### Services & Timers

```bash
# Check service status
nftban services status

# List timers
nftban timers list
nftban timers status
```

---

## Debug & Troubleshooting

### Debug Mode

```bash
# Show debug status
nftban debug status

# Enable debug trace
nftban debug enable

# Disable debug trace
nftban debug disable

# View trace log
nftban debug trace recent

# Debug dump
nftban debug dump config
nftban debug dump env
nftban debug dump all
```

### Smoke Test

```bash
# Run smoke test
nftban smoke run

# Quick test (core commands only)
nftban smoke quick
```

### Emulate (Test Rules)

```bash
# Simulate packet decision
nftban emulate --src 1.2.3.4 --dst 10.0.0.1 --port 22
```

---

## Environment Variables

```bash
# Override default paths
export NFTBAN_CONF_DIR=/etc/nftban
export NFTBAN_LIB_DIR=/usr/lib/nftban
export NFTBAN_LOG_DIR=/var/log/nftban

# Set log level
export NFTBAN_LOG_LEVEL=DEBUG

# Disable banner
export NFTBAN_BANNER_MODE=none
```

---

## Man Page

```bash
# View man page
man nftban

# Man page location
/usr/share/man/man8/nftban.8.gz
```

---

## Tips

| Tip | Command |
|-----|---------|
| Quick start | `nftban status && nftban health` |
| Interactive menu | `nftban menu` |
| Tab completion | Use TAB to auto-complete |
| JSON output | Add `--json` for machine-readable output |
| Per-command help | `nftban <command> --help` |

---

**See Also:**
- [Home](Home)
- [Installation Guide](Installation)
- [Security Architecture](Security-Architecture)
- [Configuration Reference](Configuration-Reference)
- [Metrics Architecture](Metrics-Architecture)
