# CLI Command Tree

> **Archived.** This page describes an earlier NFTBan design and is kept for reference only; it is not maintained and may not match the current release. Current guide: [CLI Commands Reference](CLI-Commands-Reference).

Complete reference for the NFTBan command-line interface.

## Table of Contents

- [Command Hierarchy](#command-hierarchy)
- [Command Reference](#command-reference)
- [Usage Examples](#usage-examples)
- [Exit Codes](#exit-codes)
- [Environment Variables](#environment-variables)

---

## Command Hierarchy

```mermaid
flowchart TD
    NFTBAN[nftban] --> BAN[ban]
    NFTBAN --> UNBAN[unban]
    NFTBAN --> STATUS[status]
    NFTBAN --> CONFIG[config]
    NFTBAN --> FEEDS[feeds]
    NFTBAN --> HEALTH[health]
    NFTBAN --> WATCHDOG[watchdog]
    NFTBAN --> LOG[log]
    NFTBAN --> VERSION[version]

    BAN --> BAN_IP[IP address]
    UNBAN --> UNBAN_IP[IP address]

    STATUS --> STATUS_JSON[--json]
    STATUS --> STATUS_SHORT[--short]

    CONFIG --> CONFIG_GET[get]
    CONFIG --> CONFIG_SET[set]
    CONFIG --> CONFIG_LIST[list]
    CONFIG --> CONFIG_RESET[reset]

    FEEDS --> FEEDS_UPDATE[update]
    FEEDS --> FEEDS_LIST[list]
    FEEDS --> FEEDS_ENABLE[enable]
    FEEDS --> FEEDS_DISABLE[disable]

    HEALTH --> HEALTH_CHECK[check]
    HEALTH --> HEALTH_FIX[fix]

    WATCHDOG --> WD_REPORT[report]
    WATCHDOG --> WD_STATUS[status]

    LOG --> LOG_TAIL[tail]
    LOG --> LOG_SEARCH[search]
```

---

## Command Reference

### Core Commands

#### `nftban ban`

Ban an IP address from the firewall.

```
nftban ban <IP> [options]

Arguments:
  IP                     IP address or CIDR to ban

Options:
  --reason, -r STRING    Reason for ban (default: "manual")
  --duration, -d STRING  Ban duration (e.g., "1h", "24h", "permanent")
  --module, -m STRING    Source module (feeds, portscan, ddos, manual)
  --force, -f            Force ban even if whitelisted
  --json                 Output in JSON format
  --quiet, -q            Suppress output
```

#### `nftban unban`

Remove a ban from the firewall.

```
nftban unban <IP> [options]

Arguments:
  IP                     IP address or CIDR to unban

Options:
  --all, -a              Unban from all lists (temp + permanent)
  --json                 Output in JSON format
  --quiet, -q            Suppress output
```

#### `nftban status`

Display system status and statistics.

```
nftban status [options]

Options:
  --json                 Output in JSON format
  --short, -s            Brief summary only
  --module, -m STRING    Filter by module
  --watch, -w            Continuous refresh
  --interval INT         Refresh interval in seconds (default: 5)
```

---

### Configuration Commands

#### `nftban config`

Manage NFTBan configuration.

```
nftban config <subcommand> [options]

Subcommands:
  get <module> [key]     Get configuration value
  set <module> <key> <value>  Set configuration value
  list                   List all configuration
  reset <module>         Reset module to defaults
  validate               Validate configuration syntax

Modules:
  main                   Core settings
  firewall               Firewall behavior
  feeds                  Threat feeds
  portscan               Port scan detection
  ddos                   DDoS detection
  geoip                  Geographic blocking
```

---

### Feed Management

#### `nftban feeds`

Manage threat intelligence feeds.

```
nftban feeds <subcommand> [options]

Subcommands:
  update [feed]          Update feeds (all or specific)
  list                   List configured feeds
  enable <feed>          Enable a feed
  disable <feed>         Disable a feed
  status                 Show feed status

Options:
  --force, -f            Force update even if recent
  --json                 Output in JSON format
```

---

### Health and Monitoring

#### `nftban health`

Health check and auto-heal operations.

```
nftban health <subcommand> [options]

Subcommands:
  check                  Run health checks
  fix                    Attempt to fix issues (root only)
  status                 Show cached health status

Options:
  --auto-heal            Automatically fix detected issues
  --cache-status         Write results to cache file
  --json                 Output in JSON format
  --verbose, -v          Detailed output
```

#### `nftban watchdog`

System resource monitoring.

```
nftban watchdog <subcommand> [options]

Subcommands:
  report                 Generate resource report
  status                 Show current metrics
  alert                  Check thresholds and alert

Options:
  --save                 Save report to file
  --json                 Output in JSON format
```

---

### Logging

#### `nftban log`

View and search logs.

```
nftban log <subcommand> [options]

Subcommands:
  tail [lines]           Show recent log entries
  search <pattern>       Search logs
  rotate                 Rotate log files

Options:
  --file, -f STRING      Log file to view (default: main)
  --follow               Continuously follow log
  --json                 Output in JSON format
```

---

### Utility Commands

#### `nftban version`

Display version information.

```
nftban version [options]

Options:
  --short                Version number only
  --json                 Output in JSON format
  --check-update         Check for available updates
```

---

## Usage Examples

### Basic Ban Operations

```bash
# Ban an IP with default settings
nftban ban 192.0.2.100

# Ban with reason and duration
nftban ban 192.0.2.100 --reason "Brute force attack" --duration 24h

# Ban a CIDR range permanently
nftban ban 198.51.100.0/24 --duration permanent --reason "Known bad network"

# Unban an IP
nftban unban 192.0.2.100

# Force unban from all lists
nftban unban 192.0.2.100 --all
```

### Status and Monitoring

```bash
# Quick status check
nftban status --short

# Detailed JSON status
nftban status --json | jq '.data.bans'

# Watch status continuously
nftban status --watch --interval 10

# Health check with auto-heal
nftban health check --auto-heal --verbose
```

### Configuration Management

```bash
# View current configuration
nftban config list

# Get specific module config
nftban config get firewall

# Set a configuration value
nftban config set portscan PORTSCAN_THRESHOLD 10

# Reset module to defaults
nftban config reset ddos
```

### Feed Management

```bash
# Update all feeds
nftban feeds update

# Update specific feed
nftban feeds update firehol_level1

# List feed status
nftban feeds status --json

# Enable/disable feed
nftban feeds enable spamhaus_drop
nftban feeds disable blocklist_de
```

### Log Operations

```bash
# View recent logs
nftban log tail 100

# Search logs
nftban log search "192.0.2"

# Follow log in real-time
nftban log tail --follow
```

---

## Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | General error / Warning |
| 2 | Critical error |
| 3 | Configuration error |
| 4 | Permission denied |
| 5 | Network/connection error |
| 10 | IP already banned |
| 11 | IP not found in ban list |
| 12 | IP is whitelisted |

---

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `NFTBAN_CONFIG_DIR` | `/etc/nftban` | Configuration directory |
| `NFTBAN_LOG_LEVEL` | `INFO` | Logging verbosity |
| `NFTBAN_LOG_FILE` | `/var/log/nftban/nftban.log` | Main log file |
| `NFTBAN_STATE_DIR` | `/var/lib/nftban` | State data directory |
| `NFTBAN_CACHE_DIR` | `/var/cache/nftban` | Cache directory |
| `NFTBAN_SOCKET` | `/run/nftban/nftband.sock` | Daemon socket path |
| `NFTBAN_EMERGENCY_MODE` | `0` | Enable emergency CLI mode |

---

## Shell Completion

### Bash Completion

```bash
# Add to ~/.bashrc
source /usr/share/bash-completion/completions/nftban
```

### Zsh Completion

```bash
# Add to ~/.zshrc
fpath=(/usr/share/zsh/site-functions $fpath)
autoload -Uz compinit && compinit
```

---

## Related Documentation

- [Architecture Overview](Architecture-Overview.md) - System design
- [API Handlers Map](API-Handlers-Map.md) - REST API reference
- [Systemd Units Overview](Systemd-Units-Overview.md) - Service configuration

---

*CLI documentation for NFTBan v1.39.0. Run `nftban --help` for current options.*
