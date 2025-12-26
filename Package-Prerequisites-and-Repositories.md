# Package Prerequisites and Repository Setup

**Version:** 1.0.0 | **Date:** December 2025

---

## Overview

NFTBan requires specific system packages and repository configuration to function correctly. This guide documents all prerequisites and how they are handled during installation.

---

## 📦 Package Dependencies

### Core Requirements (All Distros)

| Package | Version | Purpose |
|---------|---------|---------|
| **nftables** | >= 1.0.0 | Firewall engine |
| **systemd** | >= 250 | Service management |
| **bash** | >= 5.0 | Shell scripting |
| **jq** | >= 1.6 | JSON processing |
| **curl** | latest | HTTP client for feeds |
| **python3** | latest | Helper scripts |

### Standard Unix Tools

These are typically pre-installed but declared as dependencies:

| Package | Purpose |
|---------|---------|
| **bash-completion** | Tab completion for CLI |
| **coreutils** | Basic file/text utilities |
| **gzip** | Compression |
| **tar** | Archive handling |
| **grep** | Text search |
| **sed** | Stream editing |
| **gawk** | Text processing |
| **findutils** | File finding |
| **util-linux** | System utilities |
| **iproute** / **iproute2** | Network configuration |
| **ipset** | IP set management |
| **git** | Version control (for updates) |
| **polkit** / **policykit-1** | Authorization framework |

### Recommended (Optional)

| Package | Purpose |
|---------|---------|
| **logrotate** | Log rotation |

---

## 🗄️ Repository Configuration

### RHEL Family (Rocky, AlmaLinux, CentOS)

NFTBan requires **EPEL** and **CRB/PowerTools** repositories for dependencies.

#### Automatic Setup (RPM Package)

The RPM package **automatically** configures repositories during installation:

```bash
# EPEL Repository
- Installs: epel-release package
- Enables: EPEL repository
- Disables: epel-testing, epel-next (conflicting)

# CRB/PowerTools Repository
- Rocky/AlmaLinux 9+: Enables "crb"
- Rocky/AlmaLinux 8: Enables "powertools"

# Cleanup
- Disables testing repositories
- Removes manual Go installations (conflicts with distro golang)
```

#### Manual Setup (if needed)

**Rocky Linux / AlmaLinux 9:**
```bash
# Install EPEL
sudo dnf install -y epel-release

# Enable CRB repository
sudo dnf config-manager --set-enabled crb

# Verify
dnf repolist enabled | grep -E "epel|crb"
```

**Rocky Linux / AlmaLinux 8:**
```bash
# Install EPEL
sudo dnf install -y epel-release

# Enable PowerTools
sudo dnf config-manager --set-enabled powertools

# Verify
dnf repolist enabled | grep -E "epel|powertools"
```

**CentOS Stream 9:**
```bash
# Install EPEL
sudo dnf install -y epel-release

# Enable CRB
sudo dnf config-manager --set-enabled crb
```

#### Required Packages from EPEL

- `suricata` - IDS engine (Mode 2 only)
- `suricata-update` - Suricata rules updater
- `golang-github-prometheus` - Prometheus (optional)
- `golang-github-prometheus-node-exporter` - Node exporter (optional)

---

### Fedora

**No additional repositories needed** - all packages available in default repos.

```bash
sudo dnf install nftban
```

---

### Debian / Ubuntu

**No additional repositories needed** - all packages available in default repos.

```bash
sudo apt update
sudo apt install nftban
```

---

## 🔍 Prerequisite Checks

### Firewall Conflicts (Critical)

Before installation, NFTBan checks for conflicting firewalls:

**Detected Firewalls:**
- ✗ `firewalld` (RHEL/CentOS/Fedora default)
- ✗ `iptables` service (legacy systems)
- ✗ `ufw` (Ubuntu/Debian default)

**Action Required:** All conflicting firewalls must be disabled before installation.

👉 See **[Firewall Conflict Detection](FIREWALL_CONFLICT_DETECTION)** for automatic detection and migration.

---

### nftables Installation

NFTBan requires nftables kernel module and userspace tools.

**Automatic Installation:**
- ✅ RPM packages: `Requires: nftables >= 1.0.0`
- ✅ DEB packages: `Depends: nftables (>= 1.0.0)`
- ✅ install.sh: Auto-installs if missing

**Manual Verification:**
```bash
# Check if nftables is installed
nft --version

# Check kernel support
lsmod | grep nf_tables
```

---

## 📋 Installation Flow

### RPM Package Installation (RHEL Family)

```bash
sudo dnf install nftban-VERSION.rpm
```

**What Happens:**
1. ✅ **Pre-install** (%pre)
   - Creates `nftban` user and group
   - Creates `nftban-auditors` group

2. ✅ **Post-install** (%post)
   - **STEP 0:** Checks for conflicting firewalls → **BLOCKS if found**
   - **STEP 0.5:** Ensures EPEL and CRB repositories
     - Installs epel-release
     - Enables crb/powertools
     - Disables testing repos
   - Creates directories
   - Auto-whitelists SSH port and system IP
   - Downloads GeoIP database
   - Enables services and timers

3. ✅ **Package Manager** (dnf/yum)
   - Installs all declared dependencies
   - nftables, systemd, bash, curl, jq, etc.

---

### DEB Package Installation (Debian/Ubuntu)

```bash
sudo apt install ./nftban_VERSION.deb
```

**What Happens:**
1. ✅ **Post-install** (postinst)
   - **STEP 0:** Checks for CVE-2025-NFTBAN-001 → **BLOCKS if found**
   - **STEP 0.5:** Checks for conflicting firewalls → **BLOCKS if found**
   - **STEP 1:** Creates system groups
   - **STEP 2:** Creates system user
   - **STEP 3:** Creates FHS directories
   - **STEP 4:** Sets permissions
   - **STEP 5:** Installs polkit policies
   - **STEP 6:** Auto-whitelists system IPs (lockout prevention)
   - **STEP 7:** Runs health check
   - **STEP 8:** Enables systemd timers and services

2. ✅ **Package Manager** (apt)
   - Installs all declared dependencies
   - nftables, systemd, bash, curl, jq, etc.

---

### Manual Installation (install.sh)

```bash
sudo ./install.sh
```

**What Happens:**
1. ✅ **Prerequisites**
   - Checks for root
   - Checks/installs nftables
   - **Checks for conflicting firewalls** → Interactive prompt to auto-fix
   - Checks for Go binaries

2. ✅ **Dependency Installation**
   - Detects distro from `/etc/os-release`
   - Loads distro-specific package names
   - Updates package cache
   - Installs required packages:
     - nftables, curl, suricata, jq
   - Installs optional packages:
     - wget, git, prometheus, node_exporter

3. ✅ **Component Installation**
   - Creates users and groups
   - Installs binaries
   - Installs CLI and libraries
   - Installs configuration files
   - Installs systemd units
   - Downloads GeoIP database

---

## 🔧 Distro-Specific Configuration

NFTBan uses distro-specific config files in `/etc/nftban/distros/`:

```
/etc/nftban/distros/
├── rocky-9.conf          # Rocky Linux 9
├── almalinux-9.conf      # AlmaLinux 9
├── centos-stream-9.conf  # CentOS Stream 9
├── fedora-40.conf        # Fedora 40
├── debian-12.conf        # Debian 12
└── ubuntu-24.04.conf     # Ubuntu 24.04
```

**Each config defines:**
- Package manager commands
- Package names for this distro
- Service names
- File paths
- **Repository requirements** (EPEL, CRB, etc.)
- Default features

**Example (rocky-9.conf):**
```ini
[repository]
epel_required = true
epel_package = epel-release
epel_install_cmd = dnf install -y epel-release

[package_manager]
type = dnf
install_cmd = dnf install -y
update_cmd = dnf update -y

[packages]
nftables = nftables
suricata = suricata
suricata_update = suricata-update
jq = jq
```

---

## ⚠️ Common Issues

### Issue 1: Missing EPEL Repository

**Symptom:**
```
Error: Unable to find a match: suricata
```

**Solution:**
```bash
# Rocky/AlmaLinux
sudo dnf install -y epel-release
sudo dnf config-manager --set-enabled crb
sudo dnf install nftban
```

---

### Issue 2: Conflicting Firewall

**Symptom:**
```
ERROR: CONFLICTING FIREWALL(S) DETECTED!
NFTBan cannot coexist with: firewalld (ACTIVE)
```

**Solution:**
```bash
# Disable firewalld
sudo systemctl stop firewalld
sudo systemctl disable firewalld

# Re-install
sudo dnf reinstall nftban
```

👉 See **[Firewall Conflict Detection](FIREWALL_CONFLICT_DETECTION)**

---

### Issue 3: Manual Go Installation Conflicts

**Symptom:**
```
Warning: golang version mismatch
```

**Solution:**
The RPM package **automatically removes** `/usr/local/go` during installation.

Manual removal:
```bash
sudo rm -rf /usr/local/go
sudo dnf reinstall golang
```

---

### Issue 4: Testing Repository Conflicts

**Symptom:**
```
Warning: Multiple versions of package available
```

**Solution:**
The RPM package **automatically disables** testing repos:
- epel-testing
- epel-modular
- epel-next
- epel-next-testing

Manual disable:
```bash
sudo dnf config-manager --set-disabled epel-testing
```

---

## 📊 Dependency Comparison

### v0.32.25 vs v1.0.0

| Package | v0.32.25 | v1.0.0 | Notes |
|---------|----------|--------|-------|
| nftables | ✅ >= 1.0.0 | ✅ >= 1.0.0 | Core firewall |
| systemd | ✅ >= 250 | ✅ >= 250 | Service mgmt |
| bash | ✅ >= 5.0 | ✅ >= 5.0 | Shell scripts |
| bash-completion | ✅ | ✅ | Tab completion |
| jq | ✅ >= 1.6 | ✅ >= 1.6 | JSON processing |
| curl | ✅ | ✅ | HTTP client |
| python3 | ✅ | ✅ | Helper scripts |
| shadow-utils | ✅ | ✅ | User management |
| coreutils | ✅ | ✅ | Basic utilities |
| gzip | ✅ | ✅ | Compression |
| tar | ✅ | ✅ | Archives |
| grep | ✅ | ✅ | Search |
| sed | ✅ | ✅ | Stream edit |
| gawk | ✅ | ✅ | Text processing |
| findutils | ✅ | ✅ | File finding |
| util-linux | ✅ | ✅ | System utils |
| iproute | ✅ | ✅ | Networking |
| ipset | ✅ | ✅ | IP sets |
| git | ✅ | ✅ | Updates |
| polkit | ✅ | ✅ | Authorization |
| fail2ban-server | ✅ | ❌ | Removed (v1.0 → Suricata) |
| newt | ✅ | ❌ | Removed (CLI improved) |
| logrotate | ✅ Recommends | ✅ Recommends | Log rotation |

**Key Changes:**
- ❌ **Removed:** fail2ban-server (migrated to Suricata IDS)
- ❌ **Removed:** newt (TUI removed, improved CLI)
- ✅ **Repository Setup:** Now automated in RPM %post

---

## 🚀 Best Practices

### 1. Repository Setup First (RHEL Family)

**Before installing NFTBan:**
```bash
# Enable required repositories
sudo dnf install -y epel-release
sudo dnf config-manager --set-enabled crb

# Update package cache
sudo dnf clean all
sudo dnf makecache
```

### 2. Disable Conflicting Firewalls

**Before installing NFTBan:**
```bash
# Check active firewalls
systemctl is-active firewalld iptables ufw

# Disable if found
sudo systemctl stop firewalld
sudo systemctl disable firewalld
```

### 3. Verify nftables Support

**Before installing NFTBan:**
```bash
# Check kernel module
lsmod | grep nf_tables

# Check userspace tool
nft --version
```

### 4. Post-Install Verification

**After installing NFTBan:**
```bash
# Run health check
nftban health

# Check for conflicts
nftban health | grep -i conflict

# Verify nftables
nft list tables
```

---

## 📚 Related Documentation

- **[Firewall Conflict Detection](FIREWALL_CONFLICT_DETECTION)** - Automatic conflict detection and migration
- **[Dependencies Reference](Dependencies-Reference)** - Complete dependency list by profile
- **[Mode 1: CLI-Only Installation](Mode-1-CLI-Only-Installation)** - Lightweight setup
- **[Mode 2: GUI + Prometheus Installation](Mode-2-GUI-Prometheus-Installation)** - Full setup

---

## 📝 Summary

✅ **Package Manager Installs:**
- All core dependencies (nftables, systemd, bash, etc.)
- Standard Unix tools (grep, sed, tar, etc.)

✅ **RPM Package Automatically:**
- Installs EPEL repository
- Enables CRB/PowerTools repository
- Disables testing repositories
- Checks for firewall conflicts

✅ **DEB Package Automatically:**
- Checks for firewall conflicts
- Installs all dependencies from default repos
- No additional repository setup needed

✅ **Manual install.sh:**
- Checks/installs nftables
- Detects and offers to fix firewall conflicts
- Installs distro-specific packages
- Uses distro config files for package names

---

**Last Updated:** December 26, 2025
**Version:** 1.0.0
**License:** MPL-2.0
