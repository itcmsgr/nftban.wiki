# Installation Guide

Complete installation guide -- from quick install to production deployment.

---

## Install Once, Enable What You Need

NFTBan uses a **unified package** - install once, then enable features as needed.

**After install you get:**
- Login monitoring (SSH brute-force detection)
- GeoIP blocking capability
- Health checks and maintenance timers
- Full CLI management via `nftban`

**Enable optional features:**
```bash
nftban gui enable        # Web dashboard (port 3940)
nftban metrics enable    # Prometheus metrics
nftban feeds enable      # Threat intelligence feeds
nftban portscan enable   # Port scan detection
nftban ddos enable       # DDoS protection
nftban suricata enable   # Suricata IDS integration
```

---

## Table of Contents

- [Quick Install](#quick-install)
- [Detailed Install Steps](#detailed-install-steps)
  - [Prerequisites](#prerequisites)
  - [Firewall Conflict Detection](#firewall-conflict-detection)
  - [Download and Install](#download-and-install)
  - [What Gets Auto-Enabled](#what-gets-auto-enabled)
- [Post-Install Configuration](#post-install-configuration)
  - [Enable GUI (Optional)](#enable-gui-optional)
  - [Enable Metrics (Optional)](#enable-metrics-optional)
  - [Enable Threat Feeds (Optional)](#enable-threat-feeds-optional)
  - [Enable Port Scan Detection (Optional)](#enable-port-scan-detection-optional)
  - [Enable DDoS Protection (Optional)](#enable-ddos-protection-optional)
  - [Enable Suricata IDS (Optional)](#enable-suricata-ids-optional)
  - [Configure Geographic Blocking](#configure-geographic-blocking)
- [Verification](#verification)
- [Configuration Reference](#configuration-reference)
  - [Directory Structure](#directory-structure)
  - [Main Configuration](#main-configuration)
- [DNS and Network Requirements](#dns-and-network-requirements)
- [Troubleshooting](#troubleshooting)
- [Additional Resources](#additional-resources)

---

## Quick Install

NFTBan uses a **unified package** that includes all features. Install the package, then enable optional features as needed.

### Debian / Ubuntu

```bash
# Debian 13 (Trixie)
wget https://github.com/itcmsgr/nftban/releases/latest/download/nftban-debian13-amd64.deb
sudo apt install -y ./nftban-debian13-amd64.deb

# Debian 12 (Bookworm)
wget https://github.com/itcmsgr/nftban/releases/latest/download/nftban-debian12-amd64.deb
sudo apt install -y ./nftban-debian12-amd64.deb

# Ubuntu 24.04 LTS
wget https://github.com/itcmsgr/nftban/releases/latest/download/nftban-ubuntu24.04-amd64.deb
sudo apt install -y ./nftban-ubuntu24.04-amd64.deb

# Ubuntu 22.04 LTS
wget https://github.com/itcmsgr/nftban/releases/latest/download/nftban-ubuntu22.04-amd64.deb
sudo apt install -y ./nftban-ubuntu22.04-amd64.deb
```

### RHEL / Rocky / AlmaLinux / Fedora

```bash
# Rocky/AlmaLinux 9
wget https://github.com/itcmsgr/nftban/releases/latest/download/nftban-el9-x86_64.rpm
sudo dnf install -y ./nftban-el9-x86_64.rpm

# Rocky/AlmaLinux 8
wget https://github.com/itcmsgr/nftban/releases/latest/download/nftban-el8-x86_64.rpm
sudo dnf install -y ./nftban-el8-x86_64.rpm

# Fedora 40+
wget https://github.com/itcmsgr/nftban/releases/latest/download/nftban-fedora40-x86_64.rpm
sudo dnf install -y ./nftban-fedora40-x86_64.rpm
```

### After Install

```bash
# Check status
nftban status

# View auto-whitelisted IPs (your IP is protected)
nftban whitelist-system show

# Run health check
nftban health summary
```

---

## Detailed Install Steps

### Prerequisites

#### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **OS** | RHEL/Rocky/Alma 8+, Fedora 39+, Debian 11+, Ubuntu 22.04+ | Latest LTS |
| **RAM** | 512MB | 1GB (2GB+ if enabling GUI/metrics) |
| **Disk** | 100MB | 500MB |
| **CPU** | Any x86_64 | 2+ cores for high traffic |
| **Kernel** | 4.18+ | 5.10+ |
| **nftables** | 0.9.3 | 1.0.0+ |

#### Supported Distributions

| Distribution | Version | Status | Notes |
|--------------|---------|--------|-------|
| **Debian** | 11, 12, 13 | Full Support | All packages in repos |
| **Ubuntu** | 22.04, 24.04 | Full Support | All packages in repos |
| **Rocky Linux** | 8, 9 | Full Support | EPEL auto-configured |
| **AlmaLinux** | 8, 9 | Full Support | EPEL auto-configured |
| **Fedora** | 39, 40, 41 | Full Support | All packages in repos |
| **RHEL** | 8, 9 | Full Support | EPEL auto-configured |
| **CentOS Stream** | 9, 10 | Full Support | EPEL auto-configured |

**Note:** The NFTBan package automatically handles repository configuration (EPEL, CRB/PowerTools) on RHEL-family distributions.

### Firewall Conflict Detection

NFTBan uses nftables and **cannot coexist** with other firewall systems. Since v1.52.0, the installer uses a **6-phase lockout prevention pipeline** with an authority model to safely handle firewall transitions.

#### Install Safety (v1.52.0+)

The postinst pipeline detects your SSH port from 4 sources (live listener, sshd_config, state file, existing config) and **never falls back to port 22**. If SSH port detection fails, firewall activation is safely aborted — your existing firewall stays active.

| Phase | What Happens |
|-------|-------------|
| **DETECT** | SSH port, panel type, active conflicts, CT limits |
| **DECIDE** | Authority model: UPDATE (existing NFTBan), TAKEOVER (conflicts), FRESH (clean), ABORT |
| **PREPARE** | Render config from template, validate nft syntax, verify SSH port in ruleset |
| **SWITCH** | Disable old firewall, load new config (only if all gates pass) |
| **CONFIGURE** | Start daemon, enable timers, sync feeds |
| **VERIFY** | Assert SSH port in live nft set, write authority state |

#### What Gets Detected

| Firewall | Detection Method | States |
|----------|------------------|--------|
| `CSF/LFD` | `systemctl is-active` + live nft tables | Active, Residue |
| `firewalld` | `systemctl is-active` + live nft tables | Active, Enabled |
| `iptables` service | `systemctl is-active` + live nft tables | Active, Enabled |
| `ufw` | `systemctl is-active` | Active |

**Panel servers (cPanel, DirectAdmin, Plesk, CyberCP, Hestia, VestaCP, CWP, InterWorx):** Auto-approve takeover — CSF and other panel firewalls are automatically disabled and cleaned up.

#### Disable Conflicting Firewalls Before Install

**CSF** (common on cPanel/DirectAdmin):
```bash
csf -x                          # Disable CSF
sudo systemctl stop csf lfd
sudo systemctl disable csf lfd
```

**firewalld** (RHEL/CentOS/Fedora default):
```bash
sudo systemctl stop firewalld
sudo systemctl disable firewalld
```

**iptables** service (legacy):
```bash
sudo systemctl stop iptables
sudo systemctl disable iptables
sudo systemctl stop ip6tables 2>/dev/null || true
sudo systemctl disable ip6tables 2>/dev/null || true
```

**ufw** (Ubuntu/Debian default):
```bash
sudo ufw disable
sudo systemctl stop ufw 2>/dev/null || true
sudo systemctl disable ufw 2>/dev/null || true
```

#### What Happens If Conflicts Are Found

**Package install (DEB/RPM) on panel servers:** NFTBan automatically takes over — disables CSF/firewalld, cleans up ghost tables, loads NFTBan config with correct SSH port.

**Package install (DEB/RPM) on non-panel servers:** Prompts for choice (auto takeover or manual removal).

**Manual install (install.sh):** Prompts to auto-disable conflicting firewalls or exit.

**Runtime (after install):** `nftban health` detects conflicts added after installation:

```bash
$ nftban health

Conflicting Firewalls:
  ERROR: firewalld is ACTIVE - conflicts with nftban
    FIX: systemctl stop firewalld && systemctl disable firewalld

Overall Status: CRITICAL
```

#### Verify nftables Support

```bash
# Check kernel module
lsmod | grep nf_tables

# Check userspace tool
nft --version
# Should output: nftables v1.0.0 or higher
```

### Download and Install

#### Step 1: Download Package

Choose the package for your distribution from the [Quick Install](#quick-install) section.

#### Step 2: Install Package

```bash
# Debian/Ubuntu
sudo apt install -y ./nftban-*.deb

# RHEL/Rocky/Alma/Fedora
sudo dnf install -y ./nftban-*.rpm
```

#### Step 3: Verify Installation

```bash
# Check NFTBan status
nftban status

# Run health check
nftban health summary

# Check services
nftban services
```

### What Gets Auto-Enabled

The NFTBan package **automatically enables** these features during installation:

| Feature | Description | Service/Timer |
|---------|-------------|---------------|
| **Login Monitoring** | SSH brute-force detection and alerting | `nftban-login-monitor.service` |
| **GeoIP Blocking** | Country-based IP blocking capability | Database downloaded |
| **Health Timer** | Periodic system health checks | `nftban-health.timer` |
| **Maintenance Timer** | Automatic cleanup and optimization | `nftban-maintenance.timer` |
| **System IP Whitelist** | Your server's IPs auto-whitelisted | Prevents lockout |
| **SSH Port Whitelist** | Auto-detected SSH port whitelisted | Access preserved |

**No additional configuration required** for basic protection.

---

## Post-Install Configuration

After installation, you can enable additional features based on your needs. Each feature is enabled with a simple CLI command.

### Enable GUI (Optional)

The Web GUI provides a visual dashboard for managing NFTBan.

```bash
# Enable Web GUI
sudo nftban gui enable

# Check status
systemctl status nftban-ui

# Access Web GUI
# https://YOUR_SERVER_IP:3940
```

**Requirements:**
- Additional 100-200MB RAM
- Port 3940 open (or configure different port)
- TLS certificates (self-signed generated automatically)

**Configure TLS (Production):**
```bash
# Generate certificates
mkdir -p /etc/nftban/ssl
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/nftban/ssl/key.pem \
  -out /etc/nftban/ssl/cert.pem \
  -subj "/CN=nftban.local"

# Set permissions
chmod 600 /etc/nftban/ssl/key.pem
chown nftban:nftban /etc/nftban/ssl/*
```

**Create Web Users:**
```bash
# Add user to nftban group for Web GUI access
sudo usermod -aG nftban your_username

# User must log out and back in for group to take effect
```

**Disable GUI:**
```bash
sudo nftban gui disable
```

### Enable Metrics (Optional)

NFTBan exports Prometheus-compatible metrics for monitoring and alerting.

```bash
# Enable metrics with Prometheus (default)
sudo nftban metrics enable

# Or enable with VictoriaMetrics (recommended for production)
sudo nftban metrics enable --backend victoriametrics

# Check status
nftban metrics status

# View metrics file
cat /var/lib/node_exporter/textfile_collector/nftban.prom
```

**Available Metrics:**
```prometheus
nftban_blocks_total             # Total blocked IPs
nftban_blocks_permanent         # Permanent bans
nftban_blocks_temporary         # Temporary bans
nftban_bans_total               # Cumulative bans
nftban_set_size{set="NAME"}     # Size of each nftables set
nftban_feeds_enabled            # Number of enabled feeds
nftban_health_status            # 0=OK, 1=WARN, 2=ERROR
```

**Prometheus Configuration:**
```yaml
# /etc/prometheus/prometheus.yml
scrape_configs:
  - job_name: 'node'
    static_configs:
      - targets: ['localhost:9100']
```

**Disable Metrics:**
```bash
sudo nftban metrics disable
```

### Enable Threat Feeds (Optional)

Threat intelligence feeds automatically block known malicious IPs.

```bash
# List available feeds
nftban feeds list

# Enable feeds
sudo nftban feeds enable

# Update feeds now
sudo nftban feeds update

# Check feed status
nftban feeds status
```

**Available Feeds:**
- FireHOL Level 1 (abuse, malware, botnet)
- Emerging Threats
- Abuse.ch
- Blocklist.de
- Spamhaus DROP/EDROP
- And more...

**Configure Feed Updates:**
```bash
# Edit /etc/nftban/conf.d/feeds.conf
FEEDS_UPDATE_INTERVAL="3600"    # 1 hour
FEEDS_MAX_SIZE="100000"
ENABLED_FEEDS="FIREHOL_LEVEL1,EMERGING_THREATS"
```

**Disable Feeds:**
```bash
sudo nftban feeds disable
```

### Enable Port Scan Detection (Optional)

Detect and automatically ban port scanning attempts.

```bash
# Enable port scan detection
sudo nftban portscan enable

# Check status
nftban portscan status

# View recent detections
nftban portscan recent
```

**Configure Thresholds:**
```bash
# Edit /etc/nftban/conf.d/portscan.conf
PORTSCAN_THRESHOLD="20"         # Ports before ban
PORTSCAN_BAN_TIME="7200"        # 2 hours
```

**Disable Port Scan Detection:**
```bash
sudo nftban portscan disable
```

### Enable DDoS Protection (Optional)

Rate limiting and connection tracking to mitigate DDoS attacks.

```bash
# Enable DDoS protection
sudo nftban ddos enable

# Check status
nftban ddos status

# View active protections
nftban ddos list
```

**Configure Limits:**
```bash
# Edit /etc/nftban/conf.d/ddos.conf
DDOS_CONN_LIMIT="100"           # Connections per IP
DDOS_RATE_LIMIT="50/second"     # Packets per second
DDOS_BURST="100"                # Burst allowance
```

**Disable DDoS Protection:**
```bash
sudo nftban ddos disable
```

### Enable Suricata IDS (Optional)

Deep packet inspection with Suricata intrusion detection.

```bash
# Install Suricata IDS integration
sudo nftban suricata install

# Enable Suricata integration
sudo nftban suricata enable

# Update rules
sudo nftban suricata rules update

# Check status
nftban suricata status
```

**Requirements:**
- Suricata package (auto-installed from EPEL on RHEL family)
- Additional 500MB+ RAM
- CPU overhead for packet inspection

**Disable Suricata:**
```bash
sudo nftban suricata disable
```

### Configure Geographic Blocking

Block traffic from specific countries.

```bash
# Block specific countries
sudo nftban geoban block CN RU KP

# List blocked countries
nftban geoban list

# Check geoban status
nftban geoban status

# Unblock a country
sudo nftban geoban unblock CN
```

**Country Codes:** Use ISO 3166-1 alpha-2 codes (US, CN, RU, DE, etc.)

---

## Verification

### Quick Health Check

```bash
# Overall status
nftban status

# Detailed health check
nftban health summary

# Run smoke test
nftban smoke quick
```

### Check NFTables Rules

```bash
# Show nftban tables (v2.1: separate ip/ip6)
nft list table ip nftban
nft list table ip6 nftban

# Show all sets
nft list sets ip nftban
nft list sets ip6 nftban

# Check firewall status
nftban firewall status
```

### Check Services

```bash
# View all NFTBan services
nftban services

# Check specific timers
systemctl status nftban-health.timer
systemctl status nftban-maintenance.timer

# Check login monitor
systemctl status nftban-login-monitor.service
```

---

## Configuration Reference

### Directory Structure

```
/etc/nftban/                    # Configuration (root:nftban 750)
├── nftban.conf                 # Main configuration
├── conf.d/                     # Module configurations
│   ├── feeds.conf              # Threat feed settings
│   ├── geoban/                 # Geographic blocking
│   ├── portscan/               # Port scan detection
│   ├── ddos/                   # DDoS protection
│   └── login/                  # Login monitoring
├── whitelist.d/                # Whitelist files
├── blacklist.d/                # Blacklist files
├── ports.d/                    # Port whitelist files
└── distros/                    # Distro-specific configs

/usr/lib/nftban/                # Application libraries (root:root 755)
├── cli/                        # CLI command handlers
├── core/                       # Core modules
├── helpers/                    # Helper scripts
├── bin/                        # Go binaries
└── sbin/                       # System scripts

/var/lib/nftban/                # Runtime data (nftban:nftban 750)
├── geoip/                      # GeoIP databases
├── feeds/                      # Downloaded feeds
├── banned/                     # Ban state files
├── reports/                    # Generated reports
└── metrics/                    # Statistics

/var/log/nftban/                # Log files (nftban:nftban 750)
├── nftban.log                  # Main log
├── login-monitor.log           # Login monitoring events
├── bans.log                    # Ban/unban actions
└── debug_trace.log             # Debug trace (when enabled)
```

### Main Configuration

**`/etc/nftban/nftban.conf`:**
```bash
# Core settings
NFTBAN_LOG_LEVEL="INFO"
NFTBAN_COLOR_OUTPUT="true"

# Auto-enabled features
NFTBAN_LOGIN_ALERT_ENABLED="true"
NFTBAN_LOGIN_ALERT_SSH="true"
NFTBAN_GEOIP_ENABLED="true"

# Optional features (enable via CLI)
NFTBAN_FEEDS_ENABLED="false"
NFTBAN_PORTSCAN_ENABLED="false"
NFTBAN_DDOS_ENABLED="false"
```

---

## DNS and Network Requirements

### DNS is Required

Many NFTBan features require working DNS resolution:
- Threat feeds download from external URLs
- GeoIP database updates
- Cloudflare IP range updates

### Check DNS Status

```bash
# Built-in DNS health check
nftban health check

# Manual test
dig cloudflare.com
nslookup google.com
```

### Fix DNS Issues

```bash
# Auto-fix DNS
nftban health fix-dns

# Or manually add DNS servers
echo "nameserver 1.1.1.1" >> /etc/resolv.conf
echo "nameserver 8.8.8.8" >> /etc/resolv.conf
```

### Recommended DNS Servers

| Provider | IPv4 | IPv6 |
|----------|------|------|
| **Cloudflare** | 1.1.1.1, 1.0.0.1 | 2606:4700:4700::1111 |
| **Google** | 8.8.8.8, 8.8.4.4 | 2001:4860:4860::8888 |
| **Quad9** | 9.9.9.9, 149.112.112.112 | 2620:fe::fe |

---

## Troubleshooting

### Installation Issues

#### Conflicting Firewall Error

See [Firewall Conflict Detection](#firewall-conflict-detection) above. Disable the conflicting firewall, then reinstall.

#### Package Dependencies Missing

```
Error: Unable to find a match: nftables
```

**Solution (RHEL family):**
```bash
sudo dnf install -y epel-release
sudo dnf config-manager --set-enabled crb
sudo dnf install nftban
```

### Service Issues

#### Login Monitor Not Working

```bash
# Check if enabled
nftban login status

# Enable if needed
sudo nftban login enable

# Check logs
journalctl -u nftban-login-monitor -n 50
```

#### Web GUI Not Accessible

```bash
# Check service status
systemctl status nftban-ui

# Check if listening
ss -tlnp | grep 3940

# Check firewall
nft list ruleset | grep 3940

# Check logs
journalctl -u nftban-ui -n 50
```

### Permission Issues

```bash
# Run permission enforcement
sudo nftban permissions enforce

# Run health check with auto-heal
sudo nftban health check --auto-heal
```

### Debug Mode

```bash
# Enable debug trace
nftban debug enable

# View recent trace
nftban debug trace recent 50

# Disable when done
nftban debug disable
```

---

## Additional Resources

- **[CLI Commands Reference](CLI-Commands-Reference)** - Complete command list
- **[Configuration Reference](Configuration-Reference)** - All config options
- **[FHS Compliance](FHS-Compliance)** - Directory structure details
- **[Security Architecture](Security-Architecture#access-control-model)** - Access control and groups
- **[Metrics Architecture](Metrics-Architecture)** - Metrics pipeline and export
- **[Timer Schedule](Timer-Schedule)** - Systemd timer architecture

