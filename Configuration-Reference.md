# NFTBan Configuration Reference

**Complete reference for the central configuration file**

**Version:** 1.0.0 | **Date:** December 2025

---

## 🎯 Overview

NFTBan uses a **central configuration file** that all scripts source for consistency. This ensures:
- All paths are consistent across all modules
- No hardcoded values in scripts
- Easy configuration management
- Distro-agnostic operation

**Main Config File:** `/etc/nftban/nftban.conf`

---

## 📋 Configuration Sections

### System Information

```bash
# =============================================================================
# SYSTEM INFORMATION
# =============================================================================
NFTBAN_VERSION="1.0.0"
NFTBAN_CONFIG_VERSION="2"
```

| Variable | Default | Description |
|----------|---------|-------------|
| `NFTBAN_VERSION` | "1.0.0" | NFTBan version (read-only) |
| `NFTBAN_CONFIG_VERSION` | "2" | Config format version |

---

### Metrics Backend

```bash
# =============================================================================
# METRICS BACKEND
# =============================================================================
NFTBAN_METRICS_BACKEND="prometheus"
NFTBAN_METRICS_ENABLED="false"
```

| Variable | Default | Options | Description |
|----------|---------|---------|-------------|
| `NFTBAN_METRICS_BACKEND` | "prometheus" | prometheus, victoriametrics | Metrics collection backend |
| `NFTBAN_METRICS_ENABLED` | "false" | true, false | Enable metrics collection |

**Supported Backends:**

| Backend | Default Port | Description |
|---------|--------------|-------------|
| Prometheus | 9090 | Industry standard, wide ecosystem support |
| VictoriaMetrics | 8428 | High performance, better compression |

**VictoriaMetrics Benefits:**
- 10x compression vs Prometheus
- 20x faster queries
- 12-month retention default
- Prometheus-compatible API

**Backend Conflict Detection:**

NFTBan automatically detects and prevents running both backends simultaneously:

```bash
# Check current metrics status
nftban metrics status

# Example output showing both installed (conflict)
# ⚠️  WARNING: Both Prometheus and VictoriaMetrics are installed!
#    Prometheus:       installed (stopped)
#    VictoriaMetrics:  installed (running)
#    Current backend:  victoriametrics
```

**Switching Backends:**

```bash
# Switch from Prometheus to VictoriaMetrics
nftban metrics backend victoriametrics

# Switch from VictoriaMetrics to Prometheus
nftban metrics backend prometheus

# The CLI will:
# 1. Stop the currently running backend
# 2. Disable its systemd service
# 3. Enable and start the new backend
# 4. Update configuration
```

**Status Display (`nftban status`):**

```
Metrics Database: ✅ Prometheus (running)
Metrics Database: ✅ VictoriaMetrics (running)
Metrics Database: ⚠️  CONFLICT (both running!)
Metrics Database: ⚪ Not installed
```

---

### GeoIP Configuration

```bash
# =============================================================================
# GEOIP CONFIGURATION
# =============================================================================
NFTBAN_GEOIP_ENABLED="false"
#NFTBAN_GEOIP_LICENSE_KEY=""
```

| Variable | Default | Description |
|----------|---------|-------------|
| `NFTBAN_GEOIP_ENABLED` | "false" | Enable GeoIP blocking |
| `NFTBAN_GEOIP_LICENSE_KEY` | "" | MaxMind license key (required for updates) |

**Get License Key:** https://www.maxmind.com/en/geolite2/signup

---

### Threat Feeds

```bash
# =============================================================================
# THREAT FEEDS
# =============================================================================
NFTBAN_FEEDS_ENABLED="false"
NFTBAN_FEEDS_AUTO_UPDATE="true"
```

| Variable | Default | Description |
|----------|---------|-------------|
| `NFTBAN_FEEDS_ENABLED` | "false" | Enable threat intelligence feeds |
| `NFTBAN_FEEDS_AUTO_UPDATE` | "true" | Automatic feed updates via timer |

**Available Feeds:**
- FireHOL Level 1-3
- Emerging Threats
- Spamhaus DROP/EDROP
- DShield
- And more...

---

### Suricata IDS Integration

```bash
# =============================================================================
# SURICATA IDS INTEGRATION
# =============================================================================
NFTBAN_SURICATA_ENABLED="true"
NFTBAN_SURICATA_EVE_LOG="/var/log/nftban/suricata/eve-alerts.json"
NFTBAN_SURICATA_LOG_DIR="/var/log/nftban/suricata"
NFTBAN_SURICATA_BAN_THRESHOLD="100"
NFTBAN_SURICATA_SCORE_DECAY="3600"
NFTBAN_SURICATA_CLOUDFLARE_WHITELIST="false"
```

| Variable | Default | Description |
|----------|---------|-------------|
| `NFTBAN_SURICATA_ENABLED` | "true" | Enable Suricata IDS integration |
| `NFTBAN_SURICATA_EVE_LOG` | "/var/log/nftban/suricata/eve-alerts.json" | Alert-only EVE output (daemon reads this) |
| `NFTBAN_SURICATA_LOG_DIR` | "/var/log/nftban/suricata" | Suricata log directory |
| `NFTBAN_SURICATA_BAN_THRESHOLD` | "100" | IP score threshold for auto-ban |
| `NFTBAN_SURICATA_SCORE_DECAY` | "3600" | Score decay time (seconds) |
| `NFTBAN_SURICATA_CLOUDFLARE_WHITELIST` | "false" | Auto-whitelist Cloudflare IPs |

**Note:** Suricata uses a dual-output model:
- `eve-alerts.json` - Alert-only output for daemon (low I/O, always enabled)
- `eve-audit.json` - Optional admin/forensic log (disabled by default)
- `eve-stats.json` - Optional stats/flow log for capacity planning (disabled by default)

---

### Web GUI

```bash
# =============================================================================
# WEB GUI
# =============================================================================
NFTBAN_GUI_ENABLED="false"
NFTBAN_GUI_ADDR="127.0.0.1:3940"
```

| Variable | Default | Description |
|----------|---------|-------------|
| `NFTBAN_GUI_ENABLED` | "false" | Enable web GUI |
| `NFTBAN_GUI_ADDR` | "127.0.0.1:3940" | GUI listen address:port |

**GUI Commands:**
```bash
nftban gui enable   # Enable and start GUI
nftban gui disable  # Disable GUI
nftban gui status   # Check GUI status
```

---

### Security Features

```bash
# =============================================================================
# SECURITY FEATURES
# =============================================================================
NFTBAN_PORTSCAN_ENABLED="false"
NFTBAN_DDOS_ENABLED="false"
NFTBAN_LOGIN_MONITOR_ENABLED="false"
```

| Variable | Default | Description |
|----------|---------|-------------|
| `NFTBAN_PORTSCAN_ENABLED` | "false" | Enable port scan detection |
| `NFTBAN_DDOS_ENABLED` | "false" | Enable DDoS protection |
| `NFTBAN_LOGIN_MONITOR_ENABLED` | "false" | Enable login monitoring module |

**Enable via CLI:**
```bash
nftban portscan enable
nftban ddos enable
nftban login enable
```

---

### Logging

```bash
# =============================================================================
# LOGGING
# =============================================================================
NFTBAN_LOG_LEVEL="INFO"
NFTBAN_COLOR_OUTPUT="true"
```

| Variable | Default | Options | Description |
|----------|---------|---------|-------------|
| `NFTBAN_LOG_LEVEL` | "INFO" | DEBUG, INFO, WARN, ERROR | Log verbosity level |
| `NFTBAN_COLOR_OUTPUT` | "true" | true, false | Enable colored CLI output |

---

### Debug Trace

```bash
# =============================================================================
# DEBUG TRACE
# =============================================================================
NFTBAN_DEBUG_TRACE="false"
NFTBAN_DEBUG_TRACE_LOG="/var/log/nftban/debug_trace.log"
```

| Variable | Default | Description |
|----------|---------|-------------|
| `NFTBAN_DEBUG_TRACE` | "false" | Enable debug trace for troubleshooting |
| `NFTBAN_DEBUG_TRACE_LOG` | "/var/log/nftban/debug_trace.log" | Debug trace log file |

**How Debug Trace Works:**
- Each script logs START/END with unique trace ID
- If START exists without END = script crashed/stuck
- Use `nftban debug trace orphans` to find stuck scripts

**Commands:**
```bash
nftban debug enable          # Enable trace
nftban debug disable         # Disable trace
nftban debug trace orphans   # Find stuck scripts
nftban smoke run             # Run smoke test
```

---

### Canonical Paths (DO NOT MODIFY)

```bash
# =============================================================================
# PATHS (DO NOT MODIFY UNLESS YOU KNOW WHAT YOU'RE DOING)
# =============================================================================

# Binary paths
NFTBAN_BIN="/usr/bin/nftban"
NFTBAN_CORE_BIN="/usr/lib/nftban/bin/nftban-core"
NFTBAN_UI_BIN="/usr/sbin/nftban-ui"
NFTBAN_AUTH_BIN="/usr/libexec/nftban-ui-auth"

# Directory paths
NFTBAN_LIB_DIR="/usr/lib/nftban"
NFTBAN_CONFIG_DIR="/etc/nftban"
NFTBAN_DATA_DIR="/var/lib/nftban"
NFTBAN_LOG_DIR="/var/log/nftban"
NFTBAN_CACHE_DIR="/var/cache/nftban"
NFTBAN_RUN_DIR="/run/nftban"
NFTBAN_DISTRO_CONF_DIR="/etc/nftban/distros"
```

| Variable | Default | Description |
|----------|---------|-------------|
| `NFTBAN_BIN` | "/usr/bin/nftban" | Main CLI binary |
| `NFTBAN_CORE_BIN` | "/usr/lib/nftban/bin/nftban-core" | Go core binary |
| `NFTBAN_UI_BIN` | "/usr/sbin/nftban-ui" | Web GUI binary |
| `NFTBAN_AUTH_BIN` | "/usr/libexec/nftban-ui-auth" | Auth helper binary |
| `NFTBAN_LIB_DIR` | "/usr/lib/nftban" | Library directory |
| `NFTBAN_CONFIG_DIR` | "/etc/nftban" | Configuration directory |
| `NFTBAN_DATA_DIR` | "/var/lib/nftban" | Data directory |
| `NFTBAN_LOG_DIR` | "/var/log/nftban" | Log directory |
| `NFTBAN_CACHE_DIR` | "/var/cache/nftban" | Cache directory |
| `NFTBAN_RUN_DIR` | "/run/nftban" | Runtime directory |
| `NFTBAN_DISTRO_CONF_DIR` | "/etc/nftban/distros" | Distro configs |

**Warning:** These paths follow FHS standard. Only modify if you have a specific requirement.

---

## 📁 Module Configuration Files

Module-specific configuration is stored in `/etc/nftban/conf.d/` with organized subdirectories:

```
/etc/nftban/conf.d/
├── banner.conf               # Banner customization
├── mail.conf                 # Email alert configuration
├── ddos/                     # DDoS protection configs
│   ├── main.conf             # Main DDoS settings
│   ├── classic.conf          # Classic nftables mode
│   └── suricata.conf         # Suricata IDS mode
├── portscan/                 # Port scan detection configs
│   ├── main.conf             # Main portscan settings
│   ├── classic.conf          # Classic nftables mode
│   └── suricata.conf         # Suricata IDS mode
├── login/                    # Login monitoring configs
│   ├── main.conf             # Main login settings
│   ├── services.conf         # Per-service configuration
│   ├── classic.conf          # Classic mode
│   └── suricata.conf         # Suricata mode
└── panels/                   # Control panel configs
    └── directadmin/          # DirectAdmin panel
        └── main.conf         # Panel configuration
```

### DDoS Protection (`/etc/nftban/conf.d/ddos/`)

**Main Config** (`main.conf`):
```bash
# DDoS protection master settings
DDOS_ENABLED="true"
DDOS_MODE="auto"  # auto, classic, suricata, hybrid
```

**Classic Mode** (`classic.conf`):
```bash
# nftables-based DDoS protection
DDOS_SYN_LIMIT="100/second"
DDOS_ICMP_LIMIT="10/second"
DDOS_CONNECTION_LIMIT="100"
```

### Port Scan Detection (`/etc/nftban/conf.d/portscan/`)

**Main Config** (`main.conf`):
```bash
# Port scan detection settings
PORTSCAN_ENABLED="true"
PORTSCAN_MODE="auto"  # auto, classic, suricata, hybrid
```

**Classic Mode** (`classic.conf`):
```bash
# nftables-based port scan detection
PORTSCAN_THRESHOLD="20"
PORTSCAN_BAN_TIME="7200"
PORTSCAN_WHITELIST=""
```

### Login Monitoring (`/etc/nftban/conf.d/login/`)

**Main Config** (`main.conf`):
```bash
# Login monitoring master settings
LOGIN_ENABLED="true"
LOGIN_MODE="auto"  # auto, classic, suricata
```

**Services Config** (`services.conf`):
```bash
# Per-service login monitoring (SSH, FTP, IMAP, etc.)
LOGIN_SERVICE_SSH_ENABLED="true"
LOGIN_SERVICE_SSH_FAIL_THRESHOLD="5"
LOGIN_SERVICE_SSH_FAIL_WINDOW="300"

LOGIN_SERVICE_DIRECTADMIN_ENABLED="true"
LOGIN_SERVICE_DIRECTADMIN_LOG="/var/log/directadmin/login.log"
```

### Control Panels (`/etc/nftban/conf.d/panels/`)

**DirectAdmin** (`directadmin/main.conf`):
```bash
# DirectAdmin panel configuration
NFTBAN_DIRECTADMIN_PATH="/usr/local/directadmin"
NFTBAN_DIRECTADMIN_PANEL_PORT="2222"

# Firewall ports
NFTBAN_DIRECTADMIN_TCP_IN="20,21,22,25,53,80,110,143,443,465,587,993,995,2222,35000-35999"
NFTBAN_DIRECTADMIN_TCP_OUT="20,21,22,25,53,80,110,113,143,443,465,587,993,995,2222"

# CloudFlare integration (required for licensing)
NFTBAN_DIRECTADMIN_AUTO_CLOUDFLARE="ASK"
```

**Future Panels:**
```
panels/cpanel/main.conf       # cPanel configuration
panels/plesk/main.conf        # Plesk configuration
panels/ispconfig/main.conf    # ISPConfig configuration
```

### Feeds (`/etc/nftban/conf.d/feeds.conf`)

```bash
# Threat feed settings
FEEDS_UPDATE_INTERVAL="3600"
FEEDS_MAX_SIZE="100000"
FEEDS_TIMEOUT="300"

# Enabled feeds (comma-separated)
ENABLED_FEEDS="FIREHOL_LEVEL1"
```

---

## 🔧 Usage in Scripts

Scripts should source the central config and use variables:

```bash
#!/usr/bin/env bash

# Source central configuration
if [[ -f "/etc/nftban/nftban.conf" ]]; then
    source "/etc/nftban/nftban.conf"
fi

# Use variables instead of hardcoded paths
log_file="${NFTBAN_LOG_DIR}/mymodule.log"
data_dir="${NFTBAN_DATA_DIR}/mydata"

# Check if feature is enabled
if [[ "${NFTBAN_LOGIN_MONITOR_ENABLED}" == "true" ]]; then
    # Do something
fi
```

---

## 🔐 Double-Source Guard

The config file includes a guard to prevent issues when sourced multiple times:

```bash
# Prevent double-sourcing (for bash scripts)
[[ -n "${_NFTBAN_CONF_LOADED:-}" ]] && return 0 2>/dev/null || true
_NFTBAN_CONF_LOADED=1
```

This prevents "readonly variable" errors when multiple scripts source the config.

---

## 🌐 Distro Configuration

Distro-specific settings are loaded from `/etc/nftban/distros/`:

```bash
# Example: /etc/nftban/distros/fedora.conf
PKG_NFTABLES="nftables"
PKG_SURICATA="suricata"
SVC_NFTABLES="nftables"
SVC_SURICATA="suricata"
```

The installer auto-detects the distribution and loads appropriate settings.

---

## ✅ Validation

Validate configuration:

```bash
# Validate config syntax
nftban validate

# Check configuration values
nftban check

# Show current config
nftban config show

# Debug dump of config
nftban debug dump config
```

---

## 📚 Related Documentation

- **[FHS Compliance](FHS-Compliance)** - Directory structure
- **[Groups and Permissions](Groups-and-Permissions)** - Security model
- **[CLI Commands Reference](CLI-Commands-Reference)** - All commands
- **[Debug & Troubleshooting](CLI-Commands-Reference#-debug--troubleshooting)** - Debug tools

---

## 🔍 Quick Reference

| Setting | Enable Command | Config Variable |
|---------|----------------|-----------------|
| Debug Trace | `nftban debug enable` | `NFTBAN_DEBUG_TRACE` |
| Login Monitor | `nftban login enable` | `NFTBAN_LOGIN_MONITOR_ENABLED` |
| Port Scan | `nftban portscan enable` | `NFTBAN_PORTSCAN_ENABLED` |
| DDoS | `nftban ddos enable` | `NFTBAN_DDOS_ENABLED` |
| Feeds | `nftban feeds enable` | `NFTBAN_FEEDS_ENABLED` |
| GeoIP | `nftban geoip enable` | `NFTBAN_GEOIP_ENABLED` |
| GUI | `nftban gui enable` | `NFTBAN_GUI_ENABLED` |
| Metrics | `nftban metrics enable` | `NFTBAN_METRICS_ENABLED` |

---

**Summary:**

- Central config: `/etc/nftban/nftban.conf`
- Module configs: `/etc/nftban/conf.d/*.conf`
- Distro configs: `/etc/nftban/distros/*.conf`
- All paths centrally defined - no hardcoding in scripts
- Double-source guard prevents errors
- Use CLI commands to enable/disable features
