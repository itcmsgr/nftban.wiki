# Installation Prerequisites

**Complete guide to NFTBan system requirements, dependencies, and repository setup**

**Version:** 1.0.0 | **Date:** December 2025

---

## 🎯 Overview

NFTBan requires specific system packages and repository configuration to function correctly. This guide covers:

- Package dependencies organized by installation profile
- Repository setup (EPEL, CRB/PowerTools for RHEL family)
- Distro-specific package mappings
- Installation flows (RPM, DEB, manual)
- Troubleshooting common issues

---

## 📊 Quick Reference

### Installation Profiles

| Profile | Required Packages | Use Case |
|---------|------------------|----------|
| **Core Only** | nftables, curl, jq, bash, systemd | Basic firewall |
| **+ IDS** | + suricata, suricata-update | Intrusion detection |
| **+ Monitoring** | + prometheus, node_exporter | Metrics & dashboards |
| **+ GUI** | + PAM, golang, polkit | Web interface |
| **Full** | All of the above | Complete system |

### Repository Requirements

| Distribution | Additional Repos Needed | Auto-Setup |
|--------------|------------------------|------------|
| Rocky/AlmaLinux | EPEL + CRB | ✅ RPM %post |
| CentOS Stream | EPEL + CRB | ✅ RPM %post |
| RHEL | EPEL + CRB | ✅ RPM %post |
| Fedora | None | N/A |
| Debian/Ubuntu | None | N/A |

---

## 📦 Installation Profiles

### Profile A: Core Installation (Minimal)

**Use case:** Servers that just need IP blocking, no GUI

#### Package List

| Package | RHEL/Rocky/Alma | Debian/Ubuntu | Purpose |
|---------|-----------------|---------------|---------|
| **nftables** | nftables | nftables | Firewall mechanism |
| **systemd** | systemd | systemd | Service management |
| **bash** | bash | bash | Shell scripts |
| **bash-completion** | bash-completion | bash-completion | Tab completion |
| **jq** | jq | jq | JSON processing |
| **curl** | curl | curl | HTTP client for feeds |
| **python3** | python3 | python3 | Helper scripts |
| **shadow-utils** | shadow-utils | passwd | User management |
| **coreutils** | coreutils | coreutils | Basic utilities |
| **gzip** | gzip | gzip | Compression |
| **tar** | tar | tar | Archive handling |
| **grep** | grep | grep | Text search |
| **sed** | sed | sed | Stream editing |
| **gawk** | gawk | gawk | Text processing |
| **findutils** | findutils | findutils | File finding |
| **util-linux** | util-linux | util-linux | System utilities |
| **iproute** | iproute | iproute2 | Network configuration |
| **ipset** | ipset | ipset | IP set management |
| **git** | git | git | Version control |
| **polkit** | polkit | policykit-1 | Authorization |
| **logrotate** | logrotate | logrotate | Log rotation (recommended) |

**Total:** 20 core dependencies + 1 recommended

#### Installation

```bash
# RHEL/Rocky/Alma/CentOS
sudo dnf install -y nftables systemd bash bash-completion jq curl \
  python3 shadow-utils coreutils gzip tar grep sed gawk findutils \
  util-linux iproute ipset git polkit logrotate

# Debian/Ubuntu
sudo apt install -y nftables systemd bash bash-completion jq curl \
  python3 passwd coreutils gzip tar grep sed gawk findutils \
  util-linux iproute2 ipset git policykit-1 logrotate
```

**Note:** Most of these packages are pre-installed on standard Linux systems. The package manager will skip already-installed packages.

---

### Profile B: IDS Integration (Core + Suricata)

**Use case:** Servers needing advanced threat detection

#### Additional Packages

| Package | RHEL/Rocky/Alma | Debian/Ubuntu | Purpose |
|---------|-----------------|---------------|---------|
| **suricata** | suricata | suricata | IDS engine |
| **suricata-update** | suricata-update | python3-suricata-update | Rule updates |

#### Repository Requirements

**RHEL Family:** Requires **EPEL** repository (automatically configured by RPM package)

#### Installation

```bash
# RHEL/Rocky/Alma/CentOS
sudo dnf install -y epel-release
sudo dnf install -y suricata suricata-update

# Debian/Ubuntu (no extra repos needed)
sudo apt install -y suricata python3-suricata-update
```

---

### Profile C: Monitoring (Core + Prometheus)

**Use case:** Need dashboards and metrics

#### Additional Packages

| Package | RHEL/Rocky/Alma | Debian/Ubuntu | Purpose |
|---------|-----------------|---------------|---------|
| **prometheus** | golang-github-prometheus* | prometheus | Metrics database |
| **node_exporter** | golang-github-prometheus-node-exporter* | prometheus-node-exporter | System metrics |

**\*RHEL/CentOS Note:** Prometheus is **NOT available** in standard repos for CentOS 9/10, RHEL 9, Rocky 9, Alma 9. See [Prometheus Binary Installation](#prometheus-binary-installation-rhelcentos) below.

#### Installation

```bash
# Fedora only (Prometheus available in repos)
sudo dnf install -y golang-github-prometheus golang-github-prometheus-node-exporter

# Debian/Ubuntu
sudo apt install -y prometheus prometheus-node-exporter

# RHEL/Rocky/Alma/CentOS - See binary installation section below
```

---

### Profile D: GUI (Full Installation)

**Use case:** Complete management with web interface

#### Additional Packages

| Package | RHEL/Rocky/Alma | Debian/Ubuntu | Purpose | Type |
|---------|-----------------|---------------|---------|------|
| **golang** | golang | golang-go | Build Go binaries | BUILD |
| **gcc** | gcc | gcc | CGO compilation | BUILD |
| **pam-devel** | pam-devel | libpam0g-dev | PAM headers | BUILD |
| **pam** | pam | libpam0g | Authentication | RUNTIME |

**Note:** polkit already included in Profile A (Core)

#### Installation

```bash
# RHEL/Rocky/Alma/CentOS
sudo dnf install -y golang gcc pam-devel pam

# Debian/Ubuntu
sudo apt install -y golang-go gcc libpam0g-dev libpam0g
```

---

## 🗄️ Repository Configuration

### RHEL Family (Rocky, AlmaLinux, CentOS, RHEL)

NFTBan requires **EPEL** and **CRB/PowerTools** repositories for dependencies.

#### Automatic Setup (RPM Package)

The RPM package **automatically** configures repositories during installation:

```bash
# RPM %post script actions:
1. Installs epel-release package
2. Enables CRB repository (Rocky/Alma 9+) or PowerTools (Rocky/Alma 8)
3. Disables testing repositories (epel-testing, epel-next, etc.)
4. Removes manual Go installations (if present in /usr/local/go)
```

**You don't need to do anything manually!** Just install the RPM:

```bash
sudo dnf install nftban-VERSION.rpm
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
- Additional packages for Mode 2 deployments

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

## 📋 Installation Flows

### RPM Package Installation (RHEL Family)

```bash
sudo dnf install nftban-VERSION.rpm
```

**What Happens:**

1. **%pre** - Pre-install script
   - Creates `nftban` user and group
   - Creates `nftban-auditors` group

2. **Package Manager** - Dependency resolution
   - Installs all 20 declared dependencies
   - nftables, systemd, bash, curl, jq, etc.

3. **%post** - Post-install script
   - **STEP 0:** Checks for conflicting firewalls → **BLOCKS if found**
   - **STEP 0.5:** Ensures EPEL and CRB repositories
     - Installs epel-release
     - Enables crb/powertools
     - Disables testing repos
     - Removes manual Go installations
   - **STEP 1+:** Creates directories, sets permissions
   - Auto-whitelists SSH port and system IP
   - Downloads GeoIP database
   - Enables services and timers

---

### DEB Package Installation (Debian/Ubuntu)

```bash
sudo apt install ./nftban_VERSION.deb
```

**What Happens:**

1. **Package Manager** - Dependency resolution
   - Installs all 21 declared dependencies
   - nftables, systemd, bash, curl, jq, etc.

2. **postinst** - Post-install script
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

---

### Manual Installation (install.sh)

```bash
sudo ./install.sh
```

**What Happens:**

1. **Prerequisites Check**
   - Checks for root
   - Checks/installs nftables
   - **Checks for conflicting firewalls** → Interactive prompt to auto-fix
   - Checks for Go binaries

2. **Dependency Installation**
   - Detects distro from `/etc/os-release`
   - Loads distro-specific package names
   - Updates package cache
   - Installs required packages:
     - nftables, curl, jq (always)
     - suricata (if Mode 2)
   - Installs optional packages:
     - wget, git, prometheus, node_exporter

3. **Component Installation**
   - Creates users and groups
   - Installs binaries
   - Installs CLI and libraries
   - Installs configuration files
   - Installs systemd units
   - Downloads GeoIP database

---

## 🔍 Package Name Mapping

NFTBan uses abstract package keys that map to distro-specific names:

| Abstract Key | RHEL Family | Debian Family | Config Location |
|-------------|-------------|---------------|-----------------|
| `nftables` | nftables | nftables | /etc/nftban/distros/*.conf |
| `curl` | curl | curl | /etc/nftban/distros/*.conf |
| `jq` | jq | jq | /etc/nftban/distros/*.conf |
| `suricata` | suricata | suricata | /etc/nftban/distros/*.conf |
| `suricata_update` | suricata-update | python3-suricata-update | /etc/nftban/distros/*.conf |
| `mail` | s-nail | mailutils | /etc/nftban/distros/*.conf |
| `golang` | golang | golang-go | /etc/nftban/distros/*.conf |
| `iproute` | iproute | iproute2 | /etc/nftban/distros/*.conf |
| `polkit` | polkit | policykit-1 | /etc/nftban/distros/*.conf |
| `prometheus` | golang-github-prometheus | prometheus | /etc/nftban/distros/*.conf |
| `node_exporter` | golang-github-prometheus-node-exporter | prometheus-node-exporter | /etc/nftban/distros/*.conf |

**Config files location:** `/etc/nftban/distros/`

**Example distro configs:**
```
/etc/nftban/distros/
├── rocky-9.conf          # Rocky Linux 9
├── rocky-8.conf          # Rocky Linux 8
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
- Repository requirements (EPEL, CRB, etc.)
- Default features

---

## 🔧 Go Module Dependencies

NFTBan Go components use these modules (defined in `go.mod`):

### Direct Dependencies

| Module | Version | Purpose |
|--------|---------|---------|
| `github.com/golang-jwt/jwt/v5` | v5.2.0 | JWT authentication for GUI |
| `github.com/google/nftables` | v0.2.0 | nftables netlink API |
| `github.com/gorilla/mux` | v1.8.1 | HTTP router |
| `github.com/oschwald/maxminddb-golang` | v1.13.1 | GeoIP database reader |
| `github.com/prometheus/client_golang` | v1.19.0 | Prometheus metrics |

### Indirect Dependencies (Auto-included)

| Module | Version | Required By |
|--------|---------|-------------|
| `github.com/josharian/native` | v1.1.0 | nftables |
| `github.com/mdlayher/netlink` | v1.7.2 | nftables |
| `golang.org/x/sys` | v0.21.0 | nftables, netlink |
| `google.golang.org/protobuf` | v1.32.0 | Prometheus |

---

## ✅ Version Requirements

| Component | Minimum | Recommended | Notes |
|-----------|---------|-------------|-------|
| **Linux Kernel** | 4.18 | 5.10+ | For nftables support |
| **nftables** | 0.9.3 | 1.0.0+ | Core requirement |
| **bash** | 4.0 | 5.0+ | For shell scripts |
| **systemd** | 219 | 250+ | Service management |
| **jq** | 1.5 | 1.6+ | JSON processing |
| **Go (build)** | 1.21 | 1.22+ | For GUI build |
| **Suricata** | 6.0 | 7.0+ | IDS integration |
| **Prometheus** | 2.30 | 2.54+ | Metrics (optional) |

---

## 🌐 Supported Distributions

| Distribution | Version | Status | Notes |
|--------------|---------|--------|-------|
| **Debian** | 11 (Bullseye) | ✅ Full | All packages in repos |
| **Debian** | 12 (Bookworm) | ✅ Full | All packages in repos |
| **Ubuntu** | 22.04 LTS | ✅ Full | All packages in repos |
| **Ubuntu** | 24.04 LTS | ✅ Full | All packages in repos |
| **Rocky Linux** | 8, 9 | ⚠️ Partial | Prometheus needs binary install |
| **AlmaLinux** | 8, 9 | ⚠️ Partial | Prometheus needs binary install |
| **CentOS Stream** | 9, 10 | ⚠️ Partial | Prometheus needs binary install |
| **Fedora** | 39, 40 | ✅ Full | All packages in repos |
| **RHEL** | 8, 9 | ⚠️ Partial | Prometheus needs binary install |

---

## ⚠️ Common Issues & Workarounds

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

**Note:** RPM package does this automatically, but manual installs need this step.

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

👉 See **[Firewall-Conflict-Detection](Firewall-Conflict-Detection)** for automatic detection and migration.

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

### Issue 5: Prometheus Binary Installation (RHEL/CentOS)

**Issue:** Prometheus is NOT available in repos for CentOS 9, CentOS 10, RHEL 9, Rocky 9, Alma 9.

**Workaround:**
```bash
cd /tmp

# Download Prometheus
PROM_VER="2.54.1"
wget https://github.com/prometheus/prometheus/releases/download/v${PROM_VER}/prometheus-${PROM_VER}.linux-amd64.tar.gz
tar xzf prometheus-${PROM_VER}.linux-amd64.tar.gz
sudo cp prometheus-${PROM_VER}.linux-amd64/{prometheus,promtool} /usr/local/bin/
sudo chmod +x /usr/local/bin/{prometheus,promtool}

# Download Node Exporter
NODE_VER="1.8.2"
wget https://github.com/prometheus/node_exporter/releases/download/v${NODE_VER}/node_exporter-${NODE_VER}.linux-amd64.tar.gz
tar xzf node_exporter-${NODE_VER}.linux-amd64.tar.gz
sudo cp node_exporter-${NODE_VER}.linux-amd64/node_exporter /usr/local/bin/
sudo chmod +x /usr/local/bin/node_exporter

# Create systemd service
sudo systemctl daemon-reload
```

**Alternative:** Use VictoriaMetrics (available in repos and better performance)

---

## 🚀 Quick Install Commands

### Minimal (Core Only)

```bash
# RHEL/Rocky/Alma
sudo dnf install -y nftables curl jq

# Debian/Ubuntu
sudo apt install -y nftables curl jq
```

### Standard (Core + IDS)

```bash
# RHEL/Rocky/Alma
sudo dnf install -y epel-release
sudo dnf config-manager --set-enabled crb
sudo dnf install -y nftables curl jq suricata suricata-update

# Debian/Ubuntu
sudo apt install -y nftables curl jq suricata python3-suricata-update
```

### Full (Core + IDS + GUI)

```bash
# RHEL/Rocky/Alma
sudo dnf install -y epel-release
sudo dnf config-manager --set-enabled crb
sudo dnf install -y nftables curl jq suricata suricata-update \
                   golang gcc pam-devel polkit

# Debian/Ubuntu
sudo apt install -y nftables curl jq suricata python3-suricata-update \
                   golang-go gcc libpam0g-dev policykit-1 \
                   prometheus prometheus-node-exporter
```

---

## 🔐 Runtime Components

### Polkit (Authorization)

**Purpose:** Allows non-root users to execute privileged operations

**Files installed:**
```
/usr/share/polkit-1/actions/com.nftban.auth.policy
/usr/share/polkit-1/rules.d/60-nftban-cli.rules
/usr/share/polkit-1/rules.d/50-nftban-v030.rules
/etc/polkit-1/rules.d/10-nftban-core.rules
```

**Package:** `polkit` (RHEL) / `policykit-1` (Debian)

### PAM (Authentication)

**Purpose:** GUI login authentication

**Files installed:**
```
/etc/pam.d/nftban-ui
/etc/nftban/allowed-gui-groups
```

**Package:** `pam` + `pam-devel` (RHEL) / `libpam0g` + `libpam0g-dev` (Debian)

### Systemd Services

**Services installed:**
```
/etc/systemd/system/nftban.service
/etc/systemd/system/nftban-sync.timer
/etc/systemd/system/nftban-login-monitor.service
/etc/systemd/system/nftban-ui.service (GUI)
/etc/systemd/system/nftban-ui-auth.socket (GUI)
```

---

## 🔄 Feature to Package Mapping

| Feature | Required Packages | Optional |
|---------|------------------|----------|
| **IP Banning** | nftables, jq | - |
| **Feed Downloads** | curl, jq | wget |
| **GeoIP Lookup** | Go binary (built-in) | - |
| **Login Monitor** | systemd, jq | mail (alerts) |
| **Suricata IDS** | suricata, suricata-update | - |
| **CLI** | bash, jq, nftables | - |
| **GUI** | golang, PAM, polkit, systemd | prometheus |
| **Metrics** | prometheus, node_exporter | grafana |
| **Email Alerts** | mail (s-nail/mailutils) | - |

---

## 🔍 Prerequisite Checks

### Firewall Conflicts (Critical)

Before installation, NFTBan checks for conflicting firewalls:

**Detected Firewalls:**
- ✗ `firewalld` (RHEL/CentOS/Fedora default)
- ✗ `iptables` service (legacy systems)
- ✗ `ufw` (Ubuntu/Debian default)

**Action Required:** All conflicting firewalls must be disabled before installation.

👉 See **[Firewall-Conflict-Detection](Firewall-Conflict-Detection)** for automatic detection and migration.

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

## 🎓 Best Practices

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

**Note:** RPM package does this automatically, but it's good practice for manual installs.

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
| fail2ban-server | ✅ | ❌ | Removed (v1.0 → Built-in Login Monitor) |
| newt | ✅ | ❌ | Removed (CLI improved) |
| logrotate | ✅ Recommends | ✅ Recommends | Log rotation |

**Key Changes:**
- ❌ **Removed:** fail2ban-server (replaced with built-in Login Monitor)
- ❌ **Removed:** newt (TUI removed, improved CLI)
- ✅ **Repository Setup:** Now automated in RPM %post

---

## 📚 Related Documentation

- **[Firewall-Conflict-Detection](Firewall-Conflict-Detection)** - Automatic conflict detection and migration
- **[Mode-1-CLI-Only-Installation](Mode-1-CLI-Only-Installation)** - Lightweight setup
- **[Mode-2-GUI-Prometheus-Installation](Mode-2-GUI-Prometheus-Installation)** - Full setup
- **[Go-Build-Requirements](Go-Build-Requirements)** - Building from source
- **[FHS-Compliance](FHS-Compliance)** - Directory structure
- **[Configuration-Reference](Configuration-Reference)** - Runtime configuration

---

## 📝 Summary

✅ **Package Manager Installs:**
- All core dependencies (nftables, systemd, bash, etc.)
- Standard Unix tools (grep, sed, tar, etc.)
- 20+ dependencies declared and enforced

✅ **RPM Package Automatically:**
- Installs EPEL repository
- Enables CRB/PowerTools repository
- Disables testing repositories
- Checks for firewall conflicts
- Removes manual Go installations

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
