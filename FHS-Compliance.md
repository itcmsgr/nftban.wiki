# NFTBan FHS Compliance

**Filesystem Hierarchy Standard (FHS) compliant directory structure**

**Version:** 1.0.0 | **Date:** December 2025

---

## 🎯 Overview

NFTBan follows the Linux Filesystem Hierarchy Standard (FHS) for consistent and predictable file placement. All paths are defined in the central configuration file `/etc/nftban/nftban.conf`.

---

## 📁 Complete Directory Structure

### System Binaries & Libraries

| Path | Permissions | Owner | Purpose |
|------|-------------|-------|---------|
| `/usr/bin/nftban` | 755 | root:root | Main CLI entry point |
| `/usr/sbin/nftban-ui` | 755 | root:root | Web GUI binary (optional) |
| `/usr/lib/nftban/` | 755 | root:root | Application libraries and modules |
| `/usr/lib/nftban/bin/` | 755 | root:root | Go binaries (nftban-core, etc.) |
| `/usr/lib/nftban/cli/` | 755 | root:root | CLI command handlers |
| `/usr/lib/nftban/core/` | 755 | root:root | Core modules |
| `/usr/lib/nftban/helpers/` | 755 | root:root | Helper scripts |
| `/usr/lib/nftban/tests/` | 755 | root:root | Test suites |
| `/usr/libexec/nftban-ui-auth` | 755 | root:root | Web GUI auth helper |

### Configuration Files

| Path | Permissions | Owner | Purpose |
|------|-------------|-------|---------|
| `/etc/nftban/` | 750 | root:nftban | Configuration directory |
| `/etc/nftban/nftban.conf` | 640 | root:nftban | Central configuration file |
| `/etc/nftban/conf.d/` | 750 | root:nftban | Module configurations |
| `/etc/nftban/conf.d/ddos/` | 750 | root:nftban | DDoS protection configuration |
| `/etc/nftban/conf.d/portscan/` | 750 | root:nftban | Port scan detection configuration |
| `/etc/nftban/conf.d/login/` | 750 | root:nftban | Login monitoring configuration |
| `/etc/nftban/conf.d/panels/` | 750 | root:nftban | Control panel configurations |
| `/etc/nftban/conf.d/panels/directadmin/` | 750 | root:nftban | DirectAdmin panel configuration |
| `/etc/nftban/whitelist.d/` | 750 | root:nftban | Whitelist files |
| `/etc/nftban/blacklist.d/` | 750 | root:nftban | Blacklist files |
| `/etc/nftban/feeds.d/` | 750 | root:nftban | Feed configurations |
| `/etc/nftban/distros/` | 750 | root:nftban | Distro-specific configs |

### Variable Data (Application State)

| Path | Permissions | Owner | Purpose |
|------|-------------|-------|---------|
| `/var/lib/nftban/` | 750 | nftban:nftban | Application state data |
| `/var/lib/nftban/geoip/` | 750 | nftban:nftban | GeoIP database files |
| `/var/lib/nftban/reports/` | 750 | nftban:nftban | Generated reports |
| `/var/lib/nftban/reports/baseline/` | 750 | nftban:nftban | Baseline reports |
| `/var/lib/nftban/reports/auditors/` | 770 | root:nftban-auditors | Auditor reports |
| `/var/lib/nftban/metrics/` | 750 | nftban:nftban | Statistics database |
| `/var/lib/nftban/snapshots/` | 750 | nftban:nftban | Hourly stats snapshots |
| `/var/lib/nftban/exports/` | 750 | nftban:nftban | User exports (JSON, CSV) |

### Log Files

| Path | Permissions | Owner | Purpose |
|------|-------------|-------|---------|
| `/var/log/nftban/` | 750 | nftban:nftban | Log directory |
| `/var/log/nftban/nftban.log` | 640 | nftban:nftban | Main log file |
| `/var/log/nftban/login-monitor.log` | 640 | nftban:nftban | Login monitoring events |
| `/var/log/nftban/bans.log` | 640 | nftban:nftban | Ban/unban actions |
| `/var/log/nftban/portscan.log` | 640 | nftban:nftban | Port scan detections |
| `/var/log/nftban/ddos.log` | 640 | nftban:nftban | DDoS events |
| `/var/log/nftban/debug_trace.log` | 640 | nftban:nftban | Debug trace (when enabled) |
| `/var/log/nftban/reports/` | 750 | nftban:nftban | Report files |
| `/var/log/nftban/suricata/` | 750 | suricata:nftban | Suricata IDS logs |
| `/var/log/nftban/suricata/eve-alerts.json` | 640 | suricata:nftban | Alert-only EVE output (daemon reads this) |
| `/var/log/nftban/suricata/eve-audit.json` | 640 | suricata:nftban | Optional audit log (disabled by default) |
| `/var/log/nftban/suricata/eve-stats.json` | 640 | suricata:nftban | Optional stats/flow log (disabled by default) |
| `/var/log/nftban/suricata/suricata.log` | 640 | suricata:nftban | Suricata main log |

### Cache and Runtime

| Path | Permissions | Owner | Purpose |
|------|-------------|-------|---------|
| `/var/cache/nftban/` | 755 | nftban:nftban | Cache files |
| `/run/nftban/` | 755 | nftban:nftban | Runtime data (PIDs, sockets) |

### Shared Data (Read-Only)

| Path | Permissions | Owner | Purpose |
|------|-------------|-------|---------|
| `/usr/share/nftban/` | 755 | root:root | Shared application data |
| `/usr/share/nftban/templates/` | 755 | root:root | Templates |
| `/usr/share/nftban/templates/mail/` | 755 | root:root | Email templates |
| `/usr/share/nftban/templates/reports/` | 755 | root:root | Report templates |

---

## 🔧 Central Configuration Paths

All paths are defined in `/etc/nftban/nftban.conf`:

```bash
# Canonical binary paths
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

# Distro config directory
NFTBAN_DISTRO_CONF_DIR="/etc/nftban/distros"
```

**Important:** Scripts should source the central config and use these variables instead of hardcoding paths.

---

## 🛡️ Permission Model

### Why These Permissions?

| Directory | Permissions | Reason |
|-----------|-------------|--------|
| `/etc/nftban/` | 750 root:nftban | Config readable by daemon (via group), writable only by root |
| `/var/lib/nftban/` | 750 nftban:nftban | Application state, daemon writes, group reads |
| `/var/log/nftban/` | 750 nftban:nftban | Logs written by daemon, readable by group |
| `/usr/lib/nftban/` | 755 root:root | Read-only libraries, executable by all |

### Security Groups

| Group | Purpose |
|-------|---------|
| `nftban` | System daemon group - file ownership **ONLY** (no human users) |
| `nftban-cli` | CLI and Web GUI operators - manage via CLI and GUI |
| `nftban-auditors` | Read-only auditors - read logs and reports |

👉 **[Groups and Permissions Guide](Groups-and-Permissions)**

---

## ✅ FHS Compliance Check

Use the built-in FHS check command:

```bash
# Check FHS compliance
nftban fhs

# Check with details
nftban fhs status

# Auto-fix permissions (requires root)
sudo nftban permissions enforce
```

### Example Output

```
NFTBan FHS Compliance Check
===========================

Directory Structure:
  ✅ /usr/lib/nftban         755 root:root
  ✅ /etc/nftban             750 root:nftban
  ✅ /var/lib/nftban         750 nftban:nftban
  ✅ /var/log/nftban         750 nftban:nftban
  ✅ /var/cache/nftban       755 nftban:nftban
  ✅ /run/nftban             755 nftban:nftban

Configuration Files:
  ✅ /etc/nftban/nftban.conf 640 root:nftban
  ✅ /etc/nftban/conf.d/     750 root:nftban

Summary: All 15 paths compliant
```

---

## 🔄 Distro-Specific Configuration

NFTBan supports multiple Linux distributions with distro-specific configs:

**Location:** `/etc/nftban/distros/`

```
/etc/nftban/distros/
├── almalinux.conf
├── centos.conf
├── debian.conf
├── fedora.conf
├── rhel.conf
├── rocky.conf
└── ubuntu.conf
```

### Example Distro Config

```bash
# /etc/nftban/distros/fedora.conf

# Package names
PKG_NFTABLES="nftables"
PKG_SURICATA="suricata"
PKG_CURL="curl"

# Service names
SVC_NFTABLES="nftables"
SVC_SURICATA="suricata"

# Paths (distro-specific)
SURICATA_CONFIG="/etc/suricata/suricata.yaml"
SURICATA_RULES="/var/lib/suricata/rules"
```

The installer auto-detects the distribution and loads the appropriate config.

---

## 📋 Module Configuration Files

Module configs are stored in `/etc/nftban/conf.d/`:

| File | Purpose |
|------|---------|
| `login_monitor.conf` | Login monitoring settings |
| `feeds.conf` | Threat feed configuration |
| `geoban.conf` | Geographic blocking settings |
| `portscan.conf` | Port scan detection |
| `ddos.conf` | DDoS protection settings |
| `cloudflare.conf` | Cloudflare IP management |
| `suricata.conf` | Suricata IDS integration (optional) |

---

## 🔐 Auto-Heal Feature

NFTBan can automatically fix permission issues:

```bash
# Check permissions
nftban permissions check

# Fix permissions (auto-heal)
sudo nftban permissions enforce

# Or use health command
sudo nftban health --auto-heal
```

### What Auto-Heal Fixes

- ✅ Directory ownership (user:group)
- ✅ Directory permissions (chmod)
- ✅ File permissions within directories
- ✅ Missing directories (creates them)
- ✅ SELinux contexts (if applicable)

---

## 📚 Related Documentation

- **[Central Configuration Reference](Configuration-Reference)** - All config options
- **[Groups and Permissions](Groups-and-Permissions)** - Security model
- **[Security Architecture](Security-Architecture)** - System design
- **[CLI Commands Reference](CLI-Commands-Reference)** - All CLI commands

---

## 🔍 Technical Notes

### Why FHS Matters

1. **Predictability** - Admins know where to find files
2. **Package Management** - Clean integration with RPM/DEB
3. **Security** - Proper ownership prevents privilege escalation
4. **Multi-user** - Group-based access control
5. **Compliance** - Meets enterprise standards

### FHS Spec Implementation

The FHS specification is defined in:
- `/usr/lib/nftban/core/nftban_fhs_spec.sh`

This file contains:
- All canonical paths
- Required permissions
- Owner/group specifications
- Validation functions

```bash
# Load FHS spec programmatically
source /usr/lib/nftban/core/nftban_fhs_spec.sh

# Get all defined paths
nftban_fhs_get_all_paths

# Get spec for a specific path
nftban_fhs_get_spec "/var/lib/nftban"
# Output: 750|nftban|nftban|Application state data
```

---

**Summary:**

NFTBan follows FHS for consistent file placement:
- **Binaries:** `/usr/bin/`, `/usr/sbin/`, `/usr/lib/nftban/bin/`
- **Config:** `/etc/nftban/` (root:nftban 750)
- **Data:** `/var/lib/nftban/` (nftban:nftban 750)
- **Logs:** `/var/log/nftban/` (nftban:nftban 750)
- **Cache:** `/var/cache/nftban/`
- **Runtime:** `/run/nftban/`

All paths are centrally defined in `/etc/nftban/nftban.conf`.
