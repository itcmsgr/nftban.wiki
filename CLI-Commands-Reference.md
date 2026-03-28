# CLI Commands Reference

Complete command reference for NFTBan. All commands follow the pattern `nftban <command> [subcommand] [options]`.

**Command Count:** 76 shell commands (cmd_*.sh) + 15 Go commands (cmd_*.go) = 91 total CLI entry points.

---

## Table of Contents

- [Command Overview](#command-overview)
- [Global Flags](#global-flags)
- [Core Commands](#core-commands)
- [Firewall & Security](#firewall--security)
- [Protection Modules](#protection-modules)
- [Monitoring & Reporting](#monitoring--reporting)
- [System & Maintenance](#system--maintenance)
- [Debug & Testing](#debug--testing)
- [Emulate Command](#emulate-command)
- [Environment Variables](#environment-variables)
- [Exit Codes](#exit-codes)
- [References](#references)

---

## Command Overview

```
USAGE:
  nftban <command> [subcommand] [options]

CORE:
  status           System status overview
  health           Diagnostics and auto-heal
  validate         Firewall validation (tables, sets, chains)
  config           Configuration management (validate, doctor, diff, audit, apply)
  sync             Atomic nftables reload
  version          Version and component info
  help             Show help

FIREWALL & SECURITY:
  firewall         nftables management (init, reload, reset)
  firewall-logs    Firewall log analysis
  nftables         Direct nftables control (start, stop, reload)
  ban              Ban IP (--timeout 1h for temporary)
  unban            Unban IP
  list             List banned/whitelisted IPs
  check            Check if IP/port is allowed or blocked
  search           Search IP across sets, feeds, geoban
  whitelist        Manage whitelists (add, remove, list)
  whitelist-system Auto-whitelist essential IPs (gateway, DNS)
  profile          Security profiles (basic, standard, advanced)
  panel            Web hosting panel integration
  permissions      File permission audit and enforcement
  polkit           Polkit authorization management (RBAC)
  port             Port management (add, remove, block, unblock)
  cloudflare       Cloudflare integration (alias for: trust CLOUDFLARE)
  flush            Emergency flush/reset nftables sets

PROTECTION MODULES:
  ddos             DDoS protection (SYN flood, rate limiting)
  portscan         Port-scan detection (Suricata or kernel logs)
  login            Login monitor — SSH, mail, FTP, panels (via nftband daemon)
  botscan          Bot/crawler detection (User-Agent patterns)
  feeds            Threat feeds (list, enable, disable, update)
  rbl              RBL monitoring (check, watchlist, critical IPs)
  suricata         Suricata IDS management (install, rules, profiles)
  modes            Detection modes overview (auto/classic/suricata/hybrid)
  trust            Trusted providers (Cloudflare, AWS, Google, Azure)
  country          Country blocking by ISO code
  geoip            IP geolocation lookup (DB-IP or MaxMind)
  geoban           Geographic IP blocking (ban/unban by country)

INTELLIGENCE & DETECTION:
  tunnel           DNS tunnel suspicion monitor (advisory-only)
  botguard         HTTP bot guard (crawler detection)

MONITORING & REPORTING:
  gui              Web GUI (nftban-ui on port 8443)
  metrics          Metrics status and export
  zabbix           Zabbix trapper export
  connector        Connectors (Elasticsearch, Kafka, syslog, webhook)
  stats            Statistics (top IPs, recent bans, trends)
  watchdog         System resource monitoring
  report           Security reports (HTML, email)
  services         Systemd services status
  timers           Systemd timer management
  mail             Email notifications
  snapshot         Configuration and statistics snapshots

SYSTEM & MAINTENANCE:
  system           System enable/disable (nftables + suricata + login)
  update           Automated updates (RPM, DEB, Git, Local)
  cleanup          Evict old permanent bans to free memory
  protect          Mark bans as protected (never auto-evict)
  unprotect        Remove protection from bans
  queue            Task queue and dead-letter queue management
  support          Collect diagnostic bundle for troubleshooting
  pro              NFTBan Pro subscription management

DEBUG & TESTING:
  debug            Debug mode (verbose logging, trace)
  smoke            Smoke tests (quick validation)
  test             Test suite (validation tests)
  emulate          Simulate packet decision (test rules)
  setup            Initial system setup
  wizard           Interactive setup wizard
  menu             Interactive TUI menu

UTILITY:
  module           Module inventory and validation
  fhs              FHS compliance reporting
```

---

## Global Flags

These flags are supported by most commands:

| Flag | Short | Description |
|------|-------|-------------|
| `--json` | `-j` | Machine-readable JSON output |
| `--quiet` | `-q` | Minimal output (for cron/automation) |
| `--verbose` | `-v` | Detailed output with additional context |
| `--help` | `-h` | Show help for the command |

---

## Core Commands

### status

Show global system status overview.

```bash
nftban status
nftban status --json
```

### health

System diagnostics with optional auto-heal.

```bash
nftban health check
nftban health check --auto-heal
nftban health summary
nftban health json
```

| Subcommand | Description |
|------------|-------------|
| `check` | Comprehensive health check (default) |
| `check --auto-heal` | Check and fix issues automatically |
| `check --cache-status` | Write result for banner display |
| `summary` | One-line status summary |
| `json` | JSON output |
| `report [format]` | Generate report (terminal, html, json) |
| `fix [target]` | Fix specific target: `permissions`, `directories`, `services`, `all` |
| `services` | Check systemd services status |
| `modules` | Check loaded modules |
| `binaries` | Check required binaries |
| `permissions` | Check file permissions |
| `geoip` | Check GeoIP system status |
| `pro` | Check NFTBan Pro subscription status |
| `registries` | Check registry files validity |
| `install` | Verify installation completeness |
| `conflicts` | Detect conflicting firewalls (fail2ban, ufw, firewalld, CSF) |
| `config` | Show module and config status |
| `rbl` | Check RBL monitoring health |
| `gui` | Check GUI/UI status |

**Flags:**

| Flag | Description |
|------|-------------|
| `--auto-heal` | Automatically fix detected issues |
| `--verbose` | Include file paths and detailed info |
| `--quiet` | Minimal output |
| `--cache-status` | Write health result cache for banner |

**Conflict detection:**

```bash
nftban health conflicts
nftban health conflicts --fix
nftban health conflicts --fix --yes
```

Detects: fail2ban, ufw, firewalld, CSF, iptables.

**Banner health indicator:**

| Icon | Status | Meaning |
|------|--------|---------|
| [OK] | OK | All checks passed |
| [WARN] | WARNING | Minor issues detected |
| [ERR] | ERROR | Critical issues found |
| [?] | UNKNOWN | Health check not run yet |

Updated by `nftban-health.timer` (runs daily).

### config

Manage configuration settings.

```bash
# View configuration
nftban config show
nftban config get portscan
nftban config get portscan --json

# Modify configuration (writes to .conf.local)
sudo nftban config set portscan PORTSCAN_BAN_THRESHOLD=20
sudo nftban config reset portscan PORTSCAN_BAN_THRESHOLD

# Integrity & validation (v1.51.0+)
nftban config validate              # Config schema + nft syntax validation
nftban config validate --verbose
nftban config doctor                # Full system integrity audit (config↔kernel↔runtime)
nftban config doctor --json         # JSON output (nftban-doctor-v1 schema)
nftban config diff                  # Show config overrides
nftban config diff --kernel         # Compare config vs live kernel state
nftban config audit                 # Check for drift, deprecated keys, new options
nftban config audit --json

# Apply changes
sudo nftban config apply            # Validate + reload (atomic)
sudo nftban config reload           # Reload specific module
sudo nftban config reload portscan
```

**Module to service mapping:**

| Module | Service | Reload Method |
|--------|---------|---------------|
| portscan, ddos, geoban | `nftband.service` | SIGHUP |
| login | `nftband.service` (loginmon module) | SIGHUP |
| feeds, zabbix | Timer-based | Automatic |

**Config Doctor checks (L1-L4):**

| Level | What it checks |
|-------|----------------|
| L1 | Module enabled in config |
| L2 | Module materialized in kernel (nft tables/chains/sets) |
| L3 | Module referenced (rules using the sets) |
| L4 | Effective targeting (protects the RIGHT thing — SSH port match, HTTP port presence, DDoS jump ordering, SYNPROXY SSH exclusion) |

**Per-family validation (v1.52.0+):**

All doctor checks run against **both IPv4 (`ip nftban`) and IPv6 (`ip6 nftban`) families**:

| Check | Description |
|-------|-------------|
| IPv4/IPv6 chain parity | Detects chains present in `ip` but missing in `ip6` (e.g., enabled module missing IPv6 rules) |
| Per-family counter validation | Verifies 11+ named counters exist in each family independently (`ip` and `ip6`) |
| Per-family port sets | `config diff --kernel` compares `tcp_ports_in` from config against kernel state |
| Module L2 per-family | Chain/set existence checked per address family |

### configaudit (deprecated)

Use `nftban config audit` instead.

### configtest (deprecated)

Use `nftban config validate` instead.

### version

```bash
nftban version
```

---

## Firewall & Security

### nftables

Direct nftables control.

```bash
nftban nftables start
nftban nftables stop
nftban nftables restart
nftban nftables reload
nftban nftables status
nftban nftables validate
nftban nftables backup
nftban nftables restore
```

### firewall

Schema management and validation. **New in v1.17.7.**

```bash
# Validate schema structure
nftban firewall validate
nftban firewall validate --json

# Check IP/port status
nftban firewall check 1.2.3.4
nftban firewall check 22

# Statistics
nftban firewall stats
nftban firewall stats --json

# View firewall logs
nftban firewall logs
nftban firewall logs --live

# Reload ruleset from config
nftban firewall reload

# Rebuild schema (fix corruption, keeps IPs)
nftban firewall rebuild
nftban firewall rebuild --force

# Complete reset (fresh start, loses all data)
nftban firewall reset --force
```

| Subcommand | Purpose |
|------------|---------|
| `validate` | Check schema structure against NFTBan spec |
| `check` | Check if IP or port is blocked/allowed |
| `stats` | Show tables, chains, sets, rule counts |
| `logs` | View firewall logs (on-demand) |
| `reload` | Reload nftables from config. **v1.34.0:** Also re-applies DDoS rules if enabled (calls `nftban ddos reload`) to prevent unprotected state after reload. |
| `rebuild` | Rebuild schema, remove rogue tables, keep IPs |
| `reset` | Complete reset (flush all, rebuild clean) |

**When to use rebuild vs reset:**

| Scenario | Command |
|----------|---------|
| Schema validation errors | `nftban firewall rebuild` |
| Rogue tables (ip raw, ip6 raw) | `nftban firewall rebuild` |
| Complete corruption | `nftban firewall reset --force` |
| Fresh start needed | `nftban firewall reset --force` |

### ban / unban

```bash
nftban ban 1.2.3.4
nftban ban 1.2.3.4 --reason "Manual block"
nftban ban 1.2.3.4 --timeout 1h

nftban unban 1.2.3.4
```

### list / search / check

```bash
nftban list
nftban list --json
nftban search 1.2.3.4
nftban check 1.2.3.4
```

### whitelist

```bash
nftban whitelist add 10.0.0.1
nftban whitelist add 10.0.0.0/24 --comment "Office network"
nftban whitelist remove 10.0.0.1
nftban whitelist list
nftban whitelist-system sync
```

### profile

```bash
nftban profile list
nftban profile apply basic
nftban profile show
```

Profiles: `basic`, `standard`, `advanced`, `enterprise`.

### port

Port management with explicit protocol and direction control.

**Syntax:** `nftban port add <port> <protocol> <direction>`

| Argument | Values | Description |
|----------|--------|-------------|
| port | 1-65535 | Port number |
| protocol | `tcp`, `udp`, `both` | Protocol to allow |
| direction | `in`, `out`, `inout` | Traffic direction |

**Examples:**

```bash
# Web server (incoming requests)
nftban port add 80 tcp in
nftban port add 443 both inout      # HTTPS + HTTP/3 QUIC

# Zabbix agent (server polls us on 10050, we connect to 10051)
nftban port add 10050 tcp in        # Agent passive checks
nftban port add 10051 tcp out       # Agent active checks (outbound to server)

# DNS server (queries + responses)
nftban port add 53 both inout

# SMTP relay (outbound only)
nftban port add 25 tcp out

# Remove/block ports
nftban port remove 8080
nftban port block 3389              # Block RDP
nftban port unblock 3389            # Unblock (adds with both/inout)

# Status (3-section view)
nftban port status                  # All sections
nftban port status --listening      # Only listening services
nftban port status --inbound        # Only inbound firewall policy
nftban port status --outbound       # Only outbound firewall policy
nftban port status --json
nftban port detailed
```

#### Egress (Outbound) Policy Management

Audit and enforce outbound port policy. Captures unknown outbound connections for learning.

```bash
# View outbound counters and allowed ports
nftban port egress stats

# Audit unknown outbound ports (last 24h default)
nftban port egress audit
nftban port egress audit 48         # Last 48 hours

# Get recommendations based on audit
nftban port egress recommend

# Enable restrictive outbound policy (policy drop)
nftban port egress enforce
```

**Workflow:**
1. `nftban port egress stats` - Check current counters
2. `nftban port egress audit 48` - Collect traffic data
3. `nftban port egress recommend` - See suggested additions
4. `nftban port add <port> tcp out` - Add missing ports
5. `nftban emulate --out :443` - Test if port allowed
6. `nftban port egress enforce` - Enable restrictive mode

**4-Set nftables Architecture:**

| Set | Description |
|-----|-------------|
| `tcp_ports_in` | TCP ports allowed inbound |
| `tcp_ports_out` | TCP ports allowed outbound |
| `udp_ports_in` | UDP ports allowed inbound |
| `udp_ports_out` | UDP ports allowed outbound |

**Config format:** `PORT/PROTOCOL/DIRECTION` (e.g., `80/T/I`, `443/B/IO`)

### permissions

```bash
nftban permissions
sudo nftban permissions enforce
```

### polkit

Validate and manage Polkit authorization rules for RBAC.

```bash
nftban polkit status
nftban polkit validate
nftban polkit install
```

| Subcommand | Description |
|------------|-------------|
| `status` | Show current Polkit rules status |
| `validate` | Check rules for correctness |
| `install` | Install NFTBan Polkit rules |

**Roles:** `nftban-operator`, `nftban-auditor`, `nftban-panel`

### flush

Emergency flush/reset commands for nftables sets.

```bash
# Flush specific sets
sudo nftban flush blacklist
sudo nftban flush whitelist
sudo nftban flush feeds
sudo nftban flush geoban

# Flush all sets
sudo nftban flush all
sudo nftban flush all --confirm
```

| Target | Description |
|--------|-------------|
| `blacklist` | Clear blacklist_ipv4 and blacklist_ipv6 sets |
| `whitelist` | Clear whitelist sets |
| `feeds` | Clear all threat feed sets |
| `geoban` | Clear geographic block sets |
| `all` | Flush all NFTBan sets (requires --confirm) |

**Warning:** Use with caution. Flushing sets removes all blocks/allows immediately.

### firewall-logs

Analyze firewall logs for blocked traffic patterns.

```bash
nftban firewall-logs
nftban firewall-logs --lines 100
nftban firewall-logs --json
```

---

## Protection Modules

### ddos

```bash
sudo nftban ddos enable
sudo nftban ddos disable
sudo nftban ddos reload
nftban ddos status
nftban ddos stats
nftban ddos stats --json
nftban ddos mode show
sudo nftban ddos mode set classic
```

| Subcommand | Description |
|------------|-------------|
| `enable` | Enable DDoS protection (applies nftables rules + restarts daemon) |
| `disable` | Disable DDoS protection (removes rules from nftables) |
| `reload` | Reload DDoS rules (disable + enable). Re-reads config, strips SSH port from SYNPROXY, prevents duplicate rules. **New in v1.34.0.** |
| `status` | Show DDoS protection status |
| `stats` | Show DDoS statistics (`--json` for API/GUI) |
| `test` | Test DDoS protection rules |
| `mode` | Show or set protection mode (`auto`\|`classic`\|`suricata`\|`hybrid`) |

**SYNPROXY SSH Lockout Prevention (v1.34.0):**

The SSH port is **always stripped** from SYNPROXY rules at deploy time, regardless of what `DDOS_SYNPROXY_PORTS` contains in the config file. This prevents a critical bug where `notrack` in the raw table (which fires before the filter chain) breaks conntrack for whitelisted IPs — their SSH ACK arrives as `ct state INVALID` and gets dropped even though their SYN was accepted by the whitelist rule.

The `ddos reload` command is the correct way to re-apply DDoS rules after configuration changes. It is also called automatically by `nftban firewall reload` when DDoS protection is enabled.

**Configuration:**
- `/etc/nftban/conf.d/ddos/main.conf` — Master enable/disable, mode
- `/etc/nftban/conf.d/ddos/classic.conf` — Rate limits, SYNPROXY, connection limits
- `/etc/nftban/conf.d/ddos/main.conf.local` — Local overrides (created by enable/disable)

### portscan

```bash
sudo nftban portscan enable
sudo nftban portscan disable
nftban portscan status
nftban portscan mode show
sudo nftban portscan mode set suricata
```

### login

SSH/service login monitor with auto-detection.

```bash
sudo nftban login enable
sudo nftban login disable
nftban login status
nftban login logs 100
nftban login test
```

**Monitored services (auto-detected):**

| Category | Services |
|----------|----------|
| System | SSH, SU, SUDO |
| Email MTA | Postfix, Exim |
| Email IMAP/POP | Dovecot |
| Webmail | Roundcube |
| CMS | WordPress (wp-login + xmlrpc) |
| FTP | Pure-FTPd, vsftpd, ProFTPD |
| Panel | DirectAdmin, cPanel, Plesk, CWP, CyberPanel |

**Configuration:** `/etc/nftban/conf.d/login_alert.conf`

```bash
LOGIN_FAIL_THRESHOLD=10     # Failed attempts before ban
LOGIN_FAIL_WINDOW=300       # Time window (5 minutes)
```

### feeds

```bash
nftban feeds list
nftban feeds enable FIREHOL_LEVEL1
nftban feeds disable FIREHOL_LEVEL1
nftban feeds update
nftban feeds stats
```

### rbl

RBL (Real-time Blackhole List) monitoring.

```bash
nftban rbl check
nftban rbl check --ip 1.2.3.4
nftban rbl check --fresh
nftban rbl server check
nftban rbl status
nftban rbl list
nftban rbl enable
nftban rbl disable
```

| Subcommand | Description |
|------------|-------------|
| `check` | Check IPs against RBL servers |
| `server` | Check full server (all IPs + hostname) |
| `status` | Show RBL monitoring status |
| `list` | List configured RBL providers |
| `enable` | Enable scheduled RBL checks |
| `disable` | Disable scheduled RBL checks |
| `cache show` | Show cache statistics |
| `cache purge` | Purge all cached results |
| `alert test --ip IP` | Send test alert email |
| `critical list` | Show critical IPs |
| `critical add IP TAG` | Add critical IP (tags: mail, web, panel, smtp, dns) |
| `critical remove IP` | Remove critical IP |
| `watchlist list` | Show watched IPs |
| `watchlist add IP [DESC]` | Add IP with description |
| `watchlist remove IP` | Remove from watchlist |
| `watchlist check` | Check all watched IPs |
| `watchlist check --alert` | Check and send alerts |

**Flags:** `--ip`, `--fresh`, `--json`, `--verbose`, `--quiet`, `--alert`, `--sequential`

**Configuration:**
- `/etc/nftban/conf.d/rbl/main.conf`
- `/etc/nftban/conf.d/rbl/rbls.conf`
- `/etc/nftban/conf.d/rbl/watchlist.conf`

### suricata

Suricata IDS integration.

```bash
sudo nftban suricata install
sudo nftban suricata enable
sudo nftban suricata disable
nftban suricata status
```

| Subcommand | Description |
|------------|-------------|
| `install` | Install Suricata IDS (automated) |
| `enable` | Enable and start Suricata service |
| `disable` | Stop and disable Suricata service |
| `status` | Show status and recent alerts |
| `eve` | EVE JSON log health check |
| `profile detect` | Auto-detect optimal profile |
| `profile set <name>` | Apply profile (minimal, standard, maximum) |
| `profile show` | Show current profile |
| `profile validate` | Validate profile |
| `scan` | Quick port scan |
| `scan deep` | Deep scan with protocol detection |
| `services` | Manage service configuration |
| `rules status` | View ruleset status |
| `rules update` | Update rules from ET/Open |
| `rules apply` | Apply pending changes |
| `rules generate` | Generate enabled rules list |
| `rules list-backups` | List available backups |
| `rules rollback <id>` | Rollback to backup |
| `category list` | List rule categories |
| `category enable <name>` | Enable category |
| `category disable <name>` | Disable category |
| `sid disable <sid>` | Disable a rule |
| `sid enable <sid>` | Force-enable a rule |
| `sid list` | List all SID overrides |
| `sid top` | View top triggered SIDs |
| `sid info <sid>` | Get SID details |
| `sid recent` | Recent SID triggers |
| `local` | Manage local user rules |
| `custom list` | List custom rules |
| `custom add` | Add custom rule |
| `custom remove <sid>` | Remove custom rule |
| `custom validate` | Validate custom rules |
| `recommend` | Intelligent rule recommendations |

**Profiles:**

| Profile | CPU/RAM | Use Case |
|---------|---------|----------|
| `minimal` | 2 cores / 2 GB | Tiny VPS, stability first |
| `standard` | 4 cores / 4-8 GB | Most servers (default) |
| `maximum` | 8+ cores / 8-16 GB | High traffic, deep inspection |

### modes

Unified detection mode overview across all protection modules.

```bash
nftban modes
nftban modes --json
```

| Mode | Description |
|------|-------------|
| `auto` | Choose based on Suricata availability |
| `classic` | Traditional log-based detection (no IDS) |
| `suricata` | Use Suricata IDS for signature-based detection |
| `hybrid` | Use both classic and Suricata together |

**Output columns:** Module, Config (from conf.d), Effective (after auto-detection), Reason.

```bash
# Change per-module mode
nftban portscan mode set suricata
nftban ddos mode set classic
```

### trust

Trusted CDN/cloud provider whitelisting.

```bash
nftban trust list
nftban trust list --json
nftban trust status
nftban trust status --json
nftban trust status CLOUDFLARE --json
sudo nftban trust enable CLOUDFLARE
sudo nftban trust disable CLOUDFLARE
sudo nftban trust update
```

**JSON Output (v1.19.13):**

```bash
# List all providers with counts
nftban trust list --json | jq '.providers[] | select(.enabled==true)'

# Get status of specific provider
nftban trust status CLOUDFLARE --json | jq '{provider, ip_count: .ipv4_count + .ipv6_count}'

# Summary statistics
nftban trust status --json | jq '{enabled: .enabled_count, total_ips: .total_ranges}'
```

**Providers:** `CLOUDFLARE`, `QUICCLOUD`, `AWS`, `GOOGLE`, `AZURE`, `DIGITALOCEAN`, `FASTLY`

**Configuration:** `/etc/nftban/conf.d/trust.conf`
**Whitelist files:** `/etc/nftban/whitelist.d/30-trust-*.conf`

### geoip / geoban

```bash
nftban geoip update
nftban geoip status
nftban geoip lookup 1.2.3.4
nftban geoip lookup 1.2.3.4 --json
nftban geoip config show
nftban geoip config set-source dbip
nftban geoip config set-source maxmind
nftban geoip config set-key YOUR_KEY

nftban geoban block CN RU KP
nftban geoban allow US CA GB
nftban geoban list
```

### tunnel

DNS tunnel suspicion monitoring. **Advisory-only** — never bans or blocks. Added in v1.30.0.

```bash
# Enable/disable monitoring
sudo nftban tunnel enable
sudo nftban tunnel disable

# View status
nftban tunnel status
nftban tunnel status --json
nftban tunnel status --brief

# Run a scan
sudo nftban tunnel scan
sudo nftban tunnel scan --quiet       # For timer/cron use

# View results
nftban tunnel top
nftban tunnel top --limit 20
nftban tunnel top --json

# Signal breakdown for an IP
nftban tunnel explain 192.168.1.1
nftban tunnel explain 192.168.1.1 --json

# View configuration
nftban tunnel config
nftban tunnel config --json
```

| Subcommand | Description |
|------------|-------------|
| `status` | Show monitoring status and suspicion summary |
| `enable` | Enable scheduled scans (systemd timer, 5-min interval) |
| `disable` | Stop and disable scheduled scans |
| `scan` | Run a tunnel suspicion scan now |
| `top` | Show top suspected IPs ranked by score |
| `explain <IP>` | Show detailed signal breakdown for an IP |
| `config` | Show current configuration and thresholds |

**Flags:**

| Flag | Applies to | Description |
|------|-----------|-------------|
| `--json` / `-j` | status, top, explain, config | JSON output |
| `--brief` / `-b` | status | One-line summary |
| `--limit N` / `-l N` | top | Number of results (default: 10) |
| `--quiet` / `-q` | scan | Minimal output (for timer use) |

**5 DNS Signals:**

| Signal | Weight | Description |
|--------|--------|-------------|
| Label Entropy | 25% | Shannon entropy of subdomain labels (encoded data) |
| TXT Frequency | 20% | Ratio of TXT queries to total (data channel) |
| Subdomain Depth | 20% | Maximum nesting depth of subdomains |
| Query Volume | 20% | Total DNS queries per source IP |
| NXDOMAIN Ratio | 15% | Ratio of NXDOMAIN responses |

**Scoring:** Each signal is normalized to 0-100, weighted, and summed into a composite score (0-100). Levels: NONE (<30), LOW (30-59), MEDIUM (60-79), HIGH (80+).

**Supported DNS resolvers (auto-detected):** BIND 9, Unbound, dnsmasq, systemd-resolved.

**Configuration:** `/etc/nftban/conf.d/tunnel/main.conf`

**Systemd:** `nftban-tunnel.timer` (5-min interval), `nftban-tunnel.service` (oneshot scanner)

**State:** `/var/lib/nftban/tunnel/` — per-IP state files with configurable TTL (default: 24h)

---

## Monitoring & Reporting

### gui

```bash
sudo nftban gui enable
sudo nftban gui disable
nftban gui status
```

Web GUI available at `https://your-server:8443`.

### metrics

```bash
nftban metrics status
nftban metrics pipeline
nftban metrics export --dry-run
nftban metrics config
```

Prometheus export is **off by default**. Enable:

```bash
nftban config set NFTBAN_EXPORT_PROMETHEUS=true
```

| Data | Location |
|------|----------|
| Live statistics | `/var/lib/nftban/stats.json` |
| Ban history | `/var/log/nftban/bans.log` |
| Prometheus textfile | `/var/lib/node_exporter/textfile_collector/nftban.prom` |

**Collection groups:**

| Group | Interval | Metrics |
|-------|----------|---------|
| live | 60s | Active bans, event rate, daemon status |
| extended | 5min | Feed stats, module health |
| inventory | 1hr | Server info, configuration state |

### zabbix

```bash
nftban zabbix setup
nftban zabbix status
nftban zabbix test
nftban zabbix push
nftban zabbix discovery
nftban zabbix config
```

**Flags:** `--server=<host>`, `--port=<port>`, `--host=<name>`, `--tls`, `--psk`

### connector

Export to external systems.

```bash
nftban connector list
nftban connector list --status
nftban connector add elasticsearch --url=http://es:9200 --index=nftban
nftban connector test elasticsearch
nftban connector enable elasticsearch
nftban connector disable elasticsearch
nftban connector push
nftban connector show elasticsearch
```

**Connectors:** `elasticsearch`, `kafka`, `syslog`, `webhook`, `file`

### stats

```bash
nftban stats
nftban stats dashboard
nftban stats --json
```

### report

```bash
nftban report generate
nftban report mail admin@example.com
```

### services / timers

```bash
nftban services status
nftban timers list
nftban timers status
```

### mail

```bash
# Quick setup - one command to configure email
nftban mail setup admin@example.com --all --test

# Setup options
nftban mail setup <email> [--all] [--test] [--dry-run]
nftban mail setup --show              # View current config

# Other mail commands
nftban mail test [email]              # Send test email
nftban mail status                    # Check mail system status
nftban mail port-status               # Check firewall ports
nftban mail spool status              # Show queued mail
```

**Setup Options:**
| Option | Description |
|--------|-------------|
| `--all` | Enable all notification triggers |
| `--test` | Send test email after setup |
| `--dry-run` | Show what would be written |
| `--show` | Display current email configuration |

### snapshot

Create and manage configuration snapshots for backup and restore.

```bash
nftban snapshot create
nftban snapshot create --comment "Pre-upgrade backup"
nftban snapshot list
nftban snapshot restore <id>
nftban snapshot delete <id>
```

| Subcommand | Description |
|------------|-------------|
| `create` | Create new snapshot |
| `list` | List available snapshots |
| `restore <id>` | Restore from snapshot |
| `delete <id>` | Delete a snapshot |

**Systemd Timer:** `nftban-snapshot.timer` creates automatic snapshots.

---

## System & Maintenance

### system

Enable, disable, or restart the entire NFTBan system with comprehensive validation.

```bash
nftban system enable
nftban system disable
nftban system restart
nftban system status
```

| Subcommand | Description |
|------------|-------------|
| `enable` | Enable NFTBan with config validation and safety checks |
| `disable` | Gracefully stop NFTBan services |
| `restart` | Stop then start all NFTBan components |
| `status` | Show overall system status |

### update

Automated updates supporting multiple installation methods.

```bash
nftban update check
nftban update install
nftban update install --force
nftban update status
nftban update rollback
```

| Subcommand | Description |
|------------|-------------|
| `check` | Check for available updates |
| `install` | Download and install latest version |
| `install --force` | Force reinstall even if up to date |
| `status` | Show current version and update history |
| `rollback` | Restore previous version from backup |

**Supported sources:** RPM, DEB, Git, Local install (auto-detected).

**Configuration:** `/etc/nftban/update.conf`

### cleanup

Manage and evict old permanent bans to free memory.

```bash
nftban cleanup --dry-run
nftban cleanup --execute
nftban cleanup --stats
nftban cleanup --execute --count 50
```

| Option | Description |
|--------|-------------|
| `--dry-run` | Show what would be evicted (default) |
| `--execute` | Actually evict old bans |
| `--stats` | Show ban age statistics |
| `--count N` | Number of bans to evict (default: 100) |
| `--json` | JSON output |

### protect / unprotect

Mark permanent bans as protected to prevent automatic eviction.

```bash
# Protect a ban from cleanup
nftban protect 1.2.3.4
nftban protect 1.2.3.4 --json

# Remove protection
nftban unprotect 1.2.3.4
```

Protected bans are never removed by the cleanup command or automatic eviction.

### queue

Task queue and dead-letter queue (DLQ) management.

```bash
nftban queue status
nftban queue list
nftban queue dlq list
nftban queue dlq retry
nftban queue dlq purge
```

| Subcommand | Description |
|------------|-------------|
| `status` | Show queue health and statistics |
| `list` | List pending tasks |
| `dlq list` | List failed tasks in dead-letter queue |
| `dlq retry` | Retry failed tasks |
| `dlq purge` | Remove all failed tasks |

### support

Collect diagnostic information for troubleshooting.

```bash
nftban support bundle
nftban support bundle --output /tmp/support.tar.gz
```

Creates a tarball containing:
- System information (OS, kernel, resources)
- NFTBan configuration (secrets redacted)
- Recent logs (last 24 hours)
- Service status
- nftables ruleset

**Output:** `/tmp/nftban-support-<timestamp>.tar.gz`

### pro

NFTBan Pro subscription management.

```bash
nftban pro status
nftban pro enroll <token>
nftban pro features
nftban pro inventory
```

| Subcommand | Description |
|------------|-------------|
| `status` | Show subscription status |
| `enroll <token>` | Enroll with Pro license token |
| `features` | List Pro features and availability |
| `inventory` | Report server inventory to Pro API |

---

## Debug & Testing

### debug

```bash
nftban debug status
nftban debug enable
nftban debug disable
nftban debug trace recent
nftban debug dump config
nftban debug dump env
nftban debug dump all
```

### smoke

```bash
nftban smoke run
nftban smoke quick
```

### setup / wizard / menu

```bash
sudo nftban setup
nftban wizard
nftban menu
```

---

## Emulate Command

Simulate packet decision and explain why an IP would be blocked or allowed. Essential for debugging rule behavior without modifying state.

**Aliases:** `emulate`, `explain`, `test` (all work identically)

### Syntax

```
nftban emulate <ip> [options]
nftban emulate --out <ip:port>      # Test outbound connection
```

| Argument | Required | Description |
|----------|----------|-------------|
| `<ip>` | Yes* | IPv4 or IPv6 address to test (*not needed with --out) |

| Option | Short | Values | Default | Description |
|--------|-------|--------|---------|-------------|
| `--out` | - | ip:port or :port | - | Test outbound connection to IP:PORT |
| `--proto` | `-p` | tcp, udp, icmp | tcp | Protocol to test |
| `--port` | - | 1-65535 | - | Port number (for inbound tests) |
| `--direction` | `-d` | in, out, fwd | in | Traffic direction |
| `--json` | `-j` | - | false | JSON output |

### Examples

```bash
# Inbound: Test if IP can connect TO this server
nftban emulate 8.8.8.8
nftban emulate 8.8.8.8 --proto tcp --port 22

# Outbound: Test if this server can connect OUT (egress testing)
nftban emulate --out 8.8.8.8:443    # Test HTTPS to Google
nftban emulate --out :3306          # Test MySQL (any destination)
nftban emulate --out 10.0.0.1:25    # Test SMTP to specific IP

# JSON for scripts/API
nftban emulate 8.8.8.8 --json
nftban emulate --out :443 --json
```

> **Tip:** Use `nftban emulate --out` before running `nftban port egress enforce` to verify critical outbound ports are allowed.

### Output: Blocked IP

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
NFTBan Packet Emulation
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

INPUT:   8.8.8.8
RESULT:  ❌ BLOCKED

REASON
────────────────────────────────────────────────────────────
  Module............. threat_feeds
  Source............. BLOCKLISTDE_SSH
  List type.......... blacklist_ipv4
  Matching entry..... 8.8.0.0/16
  Table/Chain........ ip nftban → input
  Rule handle........ 42

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Output: Allowed IP

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
NFTBan Packet Emulation
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

INPUT:   10.0.0.1
RESULT:  ✅ ALLOWED

REASON
────────────────────────────────────────────────────────────
  Module............. whitelist
  Source............. manual
  List type.......... whitelist_ipv4
  Matching entry..... 10.0.0.0/8
  Table/Chain........ ip nftban → input
  Rule handle........ 12

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### JSON Output

```bash
nftban emulate 8.8.8.8 --proto tcp --port 22 --json
```

```json
{
  "query": {
    "ip": "8.8.8.8",
    "protocol": "tcp",
    "port": 22,
    "direction": "in",
    "family": "ipv4"
  },
  "result": {
    "decision": "block",
    "reason": {
      "module": "threat_feeds",
      "source": "BLOCKLISTDE_SSH",
      "list_type": "blacklist_ipv4",
      "matching_cidr": "8.8.0.0/16"
    },
    "nftables": {
      "family": "ip",
      "table": "nftban",
      "chain": "input",
      "rule_handle": 42,
      "set_name": "blacklist_ipv4"
    }
  },
  "evaluation_order": [
    {"set": "whitelist_ipv4", "matched": false},
    {"set": "blacklist_ipv4", "matched": true, "entry": "8.8.0.0/16"}
  ]
}
```

### Evaluation Order

The emulate command checks sets in the same order as nftables rules:

| Priority | Check | Action if Match |
|----------|-------|-----------------|
| 1 | Whitelist (`whitelist_ipv4/ipv6`) | ALLOW |
| 2 | Blacklist (`blacklist_ipv4/ipv6`) | BLOCK |
| 3 | GeoBan (country sets) | BLOCK |
| 4 | Port Filter (`tcp_ports_in/out`, `udp_ports_in/out`) | BLOCK if port not allowed for direction |
| 5 | Default Policy | BLOCK for new, ALLOW for established |

### CIDR Matching

When testing a single IP, the system finds the most specific (longest prefix) match:

| Set Entry | Matches 8.8.8.8? | Prefix |
|-----------|------------------|--------|
| `8.8.8.8` | Yes | /32 (exact) |
| `8.8.8.0/24` | Yes | /24 |
| `8.8.0.0/16` | Yes | /16 |

The most specific match (/32 > /24 > /16) is reported.

### Module Sources

| Module | Description |
|--------|-------------|
| `whitelist` | Admin-defined trusted IPs |
| `threat_feeds` | Threat intelligence feeds (FIREHOL_LEVEL1, EMERGING_THREATS, etc.) |
| `login_monitor` | Failed login detection |
| `portscan` | Port scan detection |
| `ddos` | DDoS protection |
| `geoban` | Geographic blocking (country codes) |
| `manual` | Manual bans (`99-manual.conf`) |
| `default_policy` | No rules matched, chain default applies |

### Script Integration

```bash
# Use exit codes for automation
if nftban emulate 1.2.3.4 >/dev/null 2>&1; then
    echo "IP is allowed"
else
    echo "IP is blocked"
fi
```

```bash
# Bulk check with JSON
for ip in $(cat suspicious_ips.txt); do
    result=$(nftban emulate "$ip" --json)
    decision=$(echo "$result" | jq -r '.result.decision')
    if [[ "$decision" == "allow" ]]; then
        echo "Warning: $ip is currently allowed"
    fi
done
```

---

## Environment Variables

```bash
export NFTBAN_CONF_DIR=/etc/nftban
export NFTBAN_LIB_DIR=/usr/lib/nftban
export NFTBAN_LOG_DIR=/var/log/nftban
export NFTBAN_LOG_LEVEL=DEBUG
export NFTBAN_BANNER_MODE=none
```

---

## Exit Codes

### General

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | Error (invalid input, runtime failure) |

### Emulate Command

| Code | Meaning |
|------|---------|
| 0 | Packet would be ALLOWED |
| 1 | Error (invalid input) |
| 2 | Packet would be BLOCKED |

### Health Check

| Code | Meaning |
|------|---------|
| 0 | OK |
| 1 | Warnings detected |
| 2 | Errors detected |

---

## References

- [FHS Compliance](./FHS-Compliance) — Filesystem layout and permissions
- [Configuration Reference](./Configuration-Reference) — All configuration options
- [Security Architecture](./Security-Architecture) — Security model and threat detection
- [Metrics Architecture](./Metrics-Architecture) — Metrics pipeline, Zabbix, Prometheus, connectors
- [Suricata IDS Integration](./Suricata-IDS-Integration) — Suricata setup and rules
- [Security Operations Guide](./Security-Operations-Guide#rbl-monitoring) — RBL blacklist monitoring
- [Installation Guide](./Installation-Guide) — Package installation
- `man nftban` — Man page (`/usr/share/man/man8/nftban.8`)
