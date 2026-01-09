# NFTBan Installation Guide

**Complete installation guide for NFTBan - from prerequisites to production deployment**

**Version:** 1.0.0 | **Date:** December 2025

---

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
  - [System Requirements](#system-requirements)
  - [Package Dependencies](#package-dependencies)
  - [DNS and Network Requirements](#dns-and-network-requirements)
  - [Repository Configuration](#repository-configuration)
  - [Go Build Requirements](#go-build-requirements)
  - [Firewall Conflict Detection](#firewall-conflict-detection)
- [Choose Installation Mode](#choose-installation-mode)
  - [Mode Comparison](#mode-comparison)
  - [Decision Flow Chart](#decision-flow-chart)
  - [Resource Requirements](#resource-requirements)
- [Mode 1: CLI-Only Installation](#mode-1-cli-only-installation)
  - [Mode 1 Prerequisites](#mode-1-prerequisites)
  - [Mode 1 Installation Steps](#mode-1-installation-steps)
  - [Mode 1 Verification](#mode-1-verification)
  - [Mode 1 Configuration](#mode-1-configuration)
  - [Mode 1 Common Operations](#mode-1-common-operations)
- [Mode 2: GUI + Metrics Installation](#mode-2-gui--prometheus-installation)
  - [Mode 2 Prerequisites](#mode-2-prerequisites)
  - [Mode 2 Installation Steps](#mode-2-installation-steps)
  - [Mode 2 Verification](#mode-2-verification)
  - [Mode 2 Configuration](#mode-2-configuration)
  - [Web GUI Features](#web-gui-features)
  - [Metrics and Monitoring](#metrics-and-monitoring)
- [Post-Installation](#post-installation)
  - [Security Best Practices](#security-best-practices)
  - [Performance Optimization](#performance-optimization)
  - [Upgrading Between Modes](#upgrading-between-modes)
- [Troubleshooting](#troubleshooting)
  - [Prerequisites Issues](#prerequisites-issues)
  - [Installation Issues](#installation-issues)
  - [Mode 1 Issues](#mode-1-issues)
  - [Mode 2 Issues](#mode-2-issues)
  - [DNS Issues](#dns-issues)
  - [Repository Issues](#repository-issues)
- [Additional Resources](#additional-resources)

---

## Overview

NFTBan is a modern, modular firewall management system built on nftables. This comprehensive guide covers everything from prerequisites to production deployment for both installation modes.

### What NFTBan Provides

- **Native nftables integration** - Modern Linux firewall management
- **Login monitoring and alerts** - Built-in SSH brute force detection
- **Threat intelligence feeds** - Automatic blocking of known bad actors
- **Geographic blocking (GeoIP)** - Block entire countries
- **Port scan detection** - Automatic detection and banning
- **DDoS protection** - Rate limiting and connection tracking
- **CLI and optional Web GUI** - Flexible management options
- **Prometheus metrics support** - Complete observability

### Installation Modes

NFTBan offers two installation modes:

1. **Mode 1: CLI-Only** - Lightweight installation (50-100MB RAM, CLI management)
2. **Mode 2: GUI + Metrics** - Full-featured (200-300MB RAM, Web GUI + monitoring)

Both modes provide the same security features - the difference is what's installed and enabled by default.

---

## Prerequisites

Before installing NFTBan, ensure your system meets the following requirements and has all necessary dependencies installed.

### System Requirements

#### Minimum Requirements

| Component | Mode 1 (CLI-Only) | Mode 2 (GUI + Prometheus) |
|-----------|-------------------|---------------------------|
| **OS** | RHEL/Rocky/Alma 8+, Fedora 38+, Debian 11+, Ubuntu 22.04+ | Same |
| **RAM** | 512MB minimum, 1GB recommended | 2GB minimum, 4GB recommended |
| **Disk** | 100MB free space | 500MB free space |
| **CPU** | Any x86_64 processor | 2+ cores recommended |
| **Root Access** | Required | Required |
| **Go (build)** | Not required | Go 1.21+ required |

#### Version Requirements

| Component | Minimum | Recommended | Notes |
|-----------|---------|-------------|-------|
| **Linux Kernel** | 4.18 | 5.10+ | For nftables support |
| **nftables** | 0.9.3 | 1.0.0+ | Core requirement |
| **bash** | 4.0 | 5.0+ | For shell scripts |
| **systemd** | 219 | 250+ | Service management |
| **jq** | 1.5 | 1.6+ | JSON processing |
| **Go (build)** | 1.21 | 1.22+ | For GUI build (Mode 2 only) |
| **Suricata** | 6.0 | 7.0+ | IDS integration (Mode 2 only) |
| **Prometheus** | 2.30 | 2.54+ | Metrics (Mode 2 only) |

#### Supported Distributions

| Distribution | Version | Status | Notes |
|--------------|---------|--------|-------|
| **Debian** | 11 (Bullseye) | ✅ Full | All packages in repos |
| **Debian** | 12 (Bookworm) | ✅ Full | All packages in repos |
| **Debian** | 13 (Trixie) | ✅ Full | All packages in repos |
| **Ubuntu** | 22.04 LTS | ✅ Full | All packages in repos |
| **Ubuntu** | 24.04 LTS | ✅ Full | All packages in repos |
| **Rocky Linux** | 8, 9 | ⚠️ Partial | Prometheus needs binary install |
| **AlmaLinux** | 8, 9 | ⚠️ Partial | Prometheus needs binary install |
| **CentOS Stream** | 9, 10 | ⚠️ Partial | Prometheus needs binary install |
| **Fedora** | 39, 40 | ✅ Full | All packages in repos |
| **RHEL** | 8, 9 | ⚠️ Partial | Prometheus needs binary install |

---

### Package Dependencies

NFTBan requires specific system packages to function correctly. These are organized by installation profile.

#### Installation Profiles

| Profile | Required Packages | Use Case |
|---------|------------------|----------|
| **Core Only** | nftables, curl, jq, bash, systemd | Basic firewall |
| **+ IDS** | + suricata, suricata-update | Intrusion detection |
| **+ Monitoring** | + prometheus, node_exporter | Metrics & dashboards |
| **+ GUI** | + PAM, golang, polkit | Web interface |
| **Full** | All of the above | Complete system |

#### Profile A: Core Installation (Minimal)

**Use case:** Servers that just need IP blocking, no GUI

##### Package List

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

##### Installation Commands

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

#### Profile B: IDS Integration (Core + Suricata)

**Use case:** Servers needing advanced threat detection

##### Additional Packages

| Package | RHEL/Rocky/Alma | Debian/Ubuntu | Purpose |
|---------|-----------------|---------------|---------|
| **suricata** | suricata | suricata | IDS engine |
| **suricata-update** | suricata-update | python3-suricata-update | Rule updates |

##### Repository Requirements

**RHEL Family:** Requires **EPEL** repository (automatically configured by RPM package)

##### Installation Commands

```bash
# RHEL/Rocky/Alma/CentOS
sudo dnf install -y epel-release
sudo dnf install -y suricata suricata-update

# Debian/Ubuntu (no extra repos needed)
sudo apt install -y suricata python3-suricata-update
```

#### Profile C: Monitoring (Core + Prometheus)

**Use case:** Need dashboards and metrics

##### Additional Packages

| Package | RHEL/Rocky/Alma | Debian/Ubuntu | Purpose |
|---------|-----------------|---------------|---------|
| **prometheus** | golang-github-prometheus* | prometheus | Metrics database |
| **node_exporter** | golang-github-prometheus-node-exporter* | prometheus-node-exporter | System metrics |

**\*RHEL/CentOS Note:** Prometheus is **NOT available** in standard repos for CentOS 9/10, RHEL 9, Rocky 9, Alma 9. See [Prometheus Binary Installation](#prometheus-binary-installation-rhelcentos) section.

##### Installation Commands

```bash
# Fedora only (Prometheus available in repos)
sudo dnf install -y golang-github-prometheus golang-github-prometheus-node-exporter

# Debian/Ubuntu
sudo apt install -y prometheus prometheus-node-exporter

# RHEL/Rocky/Alma/CentOS - See binary installation section
```

#### Profile D: GUI (Full Installation)

**Use case:** Complete management with web interface

##### Additional Packages

| Package | RHEL/Rocky/Alma | Debian/Ubuntu | Purpose | Type |
|---------|-----------------|---------------|---------|------|
| **golang** | golang | golang-go | Build Go binaries | BUILD |
| **gcc** | gcc | gcc | CGO compilation | BUILD |
| **pam-devel** | pam-devel | libpam0g-dev | PAM headers | BUILD |
| **pam** | pam | libpam0g | Authentication | RUNTIME |

**Note:** polkit already included in Profile A (Core)

##### Installation Commands

```bash
# RHEL/Rocky/Alma/CentOS
sudo dnf install -y golang gcc pam-devel pam

# Debian/Ubuntu
sudo apt install -y golang-go gcc libpam0g-dev libpam0g
```

#### Package Name Mapping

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
├── debian-13.conf        # Debian 13
└── ubuntu-24.04.conf     # Ubuntu 24.04
```

**Each config defines:**
- Package manager commands
- Package names for this distro
- Service names
- File paths
- Repository requirements (EPEL, CRB, etc.)
- Default features

#### Go Module Dependencies

NFTBan Go components use these modules (defined in `go.mod`):

##### Direct Dependencies

| Module | Version | Purpose |
|--------|---------|---------|
| `github.com/golang-jwt/jwt/v5` | v5.2.0 | JWT authentication for GUI |
| `github.com/google/nftables` | v0.2.0 | nftables netlink API |
| `github.com/gorilla/mux` | v1.8.1 | HTTP router |
| `github.com/oschwald/maxminddb-golang` | v1.13.1 | GeoIP database reader |
| `github.com/prometheus/client_golang` | v1.19.0 | Prometheus metrics |

##### Indirect Dependencies (Auto-included)

| Module | Version | Required By |
|--------|---------|-------------|
| `github.com/josharian/native` | v1.1.0 | nftables |
| `github.com/mdlayher/netlink` | v1.7.2 | nftables |
| `golang.org/x/sys` | v0.21.0 | nftables, netlink |
| `google.golang.org/protobuf` | v1.32.0 | Prometheus |

---

### DNS and Network Requirements

#### Critical: DNS is Required

**Many NFTBan features require working DNS resolution** to download external resources:
- ✅ **Cloudflare** - Downloads IP ranges from cloudflare.com
- ✅ **Threat Feeds** - Downloads from spamhaus.org, greensnow.co, etc.
- ✅ **GeoBan** - Downloads country IPs from ipdeny.com
- ✅ **GeoIP Updates** - Downloads MaxMind database

**If DNS is broken, these features SILENTLY FAIL.**

#### DNS Health Check

NFTBan includes a **DNS Health Check** that:
1. ✅ Checks if `/etc/resolv.conf` exists
2. ✅ Counts configured nameservers
3. ✅ Tests DNS resolution with common domains
4. ✅ Analyzes IPv4 vs IPv6 DNS servers
5. ✅ **Provides clear warnings when DNS is broken**
6. ✅ **Offers to fix DNS automatically** (with user permission)

##### Check DNS Status

```bash
nftban health check

# Output includes:
# [INFO] DNS: Checking DNS resolution...
# [WARN] DNS: Only 0 nameservers configured in /etc/resolv.conf
# [FAIL] DNS: Cannot resolve cloudflare.com
# [FAIL] DNS: Cannot resolve google.com
#
# ⚠️  DNS RESOLUTION IS BROKEN
#
# This will cause failures in:
#   - Cloudflare IP updates
#   - Threat feed downloads
#   - GeoBan country downloads
#   - GeoIP database updates
#
# Run: nftban health fix-dns
```

##### Auto-fix DNS

```bash
nftban health fix-dns

# Adds reliable DNS servers to /etc/resolv.conf:
#   nameserver 1.1.1.1       # Cloudflare DNS
#   nameserver 8.8.8.8       # Google DNS
#   nameserver 2606:4700:4700::1111  # Cloudflare IPv6
```

##### Auto-heal Mode

```bash
nftban health check --auto-heal

# Automatically fixes DNS if broken
# No user interaction required
```

#### Manual DNS Fix

##### Step 1: Check Current DNS

```bash
cat /etc/resolv.conf

# Should see lines like:
# nameserver 8.8.8.8
# nameserver 1.1.1.1
```

##### Step 2: Test DNS Resolution

```bash
# Test with dig
dig cloudflare.com

# Test with nslookup
nslookup cloudflare.com

# Test with host
host cloudflare.com

# If ALL fail → DNS is broken
```

##### Step 3: Add Reliable DNS Servers

**Temporary Fix (until reboot):**
```bash
echo "nameserver 1.1.1.1" >> /etc/resolv.conf
echo "nameserver 8.8.8.8" >> /etc/resolv.conf
```

**Permanent Fix (Rocky Linux / CentOS / RHEL):**
```bash
# Edit NetworkManager connection
nmcli con mod <connection-name> ipv4.dns "1.1.1.1 8.8.8.8"
nmcli con mod <connection-name> ipv6.dns "2606:4700:4700::1111"
nmcli con up <connection-name>

# Find connection name:
nmcli con show
```

**Permanent Fix (Ubuntu / Debian with systemd-resolved):**
```bash
# Edit /etc/systemd/resolved.conf
[Resolve]
DNS=1.1.1.1 8.8.8.8
FallbackDNS=2606:4700:4700::1111

# Restart
systemctl restart systemd-resolved
```

**Permanent Fix (Old systems with /etc/resolv.conf):**
```bash
# Make it immutable so NetworkManager doesn't overwrite
chattr +i /etc/resolv.conf

# Or configure NetworkManager to not manage DNS:
echo "dns=none" >> /etc/NetworkManager/NetworkManager.conf
systemctl restart NetworkManager
```

##### Step 4: Verify Fix

```bash
# Test resolution
dig cloudflare.com

# Should see:
# ;; ANSWER SECTION:
# cloudflare.com.  60  IN  A  104.16.132.229

# Test with NFTBan
nftban health check

# Should see:
# [PASS] DNS: 2 nameservers configured
# [PASS] DNS: Can resolve cloudflare.com
# [PASS] DNS: Can resolve google.com
```

#### Recommended DNS Servers

##### Cloudflare DNS (Recommended)

**Best for:** Privacy, speed, reliability
**IPv4:** 1.1.1.1, 1.0.0.1
**IPv6:** 2606:4700:4700::1111, 2606:4700:4700::1001

**Pros:**
- ✅ Fastest (usually)
- ✅ Privacy-focused (no logging)
- ✅ Anycast (routes to nearest server)
- ✅ Supports DoH/DoT
- ✅ Free

**Cons:**
- ⚠️ Blocks some malware/phishing domains (configurable)

##### Google Public DNS

**Best for:** Reliability, compatibility
**IPv4:** 8.8.8.8, 8.8.4.4
**IPv6:** 2001:4860:4860::8888, 2001:4860:4860::8844

**Pros:**
- ✅ Extremely reliable
- ✅ High availability (99.99%+)
- ✅ Works everywhere
- ✅ Free

**Cons:**
- ⚠️ Google logs queries (privacy concern)

##### Quad9 DNS (Security-Focused)

**Best for:** Security, malware blocking
**IPv4:** 9.9.9.9, 149.112.112.112
**IPv6:** 2620:fe::fe, 2620:fe::9

**Pros:**
- ✅ Blocks malware/phishing domains
- ✅ Privacy-focused
- ✅ Free

**Cons:**
- ⚠️ Slower than Cloudflare/Google
- ⚠️ Blocks some domains (could break things)

---

### Repository Configuration

#### RHEL Family (Rocky, AlmaLinux, CentOS, RHEL)

NFTBan requires **EPEL** and **CRB/PowerTools** repositories for dependencies.

##### Automatic Setup (RPM Package)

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

##### Manual Setup (if needed)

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

##### Required Packages from EPEL

- `suricata` - IDS engine (Mode 2 only)
- `suricata-update` - Suricata rules updater
- Additional packages for Mode 2 deployments

#### Fedora

**No additional repositories needed** - all packages available in default repos.

```bash
sudo dnf install nftban
```

#### Debian / Ubuntu

**No additional repositories needed** - all packages available in default repos.

```bash
sudo apt update
sudo apt install nftban
```

#### Repository Requirements Table

| Distribution | Additional Repos Needed | Auto-Setup |
|--------------|------------------------|------------|
| Rocky/AlmaLinux | EPEL + CRB | ✅ RPM %post |
| CentOS Stream | EPEL + CRB | ✅ RPM %post |
| RHEL | EPEL + CRB | ✅ RPM %post |
| Fedora | None | N/A |
| Debian/Ubuntu | None | N/A |

---

### Go Build Requirements

**Note:** Go build requirements only apply to **Mode 2** installations with Web GUI.

NFTBan Mode 2 requires **2 Go binaries**:

1. **nftban-core** - Core operations (ban, unban, geoip, feeds)
2. **nftban-ui** - Web GUI HTTP server (port 3940)

All binaries are located in `/home/gituser/github/nftban/cmd/`

#### Prerequisites for Go Build

##### System Requirements
- **Go 1.21+** (tested with 1.21.6)
- **GCC** (for CGO compilation - PAM authentication)
- **PAM development headers** (`pam-devel` package)
- **Root access** for installation

##### Install Go

```bash
# Check if Go is installed
go version

# If not, install Go 1.21+
curl -OL https://go.dev/dl/go1.21.6.linux-amd64.tar.gz
rm -rf /usr/local/go
tar -C /usr/local -xzf go1.21.6.linux-amd64.tar.gz

# Add to PATH
echo 'export PATH=$PATH:/usr/local/go/bin' >> /etc/profile
source /etc/profile

# Verify
go version
# Should output: go version go1.21.6 linux/amd64
```

##### Install Build Dependencies

```bash
# RHEL/Rocky/AlmaLinux
dnf install -y gcc pam-devel

# Fedora
dnf install -y gcc pam-devel

# Debian/Ubuntu (if needed)
apt-get install -y gcc libpam0g-dev
```

#### Component 1: nftban-core (Core Operations)

**Purpose:** Core functionality - ban, unban, geoip lookups, feed processing

**Source:** `/home/gituser/github/nftban/cmd/nftban-core/`

**Version:** 1.0.x

**Type:** CLI tool (no daemon)

##### Features

- **Ban/Unban operations** - Add/remove IPs from blacklist
- **GeoIP lookups** - Fast in-memory MaxMind database
- **Feed processing** - Optimized threat feed parsing
- **IP validation** - IPv4/IPv6 support
- **Set management** - nftables set operations

##### Build Command

```bash
cd /home/gituser/github/nftban

# Build nftban-core
go build -o /usr/lib/nftban/bin/nftban-core ./cmd/nftban-core

# Verify binary
/usr/lib/nftban/bin/nftban-core --version
```

#### Component 2: nftban-ui (Web GUI)

**Purpose:** HTTP web interface for NFTBan management

**Source:** `/home/gituser/github/nftban/cmd/nftban-ui/`

**Version:** 1.0.x

**Port:** **3940** (HTTP, configurable)

##### Features

- **PAM Authentication** (uses system users)
- **JWT session management**
- **Modern web UI** (embedded static files)
- **REST API** (50+ endpoints)
- **Prometheus metrics** (internal exporter)
- **TLS required** (HTTPS only)
- **Security hardening** (systemd)

##### Build Command

```bash
cd /home/gituser/github/nftban

# Build nftban-ui
go build -o /usr/sbin/nftban-ui ./cmd/nftban-ui

# Verify binary
/usr/sbin/nftban-ui --version
```

##### Build with Metadata (Production)

```bash
# Build with version info
VERSION="0.6.1"
GIT_COMMIT=$(git rev-parse --short HEAD 2>/dev/null || echo "dev")
BUILD_DATE=$(date -u +%Y-%m-%dT%H:%M:%SZ)

go build \
  -ldflags "-X main.Version=${VERSION} -X main.GitCommit=${GIT_COMMIT} -X main.BuildDate=${BUILD_DATE}" \
  -o /usr/sbin/nftban-ui \
  ./cmd/nftban-ui
```

##### Configuration File

Create `/etc/nftban/ui.conf`:

```bash
# NFTBan Web GUI Configuration

# HTTPS server settings
PORT=3940
TLS_CERT=/etc/nftban/ssl/cert.pem
TLS_KEY=/etc/nftban/ssl/key.pem

# Authentication
JWT_SECRET=CHANGE_ME_IN_PRODUCTION
SESSION_TIMEOUT=60

# Security
IP_WHITELIST_FILE=/etc/nftban/ui-whitelist.conf
AUDIT_LOG_FILE=/var/log/nftban/ui-access.log
REQUIRED_GROUP=nftban-cli  # Web GUI requires nftban-cli group
BLOCK_ROOT_LOGIN=true
MAX_LOGIN_ATTEMPTS=5
LOCKOUT_DURATION=15
```

##### Generate TLS Certificates

```bash
# Create SSL directory
mkdir -p /etc/nftban/ssl

# Option 1: Self-signed certificate (for testing)
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/nftban/ssl/key.pem \
  -out /etc/nftban/ssl/cert.pem \
  -subj "/C=US/ST=State/L=City/O=Organization/CN=nftban.local"

# Option 2: Let's Encrypt (production)
# Use certbot or acme.sh to get real certificate
# Then symlink to /etc/nftban/ssl/

# Set permissions
chmod 600 /etc/nftban/ssl/key.pem
chmod 644 /etc/nftban/ssl/cert.pem
chown nftban:nftban /etc/nftban/ssl/*
```

##### Systemd Service

File: `/etc/systemd/system/nftban-ui.service`

```ini
[Unit]
Description=NFTBan Web GUI Server
Documentation=https://github.com/itcmsgr/nftban
After=network-online.target nftables.service polkit.service
Wants=network-online.target

[Service]
Type=simple
User=nftban
Group=nftban
WorkingDirectory=/var/lib/nftban
ExecStart=/usr/sbin/nftban-ui --config /etc/nftban/ui.conf
Restart=on-failure
RestartSec=10

# Security hardening
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/log/nftban /var/lib/nftban
ProtectKernelTunables=true
ProtectKernelModules=true
ProtectControlGroups=true
RestrictRealtime=true
RestrictNamespaces=true
LockPersonality=true
MemoryDenyWriteExecute=true
RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6
SystemCallFilter=@system-service
SystemCallArchitectures=native

# Resource limits
CPUQuota=200%
MemoryMax=512M
TasksMax=100

# Environment variables (safety limits)
Environment="NFTBAN_GOMAXPROCS=2"
Environment="NFTBAN_MAX_CONCURRENT_CONNS=100"
Environment="NFTBAN_REQUEST_TIMEOUT_SEC=30"
Environment="NFTBAN_MAX_REQUEST_BODY_MB=10"
Environment="NFTBAN_MAX_MEMORY_BYTES=536870912"
Environment="NFTBAN_MAX_MEMORY_PERCENT=20"

[Install]
WantedBy=multi-user.target
```

##### Enable and Start

```bash
# Install service
systemctl daemon-reload
systemctl enable nftban-ui
systemctl start nftban-ui

# Check status
systemctl status nftban-ui

# Check logs
journalctl -u nftban-ui -f
```

##### Access Web GUI

```bash
# Access via HTTPS (port 3940, NOT 8080!)
https://YOUR_SERVER_IP:3940

# Default login: use system PAM users (e.g., your regular user account)
# User must be in 'nftban-cli' group
```

##### Create Web Users

```bash
# Add users to nftban-cli group for Web GUI access
sudo usermod -aG nftban-cli your_username

# Verify membership
id your_username

# Set password if not already set
passwd your_username

# User must log out and back in for group to take effect
```

#### Go Components Summary

| Component | Type | Location | Purpose | Required For |
|-----------|------|----------|---------|--------------|
| **nftban-core** | CLI Tool | `/usr/lib/nftban/bin/` | Ban, unban, geoip, feeds | Mode 1 & 2 |
| **nftban-ui** | Service | `/usr/sbin/` | Web GUI (port 3940) | Mode 2 only |

**Key Points:**
- **nftban-core** is ALWAYS required (both modes)
- **nftban-ui** is ONLY for Mode 2 (GUI + Prometheus)
- All geoip and feed operations are in nftban-core (no separate binaries)

---

### Firewall Conflict Detection

#### Critical: NFTBan Cannot Coexist with Other Firewalls

NFTBan uses nftables and **cannot coexist** with other firewall systems. Before installing:
- **Disable firewalld** if running (RHEL/CentOS/Fedora)
- **Disable iptables service** if running
- **Disable ufw** if running (Ubuntu/Debian)

#### Detected Conflicting Firewalls

**NFTBan checks for:**
- ✗ `firewalld` (RHEL/CentOS/Fedora default)
- ✗ `iptables` service (legacy systems)
- ✗ `ufw` (Ubuntu/Debian default)

**Action Required:** All conflicting firewalls must be disabled before installation.

#### Automatic Conflict Detection

**RPM Installation (RHEL/CentOS/Fedora):**
```bash
# RPM %post script checks for conflicts BEFORE installation
# If found, installation is BLOCKED with error message
```

**DEB Installation (Debian/Ubuntu):**
```bash
# DEB postinst script checks for conflicts BEFORE configuration
# If found, installation is BLOCKED with error message
```

**Manual Installation (install.sh):**
```bash
# install.sh checks for conflicts and offers to auto-fix
# Interactive prompt to disable conflicting firewalls
```

#### Manual Conflict Resolution

**Disable firewalld:**
```bash
# Check if running
systemctl is-active firewalld

# Disable if active
sudo systemctl stop firewalld
sudo systemctl disable firewalld

# Verify
systemctl is-active firewalld  # Should output: inactive
```

**Disable iptables service:**
```bash
# Check if running
systemctl is-active iptables

# Disable if active
sudo systemctl stop iptables
sudo systemctl disable iptables

# Verify
systemctl is-active iptables  # Should output: inactive
```

**Disable ufw (Ubuntu/Debian):**
```bash
# Check if running
systemctl is-active ufw

# Disable if active
sudo systemctl stop ufw
sudo systemctl disable ufw
sudo ufw disable

# Verify
systemctl is-active ufw  # Should output: inactive
```

#### Verify nftables Support

**Before installing NFTBan:**
```bash
# Check kernel module
lsmod | grep nf_tables

# Check userspace tool
nft --version

# Should output: nftables v1.0.0 or higher
```

---

## Choose Installation Mode

Use this guide to select the right installation mode for your infrastructure.

### Mode Comparison

**IMPORTANT:** Both modes give you access to ALL features. The difference is what's **installed by default** and **enabled automatically**.

| Feature | Mode 1: CLI-Only | Mode 2: GUI + Metrics |
|---------|------------------|--------------------------|
| **NFTables Firewall** | ✅ Installed | ✅ Installed |
| **nftban-core Binary** | ✅ Installed | ✅ Installed |
| **CLI Commands (44)** | ✅ All available | ✅ All available |
| **Login Monitoring** | 🔧 Available (enable when needed) | ✅ Auto-enabled |
| **Threat Feeds** | 🔧 Available (enable when needed) | ✅ Auto-enabled |
| **Portscan Detection** | 🔧 Available (enable when needed) | ✅ Auto-enabled |
| **DDoS Protection** | 🔧 Available (enable when needed) | ✅ Auto-enabled |
| **Geographic Blocking** | 🔧 Available (enable when needed) | ✅ Auto-enabled |
| **Suricata IDS** | 🔧 Install separately if needed | ✅ Installed & configured |
| **Web GUI (nftban-ui)** | 🔧 Install separately if needed | ✅ Installed & enabled |
| **Prometheus Metrics** | 🔧 Install separately if needed | ✅ Installed & enabled |
| **Grafana Dashboards** | 🔧 Install separately if needed | ✅ Pre-configured |
| **Default RAM Usage** | ~50MB | ~200MB |
| **Default CPU Usage** | Minimal | Moderate |
| **Default Disk Space** | ~100MB | ~500MB |

**Legend:**
- ✅ = Installed and auto-enabled by default
- 🔧 = Available via CLI commands (install/enable when you need it)

#### Mode 1: CLI-Only

**Choose this if:**
- ✅ You have limited resources (1GB RAM or less)
- ✅ You want minimal initial footprint
- ✅ You prefer command-line management
- ✅ You want to enable features only when needed
- ✅ You're running a small website or service
- ✅ You want maximum control over what's installed

**What's installed by default:**
- **nftban-core** binary (Go-based: ban, unban, geoip, feeds)
- NFTables firewall base configuration
- Complete CLI (44 commands)
- Configuration management tools
- Health check and diagnostics

**What you can enable when needed:**
```bash
# Enable individual features as you need them:
nftban login enable          # Login monitoring
nftban feeds enable          # Threat intelligence feeds
nftban portscan enable       # Port scan detection
nftban ddos enable           # DDoS protection
nftban geoban block CN RU    # Geographic blocking

# Install optional components when you're ready:
nftban suricata install      # Deep packet inspection
nftban gui enable            # Web interface

# Enable metrics (choose your stack):
nftban metrics enable                              # Prometheus (default)
nftban metrics enable --agent=vmagent --storage=vm-local  # VictoriaMetrics
```

**Key advantage:** Start minimal, grow as needed. No resource waste on unused features.

**Typical Use Cases:**
- Personal VPS hosting
- Small business websites
- Development servers
- Budget-constrained environments
- Embedded systems or edge devices

#### Mode 2: GUI + Metrics

**Choose this if:**
- ✅ You have adequate resources (2GB+ RAM)
- ✅ You want everything enabled from day one
- ✅ You need monitoring and metrics out-of-the-box
- ✅ You use Prometheus/Grafana/VictoriaMetrics infrastructure
- ✅ You manage production servers
- ✅ You prefer web interface over CLI
- ✅ You need immediate visibility and reporting

**What's installed AND auto-enabled:**

**Core (same as Mode 1):**
- NFTables firewall + nftban-core binary
- Complete CLI (44 commands)
- All protection modules available

**Additional components (pre-installed & configured):**
- **Web GUI** (nftban-ui - port 3940)
  - Visual dashboard with real-time stats
  - Configuration management interface
  - Log viewer and search
  - Block/unblock operations
  - REST API for automation
  - Multi-user PAM authentication

- **Metrics Collection** (choose one):
  - Prometheus (default, port 9090)
  - VictoriaMetrics (10x compression, port 8428)
  - Remote backend (Grafana Cloud, Mimir, etc.)
  - NFTBan Pro (managed metrics + insights)

- **Suricata IDS** (deep packet inspection)
  - Advanced threat detection
  - Protocol analysis
  - IDS-based scoring and banning
  - Weekly rule updates

- **Monitoring Stack Ready**
  - Pre-built Grafana dashboards
  - Alert rule templates
  - Historical data retention

**Typical Use Cases:**
- Production web servers
- Enterprise environments
- Managed hosting providers
- Security-focused deployments
- Servers with existing Prometheus/Grafana
- Multi-server management

### Decision Flow Chart

```
Do you have 2GB+ RAM?
├─ No → Choose Mode 1 (CLI-Only)
└─ Yes
    │
    Do you need web GUI or monitoring?
    ├─ No → Choose Mode 1 (CLI-Only)
    └─ Yes
        │
        Do you already use Prometheus/Grafana?
        ├─ Yes → Choose Mode 2 (GUI + Prometheus)
        └─ No
            │
            Are you willing to set up monitoring?
            ├─ Yes → Choose Mode 2 (GUI + Prometheus)
            └─ No → Choose Mode 1 (CLI-Only)
```

### Resource Requirements

#### Mode 1: CLI-Only
```
RAM:         50-100 MB
CPU:         < 1% average
Disk:        100 MB
Network:     Minimal (feed updates)
Processes:   5-8
```

#### Mode 2: GUI + Metrics
```
RAM:         200-300 MB
CPU:         2-5% average
Disk:        500 MB
Network:     Moderate (metrics scraping)
Processes:   12-15
```

### Can I Switch Modes Later?

**Yes! Modes are just installation presets. You can add/remove components anytime.**

#### Add Components to Mode 1 (Upgrade)
```bash
# Add any component when you need it:
nftban gui enable              # Install web interface
nftban suricata install        # Install Suricata IDS
nftban metrics enable          # Enable Prometheus

# Or enable protection modules:
nftban login enable            # Login monitoring
nftban feeds enable            # Threat feeds
nftban portscan enable         # Port scan detection
```

#### Remove Components from Mode 2 (Downgrade)
```bash
# Disable any component to save resources:
nftban gui disable             # Remove web interface
nftban suricata disable        # Disable Suricata IDS
nftban metrics disable         # Disable metrics

# Or disable protection modules:
nftban login disable           # Turn off login monitoring
nftban feeds disable           # Stop threat feeds
```

**Important:** The core firewall (nftban-core + nftables) always remains active. You're just adding/removing features on top.

### Recommendations by Server Type

#### VPS / Cloud Server (1GB RAM)
👉 **Mode 1: CLI-Only**
- Minimal overhead
- All protection features
- Command-line management

#### VPS / Cloud Server (2GB+ RAM)
👉 **Mode 2: GUI + Metrics**
- Full monitoring capability
- Web interface convenience
- Better long-term visibility

#### Dedicated Server
👉 **Mode 2: GUI + Metrics**
- Ample resources available
- Justify investment with monitoring
- Easier management

#### Embedded / Edge Device
👉 **Mode 1: CLI-Only**
- Resource constraints critical
- No need for GUI on edge devices
- Minimal footprint

#### Production Web Server
👉 **Mode 2: GUI + Metrics**
- Monitoring is essential
- Quick incident response via GUI
- Integration with existing observability stack

---

## Mode 1: CLI-Only Installation

### Mode 1 Prerequisites

#### System Requirements
- **OS:** RHEL/Rocky/AlmaLinux 8+, Fedora 38+, Debian 11+, Ubuntu 22.04+
- **RAM:** 512MB minimum, 1GB recommended
- **Disk:** 100MB free space
- **CPU:** Any x86_64 processor
- **Root access**

#### Firewall Conflicts
NFTBan uses nftables and **cannot coexist** with other firewall systems. Before installing:
- **Disable firewalld** if running (RHEL/CentOS/Fedora)
- **Disable iptables service** if running
- **Disable ufw** if running (Ubuntu/Debian)

👉 **[See Firewall Conflict Detection section](#firewall-conflict-detection)** for automatic detection and migration instructions.

#### Network Requirements
- Outbound HTTPS (443) for feed updates
- SSH access for management
- SMTP for email alerts (optional)

#### Package Dependencies

**Core packages needed:**
- nftables, curl, jq, bash, systemd

See **[Package Dependencies section](#package-dependencies)** for complete list.

### Mode 1 Installation Steps

#### Step 1: Download and Install Package

##### Debian 13 (Trixie)

```bash
wget https://github.com/itcmsgr/nftban/releases/latest/download/nftban-debian13-amd64.deb
sudo apt update && sudo apt install -y ./nftban-debian13-amd64.deb
```

##### Debian 12 (Bookworm)

```bash
wget https://github.com/itcmsgr/nftban/releases/latest/download/nftban-debian12-amd64.deb
sudo apt update && sudo apt install -y ./nftban-debian12-amd64.deb
```

##### Debian 11 (Bullseye)

```bash
wget https://github.com/itcmsgr/nftban/releases/latest/download/nftban-debian11-amd64.deb
sudo apt update && sudo apt install -y ./nftban-debian11-amd64.deb
```

##### Ubuntu 24.04 LTS

```bash
wget https://github.com/itcmsgr/nftban/releases/latest/download/nftban-ubuntu24.04-amd64.deb
sudo apt update && sudo apt install -y ./nftban-ubuntu24.04-amd64.deb
```

##### Ubuntu 22.04 LTS

```bash
wget https://github.com/itcmsgr/nftban/releases/latest/download/nftban-ubuntu22.04-amd64.deb
sudo apt update && sudo apt install -y ./nftban-ubuntu22.04-amd64.deb
```

##### Rocky/AlmaLinux 9

```bash
wget https://github.com/itcmsgr/nftban/releases/latest/download/nftban-el9-x86_64.rpm
sudo dnf install -y ./nftban-el9-x86_64.rpm
```

##### Rocky/AlmaLinux 8

```bash
wget https://github.com/itcmsgr/nftban/releases/latest/download/nftban-el8-x86_64.rpm
sudo dnf install -y ./nftban-el8-x86_64.rpm
```

##### Fedora 40+

```bash
wget https://github.com/itcmsgr/nftban/releases/latest/download/nftban-fedora40-x86_64.rpm
sudo dnf install -y ./nftban-fedora40-x86_64.rpm
```

#### Step 2: Enable NFTBan

```bash
sudo nftban enable
```

**What this does:**
1. ✅ Creates nftban user, group, and directories
2. ✅ Configures nftables with nftban table
3. ✅ Sets up systemd services and timers
4. ✅ Configures proper FHS-compliant permissions
5. ✅ Starts nftban services

#### Step 3: Apply Security Profile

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

#### Step 4: Configure Email Alerts (Optional)

```bash
# Edit login alert configuration
vi /etc/nftban/conf.d/login_monitor.conf

# Set your email
LOGIN_ALERT_EMAIL="your-email@example.com"
LOGIN_ALERT_ENABLED="true"

# Enable login monitoring
nftban login enable
```

#### Step 5: Enable Threat Feeds (Optional)

```bash
# List available feeds
nftban feeds list

# Enable feeds
nftban feeds enable

# Update feeds
nftban feeds update
```

#### Step 6: Configure GeoBan (Optional)

```bash
# Block specific countries
nftban geoban block CN RU KP

# Check status
nftban geoban status
```

### Mode 1 Verification

#### Check System Status

```bash
# Show overall status
nftban status

# Run health check
nftban health summary

# Check services
nftban services
```

#### Run Smoke Test

```bash
# Quick test (core commands)
nftban smoke quick

# Full test (all commands)
nftban smoke run
```

#### Verify NFTables Rules

```bash
# Show nftban table
nft list table inet nftban

# Show all sets
nft list sets inet nftban

# Check firewall status
nftban firewall status
```

### Mode 1 Configuration

#### Directory Structure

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

#### Central Configuration: `/etc/nftban/nftban.conf`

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

#### Login Monitoring: `/etc/nftban/conf.d/login_monitor.conf`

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

#### Threat Feeds: `/etc/nftban/conf.d/feeds.conf`

```bash
FEEDS_UPDATE_INTERVAL="3600"    # 1 hour
FEEDS_MAX_SIZE="100000"
ENABLED_FEEDS="FIREHOL_LEVEL1,EMERGING_THREATS"
```

#### Port Scan Detection: `/etc/nftban/conf.d/portscan.conf`

```bash
PORTSCAN_THRESHOLD="20"         # Ports before ban
PORTSCAN_BAN_TIME="7200"        # 2 hours
```

### Mode 1 Common Operations

#### Ban Management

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

#### Whitelist Management

```bash
# Add to whitelist
nftban whitelist add 10.0.0.1
nftban whitelist add 10.0.0.0/24

# Remove from whitelist
nftban whitelist remove 10.0.0.1

# List whitelist
nftban whitelist list
```

#### Module Control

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

#### Statistics

```bash
# Show statistics
nftban stats
nftban stats dashboard

# Export statistics
nftban stats --json
```

#### Debug & Troubleshooting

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

# View main log
nftban debug logs main 100

# View login monitor log
nftban debug logs login 50

# List all logs
nftban debug logs all
```

---

## Mode 2: GUI + Metrics Installation

### Mode 2 Prerequisites

#### System Requirements
- **OS:** RHEL/Rocky/AlmaLinux 8+ or Fedora 38+
- **RAM:** 2GB minimum, 4GB recommended
- **Disk:** 500MB free space
- **CPU:** 2+ cores recommended
- **Root access**
- **Go 1.21+** (for building binaries)

#### Firewall Conflicts
NFTBan uses nftables and **cannot coexist** with other firewall systems. Before installing:
- **Disable firewalld** if running (RHEL/CentOS/Fedora)
- **Disable iptables service** if running
- **Disable ufw** if running (Ubuntu/Debian)

👉 **[See Firewall Conflict Detection section](#firewall-conflict-detection)** for automatic detection and migration instructions.

#### Network Requirements
- Outbound HTTPS (443) for feed updates
- SSH access for management
- Port 3940 for Web GUI (can be changed)
- Port 9090 for Prometheus metrics (can be changed)
- SMTP for email alerts (optional)

#### Optional Requirements
- **Metrics Backend** (choose ONE):
  - Prometheus server (traditional)
  - VictoriaMetrics (recommended - 10x compression, faster queries)
- Grafana (for dashboards)
- Reverse proxy (nginx/apache) for HTTPS to GUI

#### Package Dependencies

**Full mode packages needed:**
- Core: nftables, curl, jq, bash, systemd
- IDS: suricata, suricata-update
- Monitoring: prometheus OR victoriametrics, node_exporter
- GUI: golang, gcc, pam-devel, polkit

See **[Package Dependencies section](#package-dependencies)** for complete list.

### Mode 2 Installation Steps

#### Step 1: Install Base Package

First, install the NFTBan base package (same as Mode 1):

##### Debian 13 (Trixie)

```bash
wget https://github.com/itcmsgr/nftban/releases/latest/download/nftban-debian13-amd64.deb
sudo apt update && sudo apt install -y ./nftban-debian13-amd64.deb
sudo nftban enable
```

##### Debian 12 (Bookworm)

```bash
wget https://github.com/itcmsgr/nftban/releases/latest/download/nftban-debian12-amd64.deb
sudo apt update && sudo apt install -y ./nftban-debian12-amd64.deb
sudo nftban enable
```

##### Rocky/AlmaLinux 9

```bash
wget https://github.com/itcmsgr/nftban/releases/latest/download/nftban-el9-x86_64.rpm
sudo dnf install -y ./nftban-el9-x86_64.rpm
sudo nftban enable
```

> **Note:** See [Mode 1 Installation Steps](#mode-1-installation-steps) for all distro-specific packages.

#### Step 2: Enable GUI and Metrics

```bash
# Enable Web GUI (builds and starts nftban-ui on port 3940)
sudo nftban gui enable

# Enable metrics collection (choose one):
sudo nftban metrics enable                    # Prometheus (default)
sudo nftban metrics enable --backend vm       # VictoriaMetrics (recommended)
```

#### Step 3: Install Suricata IDS (Optional)

```bash
# Install and configure Suricata for deep packet inspection
sudo nftban suricata install
```

**What these commands do:**
1. ✅ `nftban enable` - Configures base firewall and services
2. ✅ `nftban gui enable` - Builds/installs Web GUI on port 3940
3. ✅ `nftban metrics enable` - Configures Prometheus or VictoriaMetrics
4. ✅ `nftban suricata install` - Sets up IDS integration

#### Step 4: Verify Services

```bash
# Check GUI service
systemctl status nftban-ui

# Check Suricata IDS (if enabled)
systemctl status suricata

# Check metrics backend
systemctl status prometheus
# OR
systemctl status victoriametrics

# Check service logs
journalctl -u nftban-ui -f
journalctl -u suricata -f
```

#### Step 5: Whitelist Your IP (REQUIRED!)

**⚠️ SECURITY REQUIREMENT:** You MUST whitelist your IP address before you can access the Web GUI on port 3940.

```bash
# Whitelist your admin IP (REQUIRED!)
nftban whitelist add YOUR.IP.ADDRESS --comment "Admin access"

# Or whitelist your office network
nftban whitelist add YOUR.OFFICE.SUBNET/24 --comment "Office network"

# Verify whitelist
nftban whitelist list
```

**Why this is required:**
- The Web GUI on port 3940 is protected by nftables firewall rules
- Only whitelisted IPs can access the HTTP interface
- This prevents unauthorized access even if credentials are compromised
- Members of the `nftban-cli` group need whitelisted IPs

#### Step 6: Access Web GUI

```bash
# GUI should be accessible at:
http://YOUR_SERVER_IP:3940

# Default credentials (change immediately!):
Username: admin
Password: nftban
```

#### Step 7: Verify Prometheus Metrics

```bash
# Check metrics file
cat /var/lib/node_exporter/textfile_collector/nftban.prom

# Check metrics exporter timer
systemctl status nftban-metrics-exporter.timer

# Manually trigger metrics update
systemctl start nftban-metrics-exporter.service
```

### Mode 2 Verification

#### Check Web GUI

```bash
# Check service status
systemctl status nftban-ui

# Check if listening
ss -tlnp | grep 3940

# Check firewall
nft list ruleset | grep 3940

# Check logs
journalctl -u nftban-ui -n 50

# Test locally
curl http://localhost:3940
```

#### Check Go Services

```bash
# Check Go binary exists
ls -la /usr/lib/nftban/bin/nftban-core
ls -la /usr/sbin/nftban-ui

# Check service files
systemctl cat nftban-ui

# Check for port conflicts
ss -tlnp | grep -E '3940|9091'
```

#### Check Prometheus Metrics

```bash
# Check exporter timer
systemctl status nftban-metrics-exporter.timer

# Manually run exporter
/usr/lib/nftban/exporters/nftban_prometheus_exporter.sh

# Check metrics file
cat /var/lib/node_exporter/textfile_collector/nftban.prom

# Check file age
stat /var/lib/node_exporter/textfile_collector/nftban.prom

# Check for errors
journalctl -u nftban-metrics-exporter.service -n 50
```

### Mode 2 Configuration

#### Directory Structure (Mode 2 Additions)

```
/etc/nftban/
├── nftban.conf                 # Central config (GUI_ENABLED, METRICS_BACKEND)
└── conf.d/
    └── suricata/               # Suricata IDS config (Mode 2)
        └── main.conf

/usr/lib/nftban/bin/            # Go binaries
├── nftban-core                 # Core operations (ban, unban, geoip, feeds)
└── nftban-ui                   # Web GUI daemon

/usr/sbin/                      # System binaries
└── nftban-ui                   # Web GUI HTTP server

/usr/libexec/                   # Helper binaries
└── nftban-ui-auth              # PAM authentication helper

/var/lib/node_exporter/         # Prometheus textfile collector
└── textfile_collector/
    └── nftban.prom             # Exported metrics

/var/lib/nftban/
├── geoip/                      # GeoIP databases
│   ├── GeoLite2-Country.mmdb
│   └── GeoLite2-City.mmdb
└── ui/                         # Web GUI data
    ├── sessions/
    └── uploads/

/var/log/nftban/
├── ui.log                      # Web GUI log
├── feeds-go.log                # Go feeds log
└── geoip.log                   # GeoIP service log
```

#### Web GUI: `/etc/nftban/ui.conf`

```bash
# HTTP server settings
UI_ENABLED="true"
UI_PORT="3940"
UI_BIND_ADDRESS="0.0.0.0"       # Use 127.0.0.1 for localhost only
UI_TLS_ENABLED="false"          # Set true if using TLS
UI_TLS_CERT="/etc/nftban/certs/server.crt"
UI_TLS_KEY="/etc/nftban/certs/server.key"

# Authentication
UI_AUTH_ENABLED="true"
UI_SESSION_TIMEOUT="3600"       # 1 hour
UI_MAX_SESSIONS="10"

# Performance
UI_WORKERS="4"
UI_REQUEST_TIMEOUT="30"
UI_MAX_REQUEST_SIZE="10485760"  # 10MB
```

#### Suricata IDS: `/etc/nftban/conf.d/suricata.conf`

```bash
# Enable Suricata integration
NFTBAN_SURICATA_ENABLED="true"
NFTBAN_SURICATA_BAN_THRESHOLD="100"
NFTBAN_SURICATA_SCORE_DECAY="3600"
```

#### Prometheus: `/etc/nftban/prometheus.conf`

```bash
# Metrics export settings
PROMETHEUS_ENABLED="true"
PROMETHEUS_TEXTFILE_DIR="/var/lib/node_exporter/textfile_collector"
PROMETHEUS_UPDATE_INTERVAL="60" # 60 seconds

# Exporter settings
PROMETHEUS_TIMEOUT="30"
PROMETHEUS_INCLUDE_LABELS="true"
PROMETHEUS_EXPORT_FEED_METRICS="true"
PROMETHEUS_EXPORT_DDOS_METRICS="true"
PROMETHEUS_EXPORT_LOGIN_METRICS="true"
```

#### Feeds (Go Mode): `/etc/nftban/conf.d/feeds.conf`

```bash
FEEDS_ENABLED="true"
FEEDS_UPDATE_INTERVAL="3600"    # 1 hour
FEEDS_PROCESSOR="go"            # Use Go binary (not bash!)
FEEDS_MAX_SIZE="100000"
FEEDS_CONCURRENT_DOWNLOADS="5"  # Go can handle parallel downloads
FEEDS_RETRY_ATTEMPTS="3"
FEEDS_RETRY_DELAY="5"

# Enabled feeds
ENABLED_FEEDS="FIREHOL_LEVEL1,EMERGING_THREATS,ABUSE_CH,BLOCKLIST_DE"
```

### Web GUI Features

#### Dashboard

Access: `http://YOUR_SERVER:3940/`

**Displays:**
- Total blocked IPs (real-time)
- Ban rate (per hour/day)
- Active modules status
- Feed health
- Recent bans (last 50)
- Top blocked countries
- Charts and graphs

#### Ban Management

Access: `http://YOUR_SERVER:3940/bans`

**Features:**
- Search and filter bans
- Manual ban/unban
- Bulk operations
- Import/export ban lists
- Ban history

#### Whitelist Management

Access: `http://YOUR_SERVER:3940/whitelist`

**Features:**
- Add/remove whitelist entries
- CIDR range support
- Comments and tagging
- Validation before adding

#### Feed Configuration

Access: `http://YOUR_SERVER:3940/feeds`

**Features:**
- Enable/disable feeds
- Manual feed updates
- Feed statistics
- Last update timestamps
- Feed health status

#### Geoban Controls

Access: `http://YOUR_SERVER:3940/geoban`

**Features:**
- Country blocking interface
- Country whitelist
- Map visualization
- Bulk country operations
- Test IP lookups

#### Log Viewer

Access: `http://YOUR_SERVER:3940/logs`

**Features:**
- Real-time log streaming
- Log filtering
- Search functionality
- Download logs

#### Configuration Editor

Access: `http://YOUR_SERVER:3940/config`

**Features:**
- Edit all config files
- Syntax validation
- Configuration backup
- Restart services from GUI

### Metrics and Monitoring

#### Metrics Backend Options

NFTBan supports two metrics backends. Choose ONE:

| Feature | Prometheus | VictoriaMetrics |
|---------|------------|-----------------|
| **Compression** | Standard | 10x better |
| **Query Speed** | Good | 20x faster |
| **Memory Usage** | Higher | Lower |
| **Default Port** | 9090 | 8428 |
| **Web UI** | Basic | Built-in VMUI |
| **Recommendation** | Traditional | **Recommended** |

#### Enable Metrics via CLI

```bash
# Option 1: Prometheus (traditional)
nftban metrics enable --backend prometheus

# Option 2: VictoriaMetrics (recommended)
nftban metrics enable --backend victoriametrics

# Check status
nftban metrics status

# Disable metrics
nftban metrics disable
```

#### Available Metrics

```prometheus
# Core metrics
nftban_blocks_total             # Total blocked IPs
nftban_blocks_permanent         # Permanent bans
nftban_blocks_temporary         # Temporary bans
nftban_bans_total               # Cumulative bans
nftban_unbans_total             # Cumulative unbans

# Set sizes
nftban_set_size{set="feed_v4"}              # Feed IPv4 size
nftban_set_size{set="geoban_blocked_v4"}    # Geoban IPv4 size
nftban_set_size{set="blacklist_v4"}         # Blacklist IPv4 size
... (14 sets total)

# Feed metrics
nftban_feeds_enabled                        # Enabled feeds count
nftban_feeds_total_ips                      # Total IPs from feeds
nftban_feed_enabled{feed="NAME"}            # Per-feed status
nftban_feed_ips{feed="NAME"}                # IPs per feed
nftban_feed_last_update{feed="NAME"}        # Last update timestamp

# DDoS metrics
nftban_ddos_module_enabled                  # Module status
nftban_ddos_protection_enabled{type="TYPE"} # Per-protection
nftban_ddos_active_protections              # Active count

# Login metrics
nftban_login_module_enabled                 # Module status
nftban_login_alerts_total                   # Total alerts
nftban_login_alerts_24h                     # Recent alerts

# Geoban metrics
nftban_geoban_blocked_countries             # Blocked country count
nftban_geoban_total_ips                     # Total geoban IPs

# Health metrics
nftban_health_status                        # 0=OK, 1=WARN, 2=ERROR
nftban_exporter_duration_seconds            # Exporter runtime
nftban_last_update_timestamp                # Last metric update
```

#### Prometheus Configuration

Add to your Prometheus config (`/etc/prometheus/prometheus.yml`):

```yaml
scrape_configs:
  - job_name: 'nftban'
    static_configs:
      - targets: ['localhost:9100']  # Node Exporter
    metric_relabel_configs:
      - source_labels: [__name__]
        regex: 'nftban_.*'
        action: keep

  # Or if using Node Exporter textfile collector:
  - job_name: 'node'
    static_configs:
      - targets: ['localhost:9100']
    params:
      collect[]:
        - textfile
```

#### Example Prometheus Queries

```promql
# Total blocked IPs
nftban_blocks_total

# Ban rate (per hour)
rate(nftban_bans_total[1h]) * 3600

# Feed health check
nftban_feed_enabled == 1

# Geoban effectiveness
sum(nftban_set_size{set=~"geoban_.*"})

# Exporter performance
histogram_quantile(0.95, nftban_exporter_duration_seconds)
```

#### VictoriaMetrics Configuration

VictoriaMetrics is installed automatically when you run:

```bash
nftban metrics enable --backend victoriametrics
```

**What gets installed:**
- VictoriaMetrics binary: `/usr/local/bin/victoria-metrics-prod`
- Service: `victoriametrics.service`
- Config: `/etc/victoriametrics/scrape.yml`
- Data: `/var/lib/victoriametrics`
- Port: 8428

**Access VictoriaMetrics:**

```bash
# Web UI (VMUI)
http://YOUR_SERVER:8428/vmui

# Query API (Prometheus-compatible)
http://YOUR_SERVER:8428/api/v1/query?query=nftban_blocks_total

# Health check
curl http://localhost:8428/health
```

**VictoriaMetrics scrape config** (`/etc/victoriametrics/scrape.yml`):

```yaml
scrape_configs:
  - job_name: 'node'
    static_configs:
      - targets: ['localhost:9100']

  - job_name: 'nftban'
    static_configs:
      - targets: ['localhost:9100']
    metric_relabel_configs:
      - source_labels: [__name__]
        regex: 'nftban_.*'
        action: keep
```

**VictoriaMetrics Benefits:**
- 10x better compression than Prometheus
- 20x faster queries on large datasets
- Lower memory footprint
- Built-in VMUI web interface
- Drop-in Prometheus replacement (same query language)
- 12-month default retention

#### Grafana Dashboard

> **Note:** Grafana works with both Prometheus and VictoriaMetrics. VictoriaMetrics is 100% Prometheus-compatible for queries.

**Import Dashboard:**

1. **Download dashboard JSON:**
```bash
curl -o /tmp/nftban-dashboard.json \
  https://grafana.com/api/dashboards/XXXX/revisions/latest/download
```

2. **Import to Grafana:**
   - Go to Grafana UI
   - Click "+" → "Import"
   - Upload `nftban-dashboard.json`
   - Select data source:
     - **Prometheus**: `http://localhost:9090`
     - **VictoriaMetrics**: `http://localhost:8428` (use Prometheus type)

**Dashboard Panels:**

**Overview:**
- Total blocks gauge
- Ban rate graph
- Module status indicators
- Feed health status

**Detailed Statistics:**
- Blocks by type (feed, geoban, login monitor)
- Top blocked countries
- Feed performance
- Exporter duration

**Alerts:**
- High ban rate
- Feed update failures
- Exporter errors
- Service health

---

## Post-Installation

### Security Best Practices

#### 1. Whitelist Your IPs First

```bash
# ALWAYS whitelist your management IPs before enabling protection
nftban whitelist add YOUR.IP.ADDRESS
nftban whitelist add YOUR.OFFICE.SUBNET/24
```

#### 2. Apply Security Profile

```bash
# Use profiles for consistent configuration
nftban profile apply standard
```

#### 3. Enable Login Monitoring

```bash
nftban login enable
```

#### 4. Start with Conservative Settings

```bash
# Review and test before production
nftban check
nftban smoke quick
```

#### 5. Secure the Web GUI (Mode 2 Only)

**Option A: Bind to localhost only and use SSH tunnel**
```bash
vi /etc/nftban/ui.conf
UI_BIND_ADDRESS="127.0.0.1"

# SSH tunnel from your machine:
ssh -L 3940:localhost:3940 root@YOUR_SERVER

# Access via: http://localhost:3940
```

**Option B: Use reverse proxy with HTTPS**
```nginx
# Example nginx config:
server {
    listen 443 ssl;
    server_name nftban.example.com;

    ssl_certificate /etc/letsencrypt/live/nftban.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/nftban.example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:3940;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

#### 6. Firewall the GUI Port (Mode 2 Only)

```bash
# Only allow specific IPs to access GUI
nft add rule inet filter input tcp dport 3940 ip saddr YOUR.IP.ADDRESS accept
nft add rule inet filter input tcp dport 3940 drop

# Or use firewalld
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="YOUR.IP.ADDRESS" port port="3940" protocol="tcp" accept'
firewall-cmd --reload
```

#### 7. Change Default Password (Mode 2 Only)

```bash
# Via CLI
nftban user passwd admin

# Or via Web GUI
# Login → Settings → Change Password
```

#### 8. Enable TLS for Web GUI (Mode 2 Only)

```bash
# Generate self-signed cert (or use Let's Encrypt)
mkdir -p /etc/nftban/certs
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/nftban/certs/server.key \
  -out /etc/nftban/certs/server.crt

# Enable TLS
vi /etc/nftban/ui.conf
UI_TLS_ENABLED="true"

# Restart service
systemctl restart nftban-ui
```

#### 9. Restrict Prometheus Metrics (Mode 2 Only)

```bash
# Metrics contain no sensitive data, but if concerned:
# Use firewall to restrict access to Prometheus server only
nft add rule inet filter input tcp dport 9100 ip saddr PROMETHEUS.SERVER.IP accept
nft add rule inet filter input tcp dport 9100 drop
```

### Performance Optimization

#### For High-Traffic Servers

```bash
# Increase Go service workers (Mode 2)
vi /etc/nftban/ui.conf
UI_WORKERS="8"                  # Default: 4

# Increase feed concurrency
vi /etc/nftban/conf.d/feeds.conf
FEEDS_CONCURRENT_DOWNLOADS="10" # Default: 5

# Use SSD for GeoIP database
# Move to SSD mount if available
mv /var/lib/nftban/geoip /mnt/ssd/nftban-geoip-data
ln -s /mnt/ssd/nftban-geoip-data /var/lib/nftban/geoip
```

#### Memory Optimization (Mode 2)

```bash
# Limit Go memory usage via systemd
vi /etc/systemd/system/nftban-ui.service

[Service]
MemoryMax=256M
MemoryHigh=200M

systemctl daemon-reload
systemctl restart nftban-ui
```

### Upgrading Between Modes

#### Upgrading Mode 1 to Mode 2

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

#### Downgrading Mode 2 to Mode 1

```bash
# Disable GUI mode
nftban gui disable

# Disable metrics
nftban metrics disable

# Disable Suricata
nftban suricata disable
```

---

## Troubleshooting

### Prerequisites Issues

#### Issue 1: Missing EPEL Repository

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

#### Issue 2: Conflicting Firewall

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

👉 See **[Firewall Conflict Detection section](#firewall-conflict-detection)** for automatic detection and migration.

#### Issue 3: Manual Go Installation Conflicts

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

#### Issue 4: Testing Repository Conflicts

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

#### Issue 5: Prometheus Binary Installation (RHEL/CentOS)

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

### Installation Issues

#### Service Won't Start

```bash
systemctl status nftban
journalctl -u nftban -n 50
nftban check
```

#### Feeds Not Updating

```bash
systemctl status nftban-feeds.timer
nftban feeds update
tail -f /var/log/nftban/feeds.log
```

#### Not Blocking IPs

```bash
nft list table inet nftban
nftban firewall check
nftban ban 1.2.3.4 --test
```

### Mode 1 Issues

#### Login Monitor Not Working

```bash
# Check if enabled
nftban login status

# Enable if needed
nftban login enable

# Check logs
tail -f /var/log/nftban/login-monitor.log

# Test detection
nftban login test
```

#### Debug Trace Not Working

```bash
# Enable debug trace
nftban debug enable

# Check trace log exists
ls -la /var/log/nftban/debug_trace.log

# View recent entries
nftban debug trace recent 50

# Check for orphaned scripts
nftban debug trace orphans
```

### Mode 2 Issues

#### Web GUI Not Accessible

```bash
# Check service status
systemctl status nftban-ui

# Check if listening
ss -tlnp | grep 3940

# Check firewall
nft list ruleset | grep 3940
firewall-cmd --list-all

# Check logs
journalctl -u nftban-ui -n 50

# Test locally
curl http://localhost:3940
```

#### Go Services Failing

```bash
# Check Go binary exists
ls -la /usr/lib/nftban/bin/nftban-core
ls -la /usr/sbin/nftban-ui

# Check service files
systemctl cat nftban-ui

# Check for port conflicts
ss -tlnp | grep -E '3940|9091'

# Rebuild binaries
cd /usr/src/nftban
go build -o /usr/lib/nftban/bin/nftban-core ./cmd/nftban-core
go build -o /usr/sbin/nftban-ui ./cmd/nftban-ui

# Restart services
systemctl restart nftban-ui
```

#### Prometheus Metrics Not Updating

```bash
# Check exporter timer
systemctl status nftban-metrics-exporter.timer

# Manually run exporter
/usr/lib/nftban/exporters/nftban_prometheus_exporter.sh

# Check metrics file
cat /var/lib/node_exporter/textfile_collector/nftban.prom

# Check file age
stat /var/lib/node_exporter/textfile_collector/nftban.prom

# Check for errors
journalctl -u nftban-metrics-exporter.service -n 50
```

#### GeoIP Lookups Failing

```bash
# GeoIP is part of nftban-core, check database exists
ls -la /var/lib/nftban/geoip/*.mmdb

# Download database manually
curl -L "https://download.maxmind.com/app/geoip_download?edition_id=GeoLite2-Country&license_key=YOUR_KEY&suffix=tar.gz" -o /tmp/geoip.tar.gz
tar -xzf /tmp/geoip.tar.gz -C /var/lib/nftban/geoip --strip-components=1

# Test lookup
nftban geoip lookup 8.8.8.8
```

#### Build Fails with PAM Error

```bash
# Error: pam.h: No such file or directory

# Solution: Install PAM development headers
dnf install -y pam-devel
```

#### nftban-ui Won't Start (TLS Error)

```bash
# Error: failed to load TLS certificate

# Solution: Generate certificates
mkdir -p /etc/nftban/ssl
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/nftban/ssl/key.pem \
  -out /etc/nftban/ssl/cert.pem
```

#### Permission Denied Errors

```bash
# Ensure proper ownership
chown -R nftban:nftban /var/lib/nftban
chown -R nftban:nftban /var/log/nftban
chown -R nftban:nftban /etc/nftban/ssl
chmod 600 /etc/nftban/ssl/key.pem
```

### DNS Issues

#### Problem 1: Empty /etc/resolv.conf

**Symptom:**
```bash
$ cat /etc/resolv.conf
# Empty or comments only
```

**Cause:** NetworkManager or systemd-resolved not configured

**Fix:**
```bash
# Quick fix
echo "nameserver 1.1.1.1" > /etc/resolv.conf

# Permanent fix - see "DNS and Network Requirements" section
```

#### Problem 2: Localhost in resolv.conf

**Symptom:**
```bash
$ cat /etc/resolv.conf
nameserver 127.0.0.1
```

**Cause:** systemd-resolved stub resolver

**Fix:**
```bash
# Symlink to real resolv.conf
ln -sf /run/systemd/resolve/resolv.conf /etc/resolv.conf
```

#### Problem 3: DNS Works But NFTBan Fails

**Symptom:**
```bash
$ dig cloudflare.com
# Works!

$ nftban cloudflare update
# [FAIL] Cannot resolve www.cloudflare.com
```

**Cause:** SELinux or AppArmor blocking network access

**Fix:**
```bash
# Check SELinux denials
ausearch -m avc -ts recent

# Temporarily disable (for testing)
setenforce 0

# If that fixes it, create policy:
audit2allow -a -M nftban_network
semodule -i nftban_network.pp
setenforce 1
```

#### Problem 4: IPv6 DNS Broken

**Symptom:**
```bash
$ dig -6 google.com
# Timeout or error
```

**Cause:** IPv6 not configured or disabled

**Fix:**
```bash
# Check if IPv6 enabled
ip -6 addr show

# If no IPv6 addresses, disable IPv6 features:
# /etc/nftban/conf.d/cloudflare.conf.local
CLOUDFLARE_IPV6_ENABLED="false"
```

#### Problem 5: Corporate DNS Filtering

**Symptom:**
- Some domains resolve, others don't
- `ipdeny.com` blocked but `google.com` works

**Cause:** Corporate DNS filters "security" domains

**Fix:**
```bash
# Use alternative DNS (Cloudflare, Google)
# See "DNS and Network Requirements" section

# Or contact IT to whitelist:
#   - ipdeny.com (for GeoBan)
#   - spamhaus.org (for feeds)
#   - maxmind.com (for GeoIP)
```

### Repository Issues

#### RHEL/CentOS: EPEL Not Configured

**Symptom:**
```
Error: Unable to find a match: suricata
No match for argument: suricata
```

**Cause:** EPEL repository not installed or not enabled

**Solution:**
```bash
# Install EPEL
sudo dnf install -y epel-release

# Enable CRB (RHEL 9+) or PowerTools (RHEL 8)
sudo dnf config-manager --set-enabled crb  # RHEL 9+
# OR
sudo dnf config-manager --set-enabled powertools  # RHEL 8

# Verify
dnf repolist enabled | grep -E "epel|crb"
```

#### Package Version Too Old

**Symptom:**
```
Error: nftables version 0.8.0 is too old (minimum: 1.0.0)
```

**Cause:** Distribution package is outdated

**Solution:**
```bash
# Check current version
nft --version

# Update from EPEL (RHEL family)
sudo dnf update nftables

# Or install from backports (Debian/Ubuntu)
sudo apt install -t bullseye-backports nftables
```

---

## Additional Resources

- **[Firewall-Conflict-Detection](Firewall-Conflict-Detection)** - Automatic conflict detection and migration
- **[CLI-Commands-Reference](CLI-Commands-Reference)** - Complete command list
- **[Configuration-Reference](Configuration-Reference)** - All config options
- **[FHS-Compliance](FHS-Compliance)** - Directory structure
- **[Groups-and-Permissions](Groups-and-Permissions)** - Security model
- **[Prometheus-Setup](Prometheus-Setup)** - Metrics configuration
- **[Metrics-Reference](Metrics-Reference)** - Available metrics
- **[Grafana-Dashboards](Grafana-Dashboards)** - Dashboard templates
- **[Architecture](Architecture)** - System architecture

---

**Last Updated:** December 31, 2025
**Version:** 1.0.0
**License:** MPL-2.0
