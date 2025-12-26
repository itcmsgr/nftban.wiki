# Mode 1: CLI-Only Installation

**Lightweight NFTBan installation for low resource servers**

**Version:** 1.0.0 | **Date:** December 2025

---

## 🎯 What This Mode Includes

✅ **Core Protection:**
- **nftban-core** binary (ban, unban, geoip, feeds operations)
- NFTables firewall with nftban table
- Login monitoring module (detects failed SSH, brute force attempts)
- Login alerts via email
- Portscan detection and automatic banning
- DDoS protection rules
- Threat feed blocking
- Geographic blocking (GeoBan)

✅ **Management:**
- Complete CLI (`nftban` command)
- 50+ CLI commands available
- JSON export capability
- Debug trace and smoke testing
- Security profiles for automated setup

❌ **NOT Included:**
- Web GUI (nftban-ui)
- Prometheus metrics
- Suricata IDS integration
- Grafana dashboards

---

## 📋 Prerequisites

### System Requirements
- **OS:** RHEL/Rocky/AlmaLinux 8+, Fedora 38+, Debian 11+, Ubuntu 22.04+
- **RAM:** 512MB minimum, 1GB recommended
- **Disk:** 100MB free space
- **CPU:** Any x86_64 processor
- **Root access**

### ⚠️ Important: Firewall Conflicts
NFTBan uses nftables and **cannot coexist** with other firewall systems. Before installing:
- **Disable firewalld** if running (RHEL/CentOS/Fedora)
- **Disable iptables service** if running
- **Disable ufw** if running (Ubuntu/Debian)

👉 **[See Firewall Conflict Detection Guide](Firewall-Conflict-Detection)** for automatic detection and migration instructions.

### Network Requirements
- Outbound HTTPS (443) for feed updates
- SSH access for management
- SMTP for email alerts (optional)

### Package Dependencies

See **[Installation Prerequisites](Installation-Prerequisites)** for complete list.

**Core packages needed:**
- nftables, curl, jq, bash, systemd

---

## 🚀 Installation Steps

### Step 1: Download and Run Installer

```bash
# Clone the repository
git clone https://github.com/itcmsgr/nftban.git /root/nftban-dev

# Run the installer
cd /root/nftban-dev
sudo ./install.sh
```

### Step 2: Run Initial Setup

```bash
# Interactive setup wizard
nftban setup

# Or specify CLI-only mode directly
nftban setup --mode cli
```

**What the installer does:**
1. ✅ Installs required packages (nftables, curl, jq)
2. ✅ Creates nftban user, group, and directories
3. ✅ Installs NFTBan CLI scripts
4. ✅ Configures nftables with nftban table
5. ✅ Sets up systemd services and timers
6. ✅ Configures proper FHS-compliant permissions

### Step 3: Apply Security Profile

```bash
# List available profiles
nftban profile list

# Apply a profile (recommended for new installs)
nftban profile apply standard
```

**Available Profiles:**
- `basic` - Simple home/personal server
- `standard` - Small business server
- `advanced` - Production with DDoS protection
- `enterprise` - Full protection (all modules enabled)

### Step 4: Configure Email Alerts (Optional)

```bash
# Edit login alert configuration
vi /etc/nftban/conf.d/login_monitor.conf

# Set your email
LOGIN_ALERT_EMAIL="your-email@example.com"
LOGIN_ALERT_ENABLED="true"

# Enable login monitoring
nftban login enable
```

### Step 5: Enable Threat Feeds (Optional)

```bash
# List available feeds
nftban feeds list

# Enable feeds
nftban feeds enable

# Update feeds
nftban feeds update
```

### Step 6: Configure GeoBan (Optional)

```bash
# Block specific countries
nftban geoban block CN RU KP

# Check status
nftban geoban status
```

---

## ✅ Verify Installation

### Check System Status

```bash
# Show overall status
nftban status

# Run health check
nftban health summary

# Check services
nftban services
```

### Run Smoke Test

```bash
# Quick test (core commands)
nftban smoke quick

# Full test (all commands)
nftban smoke run
```

### Verify NFTables Rules

```bash
# Show nftban table
nft list table inet nftban

# Show all sets
nft list sets inet nftban

# Check firewall status
nftban firewall status
```

---

## 📁 Directory Structure

```
/usr/bin/nftban                 # Main CLI command

/etc/nftban/                    # Configuration (root:nftban 750)
├── nftban.conf                 # Central configuration
├── conf.d/                     # Module configurations
│   ├── login_monitor.conf      # Login monitoring settings
│   ├── feeds.conf              # Threat feed settings
│   ├── geoban.conf             # Geographic blocking
│   ├── portscan.conf           # Port scan detection
│   └── ddos.conf               # DDoS protection
├── whitelist.d/                # Whitelist files
├── blacklist.d/                # Blacklist files
└── distros/                    # Distro-specific configs

/usr/lib/nftban/                # Application libraries (root:root 755)
├── cli/                        # CLI command handlers
├── core/                       # Core modules
├── helpers/                    # Helper scripts
└── tests/                      # Test suites

/var/lib/nftban/                # Runtime data (nftban:nftban 750)
├── geoip/                      # GeoIP databases
├── reports/                    # Generated reports
├── metrics/                    # Statistics
└── exports/                    # User exports (JSON, CSV)

/var/log/nftban/                # Log files (nftban:nftban 750)
├── nftban.log                  # Main log
├── login-monitor.log           # Login monitoring events
├── bans.log                    # Ban/unban actions
├── portscan.log                # Portscan detections
└── debug_trace.log             # Debug trace (when enabled)
```

👉 **[Full FHS Compliance Details](FHS-Compliance)**

---

## 🔧 Configuration

### Central Configuration: `/etc/nftban/nftban.conf`

```bash
# Core settings
NFTBAN_VERSION="1.0.0"
NFTBAN_LOG_LEVEL="INFO"
NFTBAN_COLOR_OUTPUT="true"

# Feature toggles
NFTBAN_LOGIN_MONITOR_ENABLED="false"
NFTBAN_FEEDS_ENABLED="false"
NFTBAN_GEOIP_ENABLED="false"
NFTBAN_PORTSCAN_ENABLED="false"
NFTBAN_DDOS_ENABLED="false"

# Debug trace (for troubleshooting)
NFTBAN_DEBUG_TRACE="false"

# Paths (DO NOT MODIFY)
NFTBAN_BIN="/usr/bin/nftban"
NFTBAN_LIB_DIR="/usr/lib/nftban"
NFTBAN_CONFIG_DIR="/etc/nftban"
NFTBAN_DATA_DIR="/var/lib/nftban"
NFTBAN_LOG_DIR="/var/log/nftban"
```

👉 **[Full Configuration Reference](Configuration-Reference)**

### Login Monitoring: `/etc/nftban/conf.d/login_monitor.conf`

NFTBan includes a built-in log monitoring module that analyzes authentication logs to detect suspicious patterns:

```bash
# Enable login monitoring
LOGIN_MONITOR_ENABLED="true"

# Detection thresholds
LOGIN_MONITOR_MAX_FAILURES="5"      # Failures before ban
LOGIN_MONITOR_BAN_TIME="3600"       # Ban time (seconds)
LOGIN_MONITOR_SCAN_INTERVAL="60"    # Check interval (seconds)

# Email alerts
LOGIN_ALERT_ENABLED="true"
LOGIN_ALERT_EMAIL="admin@example.com"
```

**What Login Monitor Detects:**
- Failed SSH authentication attempts
- Brute force patterns
- Service authentication failures
- Suspicious login behavior

### Threat Feeds: `/etc/nftban/conf.d/feeds.conf`

```bash
FEEDS_UPDATE_INTERVAL="3600"    # 1 hour
FEEDS_MAX_SIZE="100000"
ENABLED_FEEDS="FIREHOL_LEVEL1,EMERGING_THREATS"
```

### Port Scan Detection: `/etc/nftban/conf.d/portscan.conf`

```bash
PORTSCAN_THRESHOLD="20"         # Ports before ban
PORTSCAN_BAN_TIME="7200"        # 2 hours
```

---

## 🛠️ Common Operations

### Ban Management

```bash
# Ban an IP
nftban ban 1.2.3.4
nftban ban 1.2.3.4 --reason "Suspicious activity" --timeout 3600

# Permanent ban
nftban ban 1.2.3.4 --permanent

# Unban an IP
nftban unban 1.2.3.4

# List all bans
nftban list

# Export to JSON
nftban list --json > bans.json
```

### Whitelist Management

```bash
# Add to whitelist
nftban whitelist add 10.0.0.1
nftban whitelist add 10.0.0.0/24

# Remove from whitelist
nftban whitelist remove 10.0.0.1

# List whitelist
nftban whitelist list
```

### Module Control

```bash
# Login monitoring
nftban login status
nftban login enable
nftban login disable
nftban login test

# Port scan detection
nftban portscan status
nftban portscan enable
nftban portscan disable

# DDoS protection
nftban ddos status
nftban ddos enable
nftban ddos disable

# Threat feeds
nftban feeds status
nftban feeds list
nftban feeds enable
nftban feeds update

# Geographic blocking
nftban geoban list
nftban geoban block CN RU
nftban geoban status
```

### Statistics

```bash
# Show statistics
nftban stats
nftban stats dashboard

# Export statistics
nftban stats --json
```

---

## 🔬 Debug & Troubleshooting

### Enable Debug Trace

```bash
# Enable debug trace
nftban debug enable

# Run smoke test
nftban smoke run

# Check for stuck scripts
nftban debug trace orphans

# View recent trace
nftban debug trace recent 50

# Disable when done
nftban debug disable
```

### View Logs

```bash
# View main log
nftban debug logs main 100

# View login monitor log
nftban debug logs login 50

# List all logs
nftban debug logs all
```

### Common Issues

**Service Won't Start:**
```bash
systemctl status nftban
journalctl -u nftban -n 50
nftban check
```

**Feeds Not Updating:**
```bash
systemctl status nftban-feeds.timer
nftban feeds update
tail -f /var/log/nftban/feeds.log
```

**Not Blocking IPs:**
```bash
nft list table inet nftban
nftban firewall check
nftban ban 1.2.3.4 --test
```

---

## 📊 Monitoring (CLI-Only Mode)

Since Prometheus is not available in CLI-only mode, monitoring is done via:

### 1. CLI Commands

```bash
# Real-time status
watch -n 5 'nftban stats'

# Recent activity
nftban stats recent
```

### 2. Log Files

```bash
# Monitor main log
tail -f /var/log/nftban/nftban.log

# Monitor login events
tail -f /var/log/nftban/login-monitor.log

# Monitor bans
tail -f /var/log/nftban/bans.log
```

### 3. Email Alerts

```bash
# Enable login alerts
nftban login enable
vi /etc/nftban/conf.d/login_monitor.conf
# Set LOGIN_ALERT_EMAIL and LOGIN_ALERT_ENABLED
```

---

## 🔐 Security Best Practices

### 1. Whitelist Your IPs First

```bash
# ALWAYS whitelist your management IPs before enabling protection
nftban whitelist add YOUR.IP.ADDRESS
nftban whitelist add YOUR.OFFICE.SUBNET/24
```

### 2. Apply Security Profile

```bash
# Use profiles for consistent configuration
nftban profile apply standard
```

### 3. Enable Login Monitoring

```bash
nftban login enable
```

### 4. Start with Conservative Settings

```bash
# Review and test before production
nftban check
nftban smoke quick
```

---

## 🔄 Upgrading to Mode 2

If you later want the web GUI, Prometheus metrics, and Suricata IDS:

```bash
# Enable GUI mode
nftban gui enable
```

This will:
- ✅ Keep all existing configuration (including nftban-core)
- ✅ Install nftban-ui binary (Web GUI)
- ✅ Enable Prometheus metrics
- ✅ Start web GUI on port 3940
- ✅ Enable Suricata IDS integration (if available)

---

## 📚 Additional Resources

- **[CLI Commands Reference](CLI-Commands-Reference)** - Complete command list
- **[Configuration Reference](Configuration-Reference)** - All config options
- **[FHS Compliance](FHS-Compliance)** - Directory structure
- **[Groups and Permissions](Groups-and-Permissions)** - Security model
- **[Debug & Troubleshooting](CLI-Commands-Reference#-debug--troubleshooting)** - Debug tools

---

**Installation complete!** Your server is now protected with NFTBan CLI-only mode.

**Next Steps:**
- 🔹 Apply a security profile: `nftban profile apply standard`
- 🔹 Whitelist your IPs: `nftban whitelist add YOUR.IP`
- 🔹 Enable login monitoring: `nftban login enable`
- 🔹 Enable threat feeds: `nftban feeds enable`
- 🔹 Run smoke test: `nftban smoke quick`
