# NFTBan CLI Commands Reference

**Complete command reference for NFTBan v1.0.0**

**ALL GUI configuration is done via CLI - No manual file editing required!**

---

## 🎯 Quick Navigation

- [Installation & Setup](#installation--setup)
- [GUI & Prometheus](#gui--prometheus)
- [Health & Diagnostics](#health--diagnostics)
- [Firewall Management](#firewall-management)
- [Module Configuration](#module-configuration)
- [Reporting & Monitoring](#reporting--monitoring)
- [Debug & Troubleshooting](#-debug--troubleshooting)

---

## 📦 Installation & Setup

### Initial Setup (One Command!)

```bash
# Install NFTBan CLI-only mode
nftban setup --mode cli

# Install NFTBan with GUI + Prometheus
nftban setup --mode gui

# Interactive setup wizard
nftban setup
```

### Security Profiles (Automated Configuration)

```bash
# List available profiles
nftban profile list
# Profiles:
# - basic       → Simple home/personal server
# - standard    → Small business server
# - advanced    → Production server with DDoS protection
# - enterprise  → Full protection (DDoS, portscan, geoban, feeds)

# Select a profile interactively
nftban profile select

# Apply profile directly
nftban profile apply basic
nftban profile apply standard
nftban profile apply advanced
nftban profile apply enterprise

# Show current profile
nftban profile show
```

**What profiles configure:**
- ✅ nftables rules
- ✅ fail2ban settings
- ✅ DDoS protection (advanced+)
- ✅ Portscan detection
- ✅ Geoban rules
- ✅ Threat feeds
- ✅ All module settings

**No manual config editing needed!**

---

## 🖥️ GUI & Prometheus

### Enable/Disable GUI Mode

```bash
# Enable GUI + Prometheus + Go binaries
sudo nftban gui enable

# What this does:
# 1. ✅ Installs nftban-ui, nftban-feeds, nftban-geoip (if not present)
# 2. ✅ Configures systemd services
# 3. ✅ Generates TLS certificates
# 4. ✅ Sets up Prometheus exporters
# 5. ✅ Enables metrics collection
# 6. ✅ Starts web GUI on https://SERVER:3940

# Disable GUI mode (keep firewall running)
sudo nftban gui disable

# What this does:
# 1. ✅ Stops nftban-ui service
# 2. ✅ Stops Prometheus exporters
# 3. ✅ Keeps firewall rules active
# 4. ✅ CLI commands still work
# 5. ✅ Switches back to bash-only mode

# Check GUI status
nftban gui status
```

### GUI Configuration (via CLI!)

```bash
# Change GUI port
nftban config gui PORT=19443

# Enable/disable TLS
nftban config gui TLS_ENABLED=true

# Set JWT secret
nftban config gui JWT_SECRET="your-secret-here"

# Set session timeout (minutes)
nftban config gui SESSION_TIMEOUT=120

# All changes applied immediately - no restart needed!
```

---

## 🏥 Health & Diagnostics

### System Health Check

```bash
# Comprehensive health check
nftban health check

# Auto-heal mode (fixes issues automatically)
nftban health check --auto-heal

# One-line summary
nftban health summary
# Output: ✓ Health: OK (28/28 checks passed)

# JSON output
nftban health json

# Specific subsystem checks
nftban health services     # Check systemd services
nftban health modules      # Check loaded modules
nftban health binaries     # Check Go binaries
nftban health permissions  # Check file permissions
nftban health geoip        # Check GeoIP database
```

### FHS Auto-Heal (Self-Healing File System)

```bash
# Check FHS compliance
nftban fhs status
nftban fhs check           # alias

# Show one-line summary
nftban fhs summary
# Output: ✓ FHS: 28/28 OK (100%)

# JSON output
nftban fhs json

# Generate HTML report
nftban fhs html-report
# Output: /var/lib/nftban/reports/fhs_20251119_143022.html

# Email FHS report
nftban fhs mail-report admin@example.com

# Auto-fix FHS issues
nftban health fix all            # Fix everything
nftban health fix directories    # Fix missing directories only
nftban health fix permissions    # Fix permissions only

# Enforce FHS (alias for fix)
nftban health enforce
```

**FHS auto-heal runs daily at 03:00 AM automatically!**

---

## 🔥 Firewall Management

### nftables Control

```bash
# Start/stop/restart nftables
nftban nftables start
nftban nftables stop
nftban nftables restart
nftban nftables reload
nftban nftables status

# Enable/disable autostart
nftban nftables enable
nftban nftables disable

# Validate nftables configuration
nftban nftables validate

# Show current ruleset
nftban nftables show

# Backup/restore nftables
nftban nftables backup
nftban nftables restore
```

### Firewall Rules Management

```bash
# Show active rules
nftban firewall show
nftban firewall status

# Validate firewall configuration
nftban firewall validate

# Check if IP is blocked
nftban firewall check 1.2.3.4

# Show firewall statistics
nftban firewall stats

# Flush specific chain
nftban firewall flush input
nftban firewall flush forward

# Reset to defaults (CAREFUL!)
nftban firewall reset
```

### IP Ban/Unban

```bash
# Ban an IP
nftban ban 1.2.3.4
nftban ban 1.2.3.4 --reason "Manual block" --duration 3600
nftban ban 1.2.3.4 --permanent

# Ban multiple IPs
nftban ban 1.2.3.4 2.3.4.5 3.4.5.6

# Unban an IP
nftban unban 1.2.3.4

# List all banned IPs
nftban list
nftban list --details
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
nftban whitelist list --json

# System whitelist (permanent IPs)
nftban whitelist system add 192.168.1.0/24
nftban whitelist system list
```

### Port Management

```bash
# Open a port
nftban port open 80 tcp
nftban port open 443 tcp
nftban port open 53 udp

# Close a port
nftban port close 8080 tcp

# List open ports
nftban port list
nftban port list --json

# Check if port is open
nftban port check 80 tcp
```

---

## 🔧 Module Configuration

### Fail2ban Integration

```bash
# Enable/disable fail2ban integration
nftban fail2ban enable
nftban fail2ban disable

# Start/stop fail2ban
nftban fail2ban start
nftban fail2ban stop
nftban fail2ban restart
nftban fail2ban status

# Show fail2ban jails
nftban fail2ban jails

# Show banned IPs from fail2ban
nftban fail2ban list

# Sync fail2ban bans to nftables
nftban fail2ban sync

# Configure fail2ban settings
nftban config fail2ban MAX_RETRY=5
nftban config fail2ban BAN_TIME=3600
nftban config fail2ban FIND_TIME=600
```

### DDoS Protection

```bash
# Enable/disable DDoS module
nftban ddos enable
nftban ddos disable

# Show DDoS status
nftban ddos status

# Enable specific DDoS protection
nftban ddos enable synflood
nftban ddos enable udpflood
nftban ddos enable icmpflood
nftban ddos enable httpflood

# Disable specific protection
nftban ddos disable synflood

# Configure DDoS thresholds
nftban config ddos SYNFLOOD_RATE=100
nftban config ddos SYNFLOOD_BURST=200
nftban config ddos UDPFLOOD_RATE=500
```

### Portscan Detection

```bash
# Enable/disable portscan detection
nftban portscan enable
nftban portscan disable

# Show portscan status
nftban portscan status

# Show portscan statistics
nftban portscan stats

# Configure portscan thresholds
nftban config portscan THRESHOLD=20
nftban config portscan BAN_TIME=7200
nftban config portscan WHITELIST="192.168.1.0/24"

# Control portscan module
nftban portscan control start
nftban portscan control stop
```

### Threat Feeds

```bash
# List available feeds
nftban feeds list

# Enable a feed
nftban feeds enable FIREHOL_LEVEL1
nftban feeds enable EMERGING_THREATS
nftban feeds enable ABUSE_CH
nftban feeds enable BLOCKLIST_DE

# Disable a feed
nftban feeds disable EMERGING_THREATS

# Update feeds manually
nftban feeds update

# Update specific feed
nftban feeds update FIREHOL_LEVEL1

# Show feed statistics
nftban feeds stats
nftban feeds stats --json

# Configure feeds
nftban config feeds UPDATE_INTERVAL=3600
nftban config feeds PROCESSOR=go        # Use Go binary
nftban config feeds PROCESSOR=bash      # Use bash
nftban config feeds MAX_SIZE=100000
```

### Geoban (Country Blocking)

```bash
# Enable/disable geoban
nftban geoban enable
nftban geoban disable

# Block specific countries
nftban geoban block CN RU KP
nftban geoban block IR

# Allow (whitelist) countries
nftban geoban allow US CA GB

# Show blocked countries
nftban geoban list

# Test IP lookup
nftban geoban lookup 1.2.3.4
# Output: 1.2.3.4,United States,US,Mountain View

# Show geoban status
nftban geoban status

# Configure geoban
nftban config geoban MODE=go           # Use Go binary
nftban config geoban MODE=bash         # Use bash
nftban config geoban BLOCKED_COUNTRIES="CN,RU,KP"
```

### GeoIP Service

```bash
# Check GeoIP service
nftban geoip status

# Download GeoIP database
nftban geoip download

# Update GeoIP database
nftban geoip update

# Test lookup
nftban geoip lookup 8.8.8.8
```

### Login Alerts

```bash
# Quick setup (one command - installs service and enables SSH monitoring)
sudo nftban login enable

# Disable login monitoring
sudo nftban login disable

# Show login status
nftban login status

# Enable all monitoring types (ssh, su, sudo)
sudo nftban login enable all

# Enable specific monitoring type
sudo nftban login enable sudo
sudo nftban login enable su

# Disable specific type only
sudo nftban login disable ssh

# Test login alert
nftban login test

# View logs
nftban login logs
```

### Cloudflare Integration

```bash
# Enable Cloudflare mode
nftban cloudflare enable

# Disable Cloudflare mode
nftban cloudflare disable

# Show Cloudflare status
nftban cloudflare status

# Import Cloudflare IP ranges
nftban cloudflare import

# Configure Cloudflare
nftban config cloudflare API_KEY="your-api-key"
nftban config cloudflare ZONE_ID="your-zone-id"
```

---

## 📊 Reporting & Monitoring

### Statistics

```bash
# Show statistics
nftban stats

# Export as JSON
nftban stats --json

# Export as CSV
nftban stats --csv

# Show detailed stats
nftban stats --detailed
```

### Status Reports

```bash
# Overall status
nftban status

# JSON status
nftban status --json

# Module-specific status
nftban status nftables
nftban status fail2ban
nftban status ddos
nftban status feeds
nftban status geoban
```

### Generate Reports

```bash
# Generate full system report
nftban report generate

# Generate specific report
nftban report fhs
nftban report health
nftban report security
nftban report performance

# HTML report
nftban report html

# Email report
nftban report mail admin@example.com

# Schedule automated reports
nftban report schedule daily admin@example.com
nftban report schedule weekly admin@example.com
```

---

## 🔐 Permissions & Security

### Permission Management

```bash
# Check permissions
nftban permissions check

# Fix permissions automatically
nftban permissions fix

# Show permission issues
nftban permissions status
```

### System Services

```bash
# List all NFTBan services
nftban services list

# Start/stop all services
nftban services start
nftban services stop
nftban services restart

# Enable/disable all services
nftban services enable
nftban services disable

# Show service status
nftban services status
```

### System Integration

```bash
# Check system requirements
nftban system check

# Show system info
nftban system info

# Show NFTBan version
nftban version
nftban --version

# Show help
nftban help
nftban help [command]
```

---

## 🔬 Advanced Commands

### Configuration Management

```bash
# Show all configuration
nftban config show

# Show specific module config
nftban config show nftban
nftban config show fail2ban
nftban config show ddos

# Set configuration value
nftban config [module] KEY=VALUE

# Examples:
nftban config nftban DEFAULT_BAN_TIME=3600
nftban config fail2ban MAX_RETRY=5
nftban config ddos SYNFLOOD_RATE=100
nftban config feeds UPDATE_INTERVAL=7200

# Reset config to defaults
nftban config reset [module]
```

### Module Management

```bash
# List all modules
nftban module list

# Enable a module
nftban module enable feeds
nftban module enable ddos
nftban module enable geoban

# Disable a module
nftban module disable feeds

# Show module status
nftban module status
nftban module status feeds
```

### Validation & Testing

```bash
# Validate all configurations
nftban validate all

# Validate specific component
nftban validate nftables
nftban validate fail2ban
nftban validate config

# Run comprehensive checks
nftban check all

# Run specific checks
nftban check firewall
nftban check services
nftban check permissions
```

### Sync & Maintenance

```bash
# Sync all data
nftban sync all

# Sync specific component
nftban sync nftables
nftban sync fail2ban
nftban sync feeds

# Clean old data
nftban cleanup
nftban cleanup --force

# Purge logs older than X days
nftban cleanup logs --days 30
```

---

## 📧 Mail Integration

```bash
# Configure mail settings
nftban config mail SMTP_SERVER="smtp.example.com"
nftban config mail SMTP_PORT=587
nftban config mail FROM_ADDRESS="nftban@example.com"
nftban config mail RECIPIENT="admin@example.com"

# Test mail configuration
nftban mail test

# Send manual email
nftban mail send "Subject" "Body" admin@example.com
```

---

## 🎛️ Interactive Menus

### Main Menu

```bash
# Launch interactive menu
nftban menu

# Main menu with categories:
# 1. Firewall Management
# 2. Module Configuration
# 3. Health & Diagnostics
# 4. Reports & Statistics
# 5. System Settings
# 6. Exit
```

### Panel Dashboard

```bash
# Launch dashboard (TUI)
nftban panel

# Real-time dashboard showing:
# - Active blocks
# - Ban rate
# - Module status
# - System health
# - Recent logs
```

---

## 🚀 Quick Command Examples

### New Installation

```bash
# Complete setup (interactive)
sudo nftban setup

# Silent install with profile
sudo nftban setup --mode gui --profile advanced --auto-confirm

# Enable everything
sudo nftban profile apply enterprise
```

### Daily Operations

```bash
# Morning check
nftban health summary && nftban stats

# Block suspicious IP
nftban ban 1.2.3.4 --reason "Bruteforce attempt"

# Check specific IP
nftban search 1.2.3.4

# Update threat feeds
nftban feeds update

# View statistics
nftban stats
```

### Troubleshooting

```bash
# Full health check with auto-heal
sudo nftban health check --auto-heal

# Check FHS compliance
nftban fhs status

# Validate everything
nftban validate all

# Generate diagnostic report
nftban report generate
```

### Switching Modes

```bash
# Enable GUI mode
sudo nftban gui enable

# Disable GUI mode (keep firewall)
sudo nftban gui disable

# Check current mode
nftban gui status
```

---

## 📚 Command Aliases

Many commands have aliases for convenience:

```bash
# Health checks
nftban health check    = nftban check
nftban health fix      = nftban health enforce
nftban fhs status      = nftban fhs check

# Firewall
nftban firewall show   = nftban firewall status
nftban nftables reload = nftban nftables restart

# Lists
nftban list           = nftban ban list
nftban whitelist list = nftban whitelist show
```

---

## 🎓 Learning Path

**For beginners:**
1. `nftban setup` - Interactive setup
2. `nftban profile select` - Choose security profile
3. `nftban health summary` - Check everything is OK
4. `nftban stats` - View statistics

**For intermediate users:**
5. `nftban feeds enable [FEED]` - Add threat feeds
6. `nftban geoban block [COUNTRY]` - Block countries
7. `nftban ddos enable` - Enable DDoS protection
8. `nftban gui enable` - Enable web GUI

**For advanced users:**
9. `nftban config [MODULE]` - Fine-tune settings
10. `nftban health check --auto-heal` - Automated healing
11. `nftban report schedule` - Automated reports
12. `nftban panel` - Real-time dashboard

---

## 💡 Tips & Tricks

### Always Whitelist Your IPs First!

```bash
# BEFORE doing anything else:
nftban whitelist add YOUR.IP.ADDRESS --comment "Admin access"
```

### Use JSON Output for Automation

```bash
# Get JSON data
nftban stats --json > /tmp/stats.json
nftban list --json | jq '.bans[] | select(.reason == "fail2ban")'
```

### Schedule Regular Health Checks

```bash
# Add to crontab
0 3 * * * /usr/sbin/nftban health check --auto-heal --quiet
```

### Monitor Logs in Real-Time

```bash
# Follow main log
tail -f /var/log/nftban/nftban.log

# Follow specific module
tail -f /var/log/nftban/fail2ban.log
tail -f /var/log/nftban/portscan.log
```

---

## ⚙️ Environment Variables

```bash
# Override default paths
export NFTBAN_CONF_DIR=/etc/nftban
export NFTBAN_LIB_DIR=/usr/lib/nftban
export NFTBAN_LOG_DIR=/var/log/nftban
export NFTBAN_DATA_DIR=/var/lib/nftban

# Set log level
export NFTBAN_LOG_LEVEL=DEBUG   # DEBUG, INFO, WARN, ERROR

# Force specific output format
export NFTBAN_OUTPUT_FORMAT=json
```

---

## 🔬 Debug & Troubleshooting

### Debug Command

```bash
# Show debug status
nftban debug status

# Enable debug trace (logs START/END for each script)
nftban debug enable
nftban debug enable trace      # Same as above
nftban debug enable verbose    # Set log level to DEBUG
nftban debug enable all        # Enable both

# Disable debug trace
nftban debug disable
nftban debug disable verbose   # Reset log level to INFO

# View trace log
nftban debug trace recent      # Last 30 entries
nftban debug trace recent 50   # Last 50 entries
nftban debug trace orphans     # Find stuck scripts (START without END)
nftban debug trace orphans 10  # Orphans older than 10 minutes
nftban debug trace stats       # Trace statistics
nftban debug trace clear       # Rotate trace log (keep 7 days)
nftban debug trace clear 14    # Keep 14 days

# View log files
nftban debug logs main         # Main log (last 50 lines)
nftban debug logs main 100     # Last 100 lines
nftban debug logs trace        # Trace log
nftban debug logs login        # Login monitor log
nftban debug logs bans         # Bans log
nftban debug logs all          # List all log files with sizes

# Debug dump
nftban debug dump config       # Configuration settings
nftban debug dump env          # NFTBAN_ environment variables
nftban debug dump services     # NFTBan systemd services
nftban debug dump nft          # nftables sets
nftban debug dump all          # Everything
```

### Smoke Test (CLI Health Check)

```bash
# Run full smoke test (tests all major commands)
nftban smoke run

# Quick test (core commands only - faster)
nftban smoke quick

# Just check for stuck scripts
nftban smoke check
nftban smoke check 10          # Orphans older than 10 minutes

# Show trace statistics
nftban smoke stats
```

### How Debug Trace Works

When enabled (`nftban debug enable`), each script logs:
1. **START** entry when script begins (with unique trace ID)
2. **END** entry when script completes (with same trace ID)

If a script crashes or hangs, it has START without END = **orphan trace**.

```bash
# Example trace log entries:
[2025-12-04 11:42:34] [START] [login_alert-20251204_114234-12345] login_alert::main
[2025-12-04 11:42:47] [END]   [login_alert-20251204_114234-12345] login_alert status=OK duration=13s
```

### Troubleshooting Workflows

**Command not working:**
```bash
nftban debug enable
nftban <problematic-command>
nftban debug trace recent
nftban debug logs main 50
nftban debug disable
```

**Script hanging:**
```bash
nftban debug enable
nftban <hanging-command>    # Ctrl+C to stop
nftban debug trace orphans  # Shows which script is stuck
```

**System health check:**
```bash
nftban smoke quick          # Quick test
nftban smoke run            # Full test
```

### Debug Configuration

In `/etc/nftban/nftban.conf`:
```bash
NFTBAN_DEBUG_TRACE="false"                        # Enable: true/false
NFTBAN_DEBUG_TRACE_LOG="/var/log/nftban/debug_trace.log"
NFTBAN_LOG_LEVEL="INFO"                           # DEBUG, INFO, WARN, ERROR
```

---

**Remember:** ALL configuration can be done via CLI commands!

**No manual file editing required - NFTBan automates everything!**

**Next Steps:**
- 🔹 [Security Architecture](Security-Architecture) - FHS + Polkit
- 🔹 [Go Build Requirements](Go-Build-Requirements) - GUI components
- 🔹 [Troubleshooting](Troubleshooting) - Common issues
- 🔹 [Return to Home](Home)
