# NFTBan CLI Commands Reference

**Complete command reference for NFTBan v1.0.0**

---

## Quick Navigation

- [Installation & Setup](#installation--setup)
- [GUI & Prometheus](#gui--prometheus)
- [Health & Diagnostics](#health--diagnostics)
- [Firewall Management](#firewall-management)
- [Module Configuration](#module-configuration)
- [Reporting & Monitoring](#reporting--monitoring)
- [Debug & Troubleshooting](#debug--troubleshooting)
- [Developer Guide](#developer-guide)

---

## Installation & Setup

### Initial Setup

```bash
# Install NFTBan CLI-only mode
nftban setup --mode cli

# Install NFTBan with GUI + Prometheus
nftban setup --mode gui

# Interactive setup wizard
nftban setup
```

### Security Profiles

```bash
# List available profiles
nftban profile list
# Profiles: basic, standard, advanced, enterprise

# Apply profile directly
nftban profile apply basic
nftban profile apply advanced

# Show current profile
nftban profile show
```

---

## GUI & Prometheus

### Enable/Disable GUI Mode

```bash
# Enable GUI + Prometheus + Go binaries
sudo nftban gui enable

# Disable GUI mode (keep firewall running)
sudo nftban gui disable

# Check GUI status
nftban gui status
```

### GUI Configuration

```bash
# Change GUI port
nftban config gui PORT=19443

# Enable/disable TLS
nftban config gui TLS_ENABLED=true
```

---

## Health & Diagnostics

### System Health Check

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

### FHS Compliance

```bash
# Check FHS compliance
nftban fhs status

# Show one-line summary
nftban fhs summary

# Auto-fix FHS issues
nftban health fix all
```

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
nftban ban 1.2.3.4 --reason "Manual block" --duration 3600
nftban ban 1.2.3.4 --permanent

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
```

### Port Management

```bash
# Open a port
nftban port open 80 tcp
nftban port open 443 tcp

# Close a port
nftban port close 8080 tcp

# List open ports
nftban port list
```

---

## Module Configuration

### DDoS Protection

```bash
# Enable/disable DDoS module
nftban ddos enable
nftban ddos disable
nftban ddos status

# Configure thresholds
nftban config ddos SYNFLOOD_RATE=100
nftban config ddos SYNFLOOD_BURST=200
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
nftban feeds enable EMERGING_THREATS

# Update feeds manually
nftban feeds update

# Show feed statistics
nftban feeds stats
```

### Geoban (Country Blocking)

```bash
# Enable/disable geoban
nftban geoban enable
nftban geoban disable

# Block specific countries
nftban geoban block CN RU KP

# Allow (whitelist) countries
nftban geoban allow US CA GB

# Show blocked countries
nftban geoban list

# Test IP lookup
nftban geoban lookup 1.2.3.4
```

### Login Alerts

```bash
# Enable login monitoring
sudo nftban login enable

# Disable login monitoring
sudo nftban login disable

# Show login status
nftban login status

# Test login alert
nftban login test
```

### Cloudflare Integration

```bash
# Enable Cloudflare mode
nftban cloudflare enable

# Disable Cloudflare mode
nftban cloudflare disable

# Show status
nftban cloudflare status

# Update IP ranges
nftban cloudflare update
```

---

## Reporting & Monitoring

### Statistics

```bash
# Show statistics
nftban stats
nftban stats --json
nftban stats --detailed
```

### Status Reports

```bash
# Overall status
nftban status
nftban status --json
```

### Generate Reports

```bash
# Generate full system report
nftban report generate

# Email report
nftban report mail admin@example.com
```

---

## Debug & Troubleshooting

### Debug Command

```bash
# Show debug status
nftban debug status

# Enable debug trace
nftban debug enable

# Disable debug trace
nftban debug disable

# View trace log
nftban debug trace recent
nftban debug trace orphans

# View log files
nftban debug logs main
nftban debug logs trace

# Debug dump
nftban debug dump config
nftban debug dump env
nftban debug dump all
```

### Smoke Test

```bash
# Run full smoke test
nftban smoke run

# Quick test (core commands only)
nftban smoke quick

# Comprehensive test (all 43 commands)
nftban smoke all
```

---

## Quick Command Examples

### New Installation

```bash
# Complete setup (interactive)
sudo nftban setup

# Silent install with profile
sudo nftban setup --mode gui --profile advanced --auto-confirm
```

### Daily Operations

```bash
# Morning check
nftban health summary && nftban stats

# Block suspicious IP
nftban ban 1.2.3.4 --reason "Bruteforce attempt"

# Update threat feeds
nftban feeds update
```

### Troubleshooting

```bash
# Full health check with auto-heal
sudo nftban health check --auto-heal

# Validate everything
nftban validate all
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
```

---

## Developer Guide

### CLI Command Structure

```
/usr/lib/nftban/cli/
├── cmd_ban.sh              # nftban ban
├── cmd_unban.sh            # nftban unban
├── cmd_status.sh           # nftban status
├── cmd_health.sh           # nftban health
├── cmd_feeds.sh            # nftban feeds
├── cmd_geoban.sh           # nftban geoban
└── ... (43 total)
```

### Command Naming Convention

| File Pattern | Command |
|--------------|---------|
| `cmd_<name>.sh` | `nftban <name>` |
| `cmd_<name>_<sub>.sh` | `nftban <name>-<sub>` |

### Help Function Pattern

```bash
# In cmd_example.sh
_nftban_example_help() {
    cat <<'HELP'
USAGE:
    nftban example <command> [options]

COMMANDS:
    enable    Enable feature
    disable   Disable feature
    status    Show status
    help      Show this help
HELP
}

nftban_cmd_example() {
    local action="${1:-status}"
    case "$action" in
        help|--help|-h) _nftban_example_help ;;
        enable) ... ;;
        disable) ... ;;
        status) ... ;;
    esac
}
export -f nftban_cmd_example
```

### Required Help Sections

| Section | Purpose |
|---------|---------|
| `USAGE:` | Command syntax |
| `COMMANDS:` | Available subcommands |
| `OPTIONS:` | Command-line flags |
| `EXAMPLES:` | Working examples |

### Man Page Location

```
/usr/share/man/man8/nftban.8.gz   # Installed
docs/man/man8/nftban.8            # Source
```

### File Locations

| File | Purpose |
|------|---------|
| `/usr/lib/nftban/cli/cmd_*.sh` | CLI implementations |
| `/usr/lib/nftban/core/nftban_main_cli.sh` | Main CLI router |
| `/etc/nftban/nftban.conf` | Main configuration |

---

**Next Steps:**
- [Security Architecture](Security-Architecture)
- [Configuration Reference](Configuration-Reference)
- [Return to Home](Home)
