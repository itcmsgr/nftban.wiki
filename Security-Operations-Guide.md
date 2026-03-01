# Security Operations Guide

Hardening, monitoring, maintenance, and emergency procedures for NFTBan deployments.

---

## Table of Contents

- [Security Advisories](#security-advisories)
- [Initial Security Setup](#initial-security-setup)
- [SSH Hardening](#ssh-hardening)
- [Firewall Hardening](#firewall-hardening)
- [Portmapper Security](#portmapper-security)
- [DDoS Protection Configuration](#ddos-protection-configuration)
- [Port Scan Detection Configuration](#port-scan-detection-configuration)
- [Threat Feed Management](#threat-feed-management)
- [Geo-Blocking Configuration](#geo-blocking-configuration)
- [Monitoring and Alerting](#monitoring-and-alerting)
- [RBL Monitoring](#rbl-monitoring)
- [Regular Maintenance](#regular-maintenance)
- [Backup and Recovery](#backup-and-recovery)
- [Common Security Mistakes](#common-security-mistakes)
- [Emergency Procedures](#emergency-procedures)
- [Compliance and Auditing](#compliance-and-auditing)
- [Security Hardening Checklist](#security-hardening-checklist)
- [References](#references)

---

## Security Advisories

### NFTBan-SA-2024-001 - Rule Order Bypass (FIXED in v0.32.6)

**Advisory ID:** NFTBan-SA-2024-001 (No CVE assigned)
**Severity:** HIGH
**Affected Versions:** v0.32.5 and earlier
**Fixed in:** v0.32.6 (2024-11-05)

**Issue:** Blacklist checks ran AFTER port allow rules, allowing blacklisted IPs to bypass firewall and access SSH/services.

**Impact:**
- Blacklisted attackers could access SSH (port 22)
- Blacklisted IPs could reach all allowed services
- Threat feeds were ineffective against open ports

**Root Cause:**
```nft
# VULNERABLE (v0.32.5):
tcp dport @tcp_ports_in accept    ← Port 22 accepted FIRST
ip saddr @blacklist_v4 drop       ← NEVER REACHED!
```

**Fix (v0.32.6):**
```nft
# SECURE (v0.32.6+):
ip saddr @blacklist_v4 counter drop       ← Check blacklist FIRST
tcp dport @tcp_ports_in counter accept    ← Then allow ports
```

**Recommended Action:**
- ✅ v1.0+ has this fix built-in
- Verify fix: `nftban firewall check`
- Validate rule order: `nft list chain ip nftban input` (and `ip6 nftban input`)

---

## Initial Security Setup

### First Steps After Installation

**Critical first actions:**

1. **Whitelist your management IP** - Before enabling any rules, add your IP to whitelist to prevent lockout
   ```bash
   nftban whitelist add $(curl -s ifconfig.me) "My management IP"
   ```

2. **Document console access** - Know how to access your server's console (VNC/IPMI/provider panel)

3. **Review default configuration** - Understand what ports will be open and what will be blocked
   ```bash
   nftban config show
   nftban firewall status
   ```

4. **Test with dry-run** - See what rules will be generated before applying
   ```bash
   nftban firewall check
   ```

5. **Use commit-confirm** - Always apply with the safety system enabled (default in v1.0)

6. **Keep SSH open** - Don't close your session until rules are confirmed

**Consider backup access:**
- Configure alternate SSH port (e.g., 2222) as fallback
- Test backup port before relying on it
- Document all access methods

### Defense in Depth Strategy

Never rely on a single security layer:

```
Layer 1: Network Firewall (nftables) → NFTBan
    ↓
Layer 2: Intrusion Detection (Suricata IDS) → Real-time monitoring
    ↓
Layer 3: SSH Hardening (keys, port changes, rate limits)
    ↓
Layer 4: Service Hardening (minimal services, least privilege)
    ↓
Layer 5: Monitoring & Alerting (health checks, reports)
    ↓
Layer 6: Regular Updates & Patches
```

---

## SSH Hardening

### Disable Password Authentication

**Use SSH keys only** - This is one of the most important security measures.

**Key security settings in `/etc/ssh/sshd_config`:**

**Authentication:**
```conf
PasswordAuthentication no              # Disable password login
ChallengeResponseAuthentication no     # Disable challenge-response
PermitRootLogin no                     # Prevent root login entirely
AllowUsers admin developer             # Restrict to specific usernames only
MaxAuthTries 3                         # Limit authentication attempts
```

**Cryptography:**
```conf
# Use only modern key exchange
KexAlgorithms curve25519-sha256,curve25519-sha256@libssh.org

# Use only strong ciphers
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com,aes128-gcm@openssh.com

# Use only strong MACs
MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com
```

**Timeouts and limits:**
```conf
LoginGraceTime 30s                     # Short grace period for login
ClientAliveInterval 300                # Check client every 5 minutes
ClientAliveCountMax 2                  # Drop after 2 failed checks
```

**Disable unnecessary features:**
```conf
X11Forwarding no                       # Disable X11
PermitTunnel no                        # Disable tunneling
AllowAgentForwarding no                # Disable agent forwarding
AllowTcpForwarding no                  # Disable TCP forwarding
```

**Before changing SSH configuration:**
1. Generate ED25519 SSH key pair locally: `ssh-keygen -t ed25519`
2. Copy public key to server: `ssh-copy-id user@server`
3. Test key-based login in a NEW session
4. Only then disable password authentication
5. Always test configuration: `sshd -t`
6. Keep current session open until new session works

**Additional hardening:**
- Enable two-factor authentication (2FA/TOTP)
- Change default SSH port (reduces automated attack noise)
- Limit source IPs with `AllowUsers user@specific.ip.address`
- Use Suricata IDS to detect SSH brute-force attempts

### Change Default SSH Port

Changing the SSH port reduces automated attack noise but is NOT a security measure by itself.

**Before changing:**
1. Whitelist your IP in NFTBan first
2. Have console access available as backup
3. Choose a port between 1024-65535 (avoid well-known ports)
4. Document the new port securely

**Changes required:**
1. **NFTBan configuration** - Add new port with direction:
   ```bash
   nftban port add 2222 tcp in    # SSH is inbound only
   ```
2. **SSH daemon** - Update `/etc/ssh/sshd_config` with `Port` directive
3. **Suricata rules** - Update SSH monitoring rules (if customized)
4. **SELinux** (if enabled) - Update SSH port policy: `semanage port -a -t ssh_port_t -p tcp 2222`

**Testing procedure:**
1. Apply NFTBan rules with new port (direction `in` for SSH)
2. Restart SSH daemon: `systemctl restart sshd`
3. Test connection in NEW terminal before closing current session
4. Only close original session after confirming new port works

**Pros:**
- Reduces log noise from automated scanners
- Makes casual port scans less likely to find SSH
- Compliance with some security policies

**Cons:**
- Not a substitute for proper SSH hardening
- May cause confusion for legitimate users
- Requires coordination when multiple admins access server

---

## Firewall Hardening

### Strict Default Policy

NFTBan implements **deny-by-default** - all traffic is dropped unless explicitly allowed.

**Why this matters:**
- **Fail-safe** - Services installed later don't automatically become accessible
- **Minimal attack surface** - Only explicitly allowed services are reachable
- **Compliance** - Meets security frameworks requiring default-deny policies
- **Visibility** - Forces conscious decision for each open port

**Verification:**
```bash
nftban firewall status
nft list table ip nftban      # IPv4 rules
nft list table ip6 nftban     # IPv6 rules
```

### Minimize Open Ports

**Principle: Only open what you need**

**Common minimal configurations:**
- **Web server** - Ports 22 (SSH), 80 (HTTP), 443 (HTTPS)
- **Database server** - Port 22 (SSH) only - databases bind to localhost
- **Mail server** - Ports 22, 25 (SMTP), 143 (IMAP), 993 (IMAPS), 587 (submission)
- **Minimal server** - Port 22 (SSH) only

**Audit procedure:**
```bash
# List configured allowed ports
nftban firewall status

# Check what services are actually listening
ss -tlnp

# Identify discrepancies and close unused ports
```

**Service binding examples:**
- **MySQL/PostgreSQL** - Bind to 127.0.0.1 if only local apps need access
- **Redis/Memcached** - Bind to localhost unless cluster setup
- **Development servers** - Never expose debug/development ports externally

### Connection Tracking Optimization

Linux kernel connection tracking (conntrack) needs tuning for high-traffic servers.

**Create `/etc/sysctl.d/99-nftban-network.conf`:**

```conf
# Connection tracking
net.netfilter.nf_conntrack_max = 262144
net.netfilter.nf_conntrack_tcp_timeout_established = 432000

# SYN flood protection (CRITICAL for DDoS protection)
net.ipv4.tcp_syncookies = 1
net.ipv4.tcp_max_syn_backlog = 4096
net.ipv4.tcp_synack_retries = 2
net.ipv4.tcp_syn_retries = 2

# Routing security (prevent MITM and spoofing)
net.ipv4.conf.all.accept_redirects = 0
net.ipv6.conf.all.accept_redirects = 0
net.ipv4.conf.all.accept_source_route = 0
net.ipv6.conf.all.accept_source_route = 0
net.ipv4.conf.all.rp_filter = 1

# Connection cleanup (faster recovery)
net.ipv4.tcp_fin_timeout = 30
net.ipv4.tcp_tw_reuse = 1
```

**Apply changes:**
```bash
sysctl -p /etc/sysctl.d/99-nftban-network.conf
```

---

## Portmapper Security

How to handle BSI/Hetzner portmapper exposure notifications and secure port 111.

### Understanding the Alert

The German BSI (Federal Office for Information Security) scans for `rpcbind`/portmapper on UDP/TCP port 111 accessible from the public Internet. This is a passive vulnerability scan — your server was NOT attacking anyone. No reply to Hetzner/BSI is needed.

Port 111 exposure enables DDoS reflection attacks (~7x amplification), RPC service enumeration, NFS exploitation, and compliance violations.

**Common causes:** `rpcbind` installed by default, `nfs-utils` pulls it as dependency, auto-started by systemd, no firewall rule blocking it.

### Remediation

**Option A: Disable rpcbind (recommended if NOT using NFS):**

```bash
systemctl stop rpcbind rpcbind.socket
systemctl disable rpcbind rpcbind.socket
ss -lunpt | grep :111   # should show no output
```

**Option B: Firewall block with NFTBan (if rpcbind is required internally):**

```bash
# Remove port 111 from whitelist (blocks by default DROP policy)
nftban port remove 111

# Or allow only from private networks
nftban whitelist add 10.0.0.0/8 "Private network"
nftban whitelist add 172.16.0.0/12 "Private network"
nftban whitelist add 192.168.0.0/16 "Private network"
```

**Option C: Manual nftables rules:**

```bash
# v2.1: Use ip/ip6 nftban tables (not inet)
# IPv4
nft add rule ip nftban input udp dport 111 drop
nft add rule ip nftban input tcp dport 111 drop
# IPv6
nft add rule ip6 nftban input udp dport 111 drop
nft add rule ip6 nftban input tcp dport 111 drop
```

### Verification

```bash
ss -lunpt | grep :111                     # local check
nmap -sU -sT -p 111 YOUR_SERVER_IP        # external scan
nftban port status | grep 111             # NFTBan check
```

### Common Dangerous Ports

| Port | Service | Risk | Recommendation |
|------|---------|------|----------------|
| 111 | rpcbind | DDoS amplification | Block or disable |
| 135 | MSRPC | Windows exploitation | Block |
| 137-139 | NetBIOS | SMB attacks | Block |
| 445 | SMB | Ransomware vector | Block |
| 1900 | SSDP | DDoS amplification | Block |
| 11211 | Memcached | DDoS amplification | Block or bind localhost |

Apply hardening profile to block all common dangerous ports:

```bash
nftban profile apply hardened
```

---

## DDoS Protection Configuration

NFTBan v1.0 includes comprehensive DDoS protection with dual-mode support (Classic and Suricata).

### Detection Modes

| Mode | Description | When to Use |
|------|-------------|-------------|
| `auto` | Auto-detect: use Suricata if available, otherwise Classic | Default, most servers |
| `classic` | Force nftables-only mode (no Suricata required) | Systems without Suricata |
| `suricata` | Force Suricata IDS mode | When Suricata is available |
| `hybrid` | Both: Classic Layer 0 + Suricata Layer 1 | Maximum protection |

### Enable DDoS Protection

```bash
# Enable DDoS protection (auto-detects mode)
sudo nftban ddos enable

# Check status
nftban ddos status

# Set specific mode
sudo nftban ddos mode set classic    # Force classic mode
sudo nftban ddos mode set suricata   # Force suricata mode
sudo nftban ddos mode set hybrid     # Use both
```

### Configure Protection Levels

**Configuration files are organized in `/etc/nftban/conf.d/ddos/`:**

```
/etc/nftban/conf.d/ddos/
├── main.conf        # Master settings (enable/mode)
├── classic.conf     # Classic nftables rate limiting
├── suricata.conf    # Suricata IDS integration
└── *.conf.local     # User overrides (survive upgrades)
```

**Main settings (`main.conf`):**
```bash
# Master switch
DDOS_ENABLED="true"

# Mode selection: auto, classic, suricata, hybrid
DDOS_MODE="auto"

# Auto-detection settings
DDOS_AUTO_CHECK_SERVICE="true"    # Check if Suricata running
DDOS_AUTO_CHECK_BINARY="true"     # Check if Suricata installed
DDOS_AUTO_CHECK_EVE_FILE="true"   # Check if EVE file fresh
```

**Classic mode settings (`classic.conf`):**
```bash
# SYN flood protection
DDOS_CLASSIC_SYN_RATE="25/second"
DDOS_CLASSIC_SYN_BURST="50"

# Connection limits per service
DDOS_CLASSIC_SSH_CONN_LIMIT="10"
DDOS_CLASSIC_HTTP_CONN_LIMIT="100"
DDOS_CLASSIC_HTTPS_CONN_LIMIT="100"
DDOS_CLASSIC_SMTP_CONN_LIMIT="20"
DDOS_CLASSIC_DNS_CONN_LIMIT="50"

# ICMP rate limiting (ping protection)
DDOS_CLASSIC_ICMP_RATE="10/second"
DDOS_CLASSIC_ICMP_BURST="20"

# UDP flood protection
DDOS_CLASSIC_UDP_RATE="100/second"
DDOS_CLASSIC_UDP_BURST="200"

# Auto-tune based on system resources
DDOS_CLASSIC_AUTO_TUNE="true"
```

**Suricata mode settings (`suricata.conf`):**
```bash
# EVE JSON alert log (NFTBan's optimized output)
DDOS_SURICATA_EVE_FILE="/var/log/nftban/suricata/eve-alerts.json"

# Score thresholds (0.0 - 1.0 scale)
DDOS_SURICATA_THRESHOLD_OBSERVE="0.30"
DDOS_SURICATA_THRESHOLD_BLOCK_SHORT="0.50"
DDOS_SURICATA_THRESHOLD_BLOCK_LONG="0.70"
DDOS_SURICATA_THRESHOLD_BLOCK_PERMANENT="0.90"

# Ban durations
DDOS_SURICATA_BAN_DURATION_SHORT="600"       # 10 minutes
DDOS_SURICATA_BAN_DURATION_LONG="3600"       # 1 hour
DDOS_SURICATA_BAN_DURATION_PERMANENT="86400" # 24 hours

# Integration with other modules
DDOS_SURICATA_USE_FEEDS="true"   # Threat feed scoring
DDOS_SURICATA_USE_GEOIP="true"   # GeoIP risk scoring
```

**User overrides (survive package upgrades):**
```bash
# Create local override file
vi /etc/nftban/conf.d/ddos/classic.conf.local

# Example: Increase limits for high-traffic server
DDOS_CLASSIC_HTTP_CONN_LIMIT="200"
DDOS_CLASSIC_HTTPS_CONN_LIMIT="200"
DDOS_CLASSIC_SYN_RATE="50/second"
```

### Monitor DDoS Events

```bash
# View DDoS status
nftban ddos status

# Check DDoS statistics
nftban ddos stats
nftban ddos stats --json    # For API/scripts

# Test DDoS rules
nftban ddos test

# Review logs
tail -f /var/log/nftban/ddos.log
tail -f /var/log/nftban/ddos-classic.log
tail -f /var/log/nftban/ddos-suricata.log
```

---

## Port Scan Detection Configuration

NFTBan v1.0 includes comprehensive port scan detection with dual-mode support.

### Detection Modes

| Mode | Description | When to Use |
|------|-------------|-------------|
| `auto` | Auto-detect: use Suricata if available, otherwise Classic | Default |
| `classic` | nftables log parsing (journalctl supported) | Systems without Suricata |
| `suricata` | Suricata sfportscan detection | When Suricata is available |
| `hybrid` | Both: Classic logging + Suricata analysis | Maximum coverage |

### Enable Port Scan Detection

```bash
# Enable portscan detection (auto-detects mode)
sudo nftban portscan enable

# Disable portscan detection
sudo nftban portscan disable

# Check status
nftban portscan status

# Set specific mode
sudo nftban portscan mode set classic    # Force classic mode
sudo nftban portscan mode set suricata   # Force suricata mode
sudo nftban portscan mode set hybrid     # Use both
```

### Configuration Files

```
/etc/nftban/conf.d/portscan/
├── main.conf        # Master settings (enable/mode)
├── classic.conf     # Classic log-based detection
├── suricata.conf    # Suricata IDS integration
└── *.conf.local     # User overrides (survive upgrades)
```

**Main settings (`main.conf`):**
```bash
# Master switch
PORTSCAN_ENABLED="true"

# Mode selection: auto, classic, suricata, hybrid
PORTSCAN_MODE="auto"

# Whitelist settings
PORTSCAN_WHITELIST_LOCALHOST="true"
PORTSCAN_WHITELIST_PRIVATE="true"
PORTSCAN_WHITELIST_MONITORING="true"
```

**Classic mode settings (`classic.conf`):**
```bash
# Detection thresholds
PORTSCAN_CLASSIC_MIN_PORTS="5"        # Minimum ports for detection
PORTSCAN_CLASSIC_TIME_WINDOW="60"     # Detection window (seconds)

# Scan type thresholds
PORTSCAN_CLASSIC_VERTICAL_PORTS="10"     # Vertical scan (many ports, one target)
PORTSCAN_CLASSIC_HORIZONTAL_TARGETS="5"  # Horizontal scan (one port, many targets)
PORTSCAN_CLASSIC_BLOCK_RANGE="20"        # Block scan (port ranges)
PORTSCAN_CLASSIC_STROBE_PORTS="5"        # Strobe scan (rapid common ports)

# Ban durations by scan type
PORTSCAN_CLASSIC_BAN_VERTICAL="1800"     # 30 minutes
PORTSCAN_CLASSIC_BAN_HORIZONTAL="3600"   # 1 hour
PORTSCAN_CLASSIC_BAN_BLOCK="7200"        # 2 hours
PORTSCAN_CLASSIC_BAN_STROBE="600"        # 10 minutes

# Progressive banning (repeat offenders)
PORTSCAN_CLASSIC_PROGRESSIVE_BAN="true"
PORTSCAN_CLASSIC_PROGRESSIVE_MULTIPLIER="2"

# Log source (journalctl auto-detection)
PORTSCAN_CLASSIC_USE_JOURNALCTL="auto"
```

**Suricata mode settings (`suricata.conf`):**
```bash
# EVE JSON alert log
PORTSCAN_SURICATA_EVE_FILE="/var/log/nftban/suricata/eve-alerts.json"

# Detection types
PORTSCAN_SURICATA_DETECT_PORTSCAN="true"
PORTSCAN_SURICATA_DETECT_PORTSWEEP="true"
PORTSCAN_SURICATA_DETECT_DECOY_PORTSCAN="true"
PORTSCAN_SURICATA_DETECT_DISTRIBUTED_PORTSCAN="true"

# Score thresholds (0.0 - 1.0 scale)
PORTSCAN_SURICATA_THRESHOLD_OBSERVE="0.25"
PORTSCAN_SURICATA_THRESHOLD_BLOCK_SHORT="0.45"
PORTSCAN_SURICATA_THRESHOLD_BLOCK_LONG="0.65"
PORTSCAN_SURICATA_THRESHOLD_BLOCK_PERMANENT="0.85"

# Ban durations
PORTSCAN_SURICATA_BAN_DURATION_SHORT="900"        # 15 minutes
PORTSCAN_SURICATA_BAN_DURATION_LONG="3600"        # 1 hour
PORTSCAN_SURICATA_BAN_DURATION_PERMANENT="86400"  # 24 hours
```

### Scan Types Detected

**Classic Mode:**
| Scan Type | Description | Default Threshold |
|-----------|-------------|-------------------|
| Vertical | Many ports on one target | 10 ports in 60s |
| Horizontal | One port on many targets | 5 targets in 30s |
| Block | Port range scanning | 20 ports in 120s |
| Strobe | Rapid common ports | 5 ports in 10s |

**Suricata Mode:**
| Scan Type | Description | Score Bonus |
|-----------|-------------|-------------|
| portscan | Standard scanning | +0.15 |
| portsweep | Port sweep | +0.20 |
| decoy | Decoy/spoofed | +0.25 |
| distributed | Distributed scan | +0.30 |
| nmap/masscan | Known tools | +0.20 |

### Monitor Port Scan Events

```bash
# View detection status
nftban portscan status

# Check statistics
nftban portscan stats
nftban portscan stats --json

# View recent detections (last 24h)
nftban portscan history

# Run manual check
sudo nftban portscan check

# Sync logs from journalctl (systemd systems)
sudo nftban portscan sync

# Test detection rules
nftban portscan test

# Review logs
tail -f /var/log/nftban/portscan.log
tail -f /var/log/nftban/portscan-classic.log
tail -f /var/log/nftban/portscan-suricata.log
```

---

## Threat Feed Management

NFTBan v1.0 includes high-performance Go-based threat feed processor.

### Enable Threat Feeds

```bash
# Enable feeds
vi /etc/nftban/nftban.conf
# Set: NFTBAN_FEEDS_ENABLED="true"

# Configure feeds
vi /etc/nftban/conf.d/feeds.conf

# Start feed service
systemctl enable --now nftban-core-feeds.timer

# Trigger immediate update
nftban feeds update
```

### Available Feed Sources

**Default feeds (pre-configured):**
- **Spamhaus DROP/EDROP** - Known spam/attack sources
- **Emerging Threats** - Compromised IPs
- **Abuse.ch Feodo** - Botnet C&C servers
- **Abuse.ch SSL Blacklist** - Malicious SSL certificates

**Add custom feeds:**
```bash
nftban feeds add custom-feed https://example.com/blacklist.txt "Description"
```

### Feed Monitoring

```bash
# Check feed status
nftban feeds status

# List all feeds
nftban feeds list

# View feed statistics
nftban feeds stats

# Manual update
nftban feeds update

# View feed logs
journalctl -u nftban-core-feeds
```

---

## Geo-Blocking Configuration

NFTBan includes GeoIP-based country filtering using DB-IP Lite (default) or MaxMind GeoLite2 (optional).

### Quick Start (DB-IP Lite - No Registration Required)

```bash
# Download database (works out of the box)
sudo nftban-core geoip update

# Verify database is ready
nftban-core geoip status
```

That's it. No license key or registration required with DB-IP Lite.

### Optional: Use MaxMind Instead

If you prefer MaxMind GeoLite2 (offers city-level data and weekly updates):

1. **Get free license key** from https://www.maxmind.com/en/geolite2/signup

2. **Configure NFTBan:**
   ```bash
   nftban geoip config set-source maxmind
   nftban geoip config set-key YOUR_LICENSE_KEY
   sudo nftban-core geoip update
   ```

**[Full GeoIP Database Guide](GeoIP-Database-Guide)**

### Configure Geo-Blocking Rules

**Block specific countries from SSH:**
```bash
# Block countries from accessing SSH
nftban geoip block CN RU KP --service ssh --reason "High attack volume"

# Allow only specific countries to SSH
nftban geoip allow-only US CA GB --service ssh
```

**Global blocking:**
```bash
# Block countries from all services
nftban geoip block CN RU KP --all-services
```

### Verify Geo-Blocking

```bash
# Check geo-blocking status
nftban geoip status

# List blocked countries
nftban geoip list blocked

# View statistics
nftban geoip stats
```

---

## Monitoring and Alerting

### Health Checks and Auto-Repair

NFTBan v1.0 includes comprehensive automated health monitoring.

**Enable automated health checks:**
```bash
# Enable daily health check timer (runs at 03:00)
systemctl enable --now nftban-health.timer

# Check timer status
systemctl status nftban-health.timer

# View health check schedule
systemctl list-timers nftban-health.timer
```

**Manual health checks:**
```bash
# Quick health check
nftban health check

# Detailed health report
nftban health check --verbose

# Auto-repair issues
nftban health fix all

# As root (fixes everything)
sudo nftban health fix all
```

**What health checks monitor:**
- Binary dependencies (nft, systemctl, jq, curl, etc.)
- FHS path structure (all required directories exist)
- File permissions (ownership and modes)
- System configuration (UID/GID validation)
- Service status (systemd services available)
- Module availability (core modules present)

### Statistics and Reporting

**Generate reports:**
```bash
# Daily statistics summary
nftban stats report

# Full statistics with breakdown
nftban stats show --detailed

# Export to JSON
nftban stats export --format json > /tmp/nftban-stats.json

# Export to CSV
nftban stats export --format csv > /tmp/nftban-stats.csv

# HTML report with charts
nftban stats report --format html --output /var/lib/nftban/reports/
```

### Email Alerts Configuration

**Configure email reports:**
```bash
# Edit stats configuration
vi /etc/nftban/conf.d/stats.conf

# Enable email reports
STATS_EMAIL_ENABLED="true"
STATS_EMAIL_RECIPIENTS="admin@example.com security@example.com"
STATS_EMAIL_FORMAT="html"

# Schedule daily reports at 08:00
STATS_DAILY_TIME="08:00"
```

**Test email delivery:**
```bash
# Send test report
nftban stats mail-test admin@example.com
```

### Automated Reporting

**Schedule automated reports via systemd timer:**

The reports are automatically scheduled via systemd timers when you configure them in `/etc/nftban/conf.d/stats.conf`.

**Check report schedule:**
```bash
systemctl list-timers | grep nftban
```

---

## RBL Monitoring

RBL (Real-time Blackhole List) monitoring checks if your server's IP addresses are listed on spam/abuse blacklists. This is a monitoring-only feature -- it does not make any firewall changes.

Key points:
- Checks server IPs against 20+ DNS blackhole lists
- Uses parallel DNS queries for fast results (~10-15 seconds)
- Sends email alerts when IPs get blacklisted
- Supports critical IPs (mail servers) and watchlists (external IPs)
- Integrates with NFTBan health checks

### Quick Start

```bash
sudo nftban rbl enable
nftban rbl server check
nftban rbl status
```

For the full RBL command reference, see [CLI Commands Reference](CLI-Commands-Reference).

### RBL Configuration

**Location:** `/etc/nftban/conf.d/rbl/main.conf`

```bash
NFTBAN_RBL_ENABLED="YES"
NFTBAN_RBL_ALERT_EMAIL="admin@example.com"
NFTBAN_RBL_ALERT_ON_NEW_LISTING="YES"
NFTBAN_RBL_ALERT_ON_DEGRADED="NO"
NFTBAN_RBL_TIMEOUT="4"
NFTBAN_RBL_CACHE_TTL="24"
NFTBAN_RBL_AUTO_DISCOVER_IPS="YES"
NFTBAN_RBL_CHECK_IPV6="YES"
NFTBAN_RBL_PARALLEL_JOBS="10"
NFTBAN_RBL_CRITICAL_IPS="203.0.113.10:mail,203.0.113.20:web"
```

User overrides go in `main.conf.local` (survives package upgrades).

| File | Purpose |
|------|---------|
| `main.conf` | Main RBL configuration (package defaults) |
| `main.conf.local` | User overrides (survives upgrades) |
| `rbls.conf` | List of RBL providers to check |
| `custom.conf` | Enable/disable specific RBLs |
| `watchlist.conf` | External IPs to monitor |

### RBL Providers

NFTBan checks against 20+ providers including: Spamhaus (zen, sbl, xbl, pbl), Barracuda, SpamCop, SORBS, URIBL, DroneRL, UCEProtect, PSBL, SpamRats.

Custom RBL configuration (`/etc/nftban/conf.d/rbl/custom.conf`):
```bash
disablerbl:slow.rbl.example.com
enablerbl:my.custom.rbl.net:https://example.com/info
enableip:203.0.113.50
disableip:10.0.0.1
```

### RBL Alert System

Alerts trigger on:
1. **New Listing** -- IP was clean, now listed (state transition)
2. **Degraded Monitoring** (optional) -- >30% of RBLs timeout

Severity levels by tag:

| Tag | Severity | Impact |
|-----|----------|--------|
| mail, smtp, mta | CRITICAL | Email delivery fails |
| web, http | HIGH | Security filters may block |
| panel, cpanel | HIGH | Management access affected |
| default | MEDIUM | General reputation damage |

Test alerts: `nftban rbl alert test --ip 203.0.113.10`

### Critical IPs

Critical IPs are server IPs requiring special monitoring (mail servers, web servers, control panels).

```bash
sudo nftban rbl critical add 203.0.113.10 mail
sudo nftban rbl critical add 203.0.113.20 web
sudo nftban rbl critical add 203.0.113.30 panel
nftban rbl critical list
```

Available tags: `mail` (critical), `smtp` (critical), `web` (high), `panel` (high), `dns` (medium), `default` (medium).

### Watchlist (External IPs)

Monitor external IPs (customers, partners, suppliers) for RBL listings.

```bash
sudo nftban rbl watchlist add 198.51.100.5 "Customer ABC mail server"
sudo nftban rbl watchlist add 198.51.100.10 "Partner XYZ" "partner,mail,critical"
nftban rbl watchlist check --alert
```

Watchlist file (`/etc/nftban/conf.d/rbl/watchlist.conf`):
```
# Format: IP|description|tags|notify_email
203.0.113.10|Customer ABC mail server|customer,mail,critical|
198.51.100.5|Partner XYZ web server|partner,web|alerts@partner.com
```

### RBL Health Integration

Health check output includes:

| Condition | Warning |
|-----------|---------|
| RBL enabled but timer not active | "RBL timer enabled but not running" |
| Last check > 48 hours ago | "Last RBL check was Xh ago (stale)" |
| IP currently blacklisted | "Server IP(s) currently BLACKLISTED on RBLs!" |

### RBL Troubleshooting

**Timer not running:**
```bash
systemctl status nftban-rbl-check.timer
sudo nftban rbl enable
journalctl -u nftban-rbl-check.timer --since '1 hour ago'
```

**No alerts being sent:**
```bash
grep NFTBAN_RBL_ALERT_EMAIL /etc/nftban/conf.d/rbl/main.conf
nftban rbl alert test --ip 1.2.3.4
```

**Many timeouts:**
```bash
# In /etc/nftban/conf.d/rbl/main.conf.local
NFTBAN_RBL_TIMEOUT="8"
```

---

## Regular Maintenance

### Weekly Security Checklist

**Essential weekly tasks:**

```bash
# 1. Health check - verify system integrity
nftban health check

# 2. Ban statistics - review ban activity and patterns
nftban list banned --stats

# 3. Service status - confirm services running
systemctl status nftban-core nftban-suricata

# 4. Feed updates - verify threat feeds are current
nftban feeds status

# 5. Whitelist review - audit whitelisted IPs
nftban whitelist list

# 6. Disk space - check log file sizes
df -h /var/log/nftban

# 7. System updates - review and apply security patches
dnf check-update      # RHEL/Rocky/Alma
apt list --upgradable # Debian/Ubuntu
```

**Automate weekly checks:**
```bash
# Create weekly check script
cat > /usr/local/bin/nftban-weekly-check.sh << 'EOF'
#!/bin/bash
{
    echo "=== NFTBan Weekly Security Check ==="
    echo "Date: $(date)"
    echo ""
    nftban health check
    echo ""
    nftban list banned --stats
    echo ""
    nftban feeds status
    echo ""
    df -h /var/log/nftban
} | mail -s "NFTBan Weekly Check $(hostname)" admin@example.com
EOF

chmod +x /usr/local/bin/nftban-weekly-check.sh

# Schedule for Sunday mornings
echo "0 8 * * 0 /usr/local/bin/nftban-weekly-check.sh" | crontab -
```

### Update Schedule

**Weekly:**
- System security patches
- Package updates
- Configuration review

**Automatic (via systemd timers):**
- Threat feed updates (every 6 hours)
- Health checks (daily at 03:00)
- GeoIP database updates (monthly)
- Statistics collection (continuous)

**Monthly:**
- Full system upgrades
- Configuration backup review
- Access control audit
- Review banned IPs (clear old entries)

**Quarterly:**
- Security policy review
- Whitelist/blacklist audit
- Performance optimization
- Capacity planning

### Log Rotation

NFTBan generates logs in `/var/log/nftban/` that need rotation.

**Configuration in `/etc/logrotate.d/nftban`:**

```conf
/var/log/nftban/*.log {
    daily
    rotate 30
    compress
    delaycompress
    notifempty
    missingok
    create 0640 nftban nftban
    sharedscripts
    postrotate
        /usr/bin/systemctl reload rsyslog > /dev/null 2>&1 || true
    endscript
}
```

**Key files rotated:**
- `/var/log/nftban/nftban-actions.log` - Ban/unban actions
- `/var/log/nftban/bans.log` - Ban history
- `/var/log/nftban/portscan.log` - Port scan detections
- `/var/log/nftban/suricata/eve-alerts.json` - Suricata alert-only events (daemon reads this)
- `/var/log/nftban/suricata/eve-audit.json` - Optional audit log (when enabled)

---

## Backup and Recovery

### What To Backup

**Critical NFTBan files:**

```bash
# Configuration
/etc/nftban/                          # All configuration files
/etc/nftban/nftban.conf               # Main configuration
/etc/nftban/conf.d/                   # Module configurations

# State and data
/var/lib/nftban/                      # All state data
/var/lib/nftban/geoip/                # GeoIP database
/var/lib/nftban/feeds/                # Threat feeds
/var/lib/nftban/whitelist/            # Whitelist entries
/var/lib/nftban/reports/              # Generated reports

# System integration
/etc/systemd/system/nftban-*.service  # NFTBan systemd units
/etc/systemd/system/nftban-*.timer    # NFTBan timers
/etc/polkit-1/rules.d/50-nftban-*.rules  # Polkit rules
```

**Backup script example:**

```bash
#!/bin/bash
# Save as /usr/local/bin/nftban-backup.sh

BACKUP_DIR="/backup/nftban"
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="$BACKUP_DIR/nftban-backup-$DATE.tar.gz"

# Create backup directory
mkdir -p "$BACKUP_DIR"

# Create backup
tar czf "$BACKUP_FILE" \
    /etc/nftban/ \
    /var/lib/nftban/ \
    /etc/systemd/system/nftban-* \
    /etc/polkit-1/rules.d/*nftban* \
    2>/dev/null

# Verify backup
if [ -f "$BACKUP_FILE" ]; then
    echo "✓ Backup created: $BACKUP_FILE"
    echo "  Size: $(du -h "$BACKUP_FILE" | cut -f1)"

    # Keep only last 30 days
    find "$BACKUP_DIR" -name "nftban-backup-*.tar.gz" -mtime +30 -delete
else
    echo "✗ Backup failed!"
    exit 1
fi
```

**Schedule daily backups:**
```bash
chmod +x /usr/local/bin/nftban-backup.sh
echo "0 2 * * * /usr/local/bin/nftban-backup.sh" | crontab -
```

### Restore Procedures

**Standard restore process:**

```bash
# 1. Stop NFTBan services
systemctl stop nftban-core nftban-suricata

# 2. Extract backup
cd /
tar xzf /backup/nftban/nftban-backup-20250101_020000.tar.gz

# 3. Verify file permissions
nftban health fix all

# 4. Reload systemd
systemctl daemon-reload

# 5. Restart services
systemctl start nftban-core nftban-suricata

# 6. Verify functionality
nftban health check
nftban firewall status
```

**Common restore scenarios:**

**Configuration corruption:**
```bash
# Restore /etc/nftban/ only
tar xzf backup.tar.gz etc/nftban/
nftban config reload
```

**State loss:**
```bash
# Restore /var/lib/nftban/ only
tar xzf backup.tar.gz var/lib/nftban/
chown -R nftban:nftban /var/lib/nftban
systemctl restart nftban-core
```

### Disaster Recovery Plan

**Essential documentation (store securely offline):**

**Access information:**
- Console access URL and credentials
- Root password location (encrypted)
- SSH key backup location
- Emergency contact information

**Recovery procedures:**
```bash
# 1. Lockout recovery - via console
nftban whitelist add <your-ip> "Emergency access"

# 2. Service failure - restart
systemctl restart nftban-core nftban-suricata

# 3. Configuration corruption - restore from backup
cd / && tar xzf /backup/nftban/latest.tar.gz etc/nftban/

# 4. Complete system failure - rebuild and restore
# (Full rebuild procedure documented separately)
```

**Recovery objectives:**
- **RTO (Recovery Time Objective):** < 1 hour for critical services
- **RPO (Recovery Point Objective):** < 24 hours (daily backups)
- **Priority order:** SSH access → Firewall → Monitoring → Services

---

## Common Security Mistakes

### Mistake 1: Not Whitelisting Your Own IP

**Problem:** Locking yourself out after enabling strict rules.

**Solution:**
```bash
# Always whitelist first!
nftban whitelist add $(curl -s ifconfig.me) "My management IP"
```

### Mistake 2: Too Aggressive DDoS Settings

**Problem:** Blocking legitimate users.

**Solution:**
```bash
# Start with moderate settings in /etc/nftban/conf.d/ddos/classic.conf
DDOS_CLASSIC_SSH_CONN_LIMIT="10"     # Not too restrictive
DDOS_CLASSIC_SYN_RATE="50/second"    # Allow legitimate traffic bursts
```

### Mistake 3: Not Monitoring Logs

**Problem:** Missing security incidents.

**Solution:**
```bash
# Set up daily reports
vi /etc/nftban/conf.d/stats.conf
STATS_EMAIL_ENABLED="true"
STATS_DAILY_TIME="08:00"

# Enable automated health checks
systemctl enable --now nftban-health.timer
```

### Mistake 4: Ignoring Updates

**Problem:** Running outdated, vulnerable software.

**Solution:**
```bash
# Enable automatic security updates (RHEL/Rocky/Alma)
dnf install dnf-automatic
systemctl enable --now dnf-automatic.timer

# Or for Debian/Ubuntu
apt install unattended-upgrades
dpkg-reconfigure -plow unattended-upgrades
```

### Mistake 5: Single Point of Failure

**Problem:** Relying only on firewall.

**Solution:**
- Use SSH keys + 2FA
- Regular backups (automated)
- Monitoring and alerting
- Update all software regularly
- Minimize attack surface
- Defense in depth strategy

### Mistake 6: Not Testing Backups

**Problem:** Backup exists but restore doesn't work.

**Solution:**
```bash
# Test restore quarterly
tar xzf /backup/nftban/latest.tar.gz -C /tmp/restore-test/
# Verify all critical files present
```

---

## Emergency Procedures

### Lockout Recovery

**Symptoms:** Cannot SSH to server after applying firewall rules.

**Recovery options (in order of preference):**

**1. Console access (BEST):**
```bash
# Log in via hosting provider's console (VNC/IPMI)
# Whitelist your IP
nftban whitelist add YOUR.IP.ADDRESS "Emergency access"

# Verify and retest SSH
nftban firewall status
```

**2. Emergency flush (LAST RESORT):**
```bash
# Via console only - leaves server unprotected!
# v2.1: Separate ip/ip6 tables
nft flush table ip nftban      # IPv4
nft flush table ip6 nftban     # IPv6

# Then immediately whitelist and reapply
nftban whitelist add YOUR.IP.ADDRESS "Management IP"
nftban firewall apply
```

**Prevention:**
- Always whitelist management IPs before making changes
- Keep console access credentials documented and accessible
- Test rules in another terminal before confirming
- Use NFTBan's built-in safety features

### Under Active Attack

**Signs of active attack:**
- Flood of failed login attempts in logs
- High CPU usage from authentication processes
- Network saturation
- Many IPs attempting connections
- Suricata IDS alerts

**Immediate response:**

```bash
# 1. Check current attack pattern
journalctl -u nftban-suricata -n 100 | grep alert

# 2. View current bans
nftban list banned --recent

# 3. Emergency ban entire subnet if needed
nftban ban 192.168.1.0/24 "Emergency: Active attack"

# 4. Enable geo-blocking if attack from specific countries
nftban geoip block CN RU --service ssh --reason "Active attack"

# 5. Tighten DDoS limits temporarily
vi /etc/nftban/conf.d/ddos/classic.conf
# Reduce DDOS_CLASSIC_SSH_CONN_LIMIT to 3
nftban firewall apply

# 6. Monitor in real-time
nftban firewall stats --live
```

**Post-attack analysis:**
```bash
# Analyze attack patterns
nftban stats show --detailed

# Review Suricata alerts
journalctl -u nftban-suricata --since "1 hour ago" | grep alert

# Generate incident report
nftban stats report --format html --output /tmp/attack-report.html

# Document for future prevention
```

**Contact provider for DDoS mitigation if:**
- Attack exceeds your bandwidth capacity
- Volumetric attack (Gbps-level flooding)
- Application-layer attacks overwhelming resources

### Service Recovery

**Symptoms:** NFTBan or Suricata services not working correctly.

**Diagnostic steps:**

```bash
# 1. Health check - identify specific issues
nftban health check --verbose

# 2. Check service status
systemctl status nftban-core nftban-suricata

# 3. Review logs for errors
journalctl -u nftban-core -n 100
journalctl -u nftban-suricata -n 100

# 4. Verify firewall rules loaded (v2.1: separate ip/ip6 tables)
nft list table ip nftban       # IPv4
nft list table ip6 nftban      # IPv6

# 5. Check configuration syntax
nftban config check
```

**Recovery actions:**

```bash
# Auto-repair common issues
nftban health fix all

# Restart services
systemctl restart nftban-core nftban-suricata

# Reload firewall rules
nftban firewall apply

# If configuration corrupted, restore from backup
tar xzf /backup/nftban/latest.tar.gz etc/nftban/
nftban config reload
systemctl restart nftban-core
```

---

## Compliance and Auditing

### Logging for Compliance

**Enable comprehensive logging with auditd:**

```bash
# Install auditd (if required for compliance)
dnf install audit      # RHEL/Rocky/Alma
apt install auditd     # Debian/Ubuntu

systemctl enable --now auditd
```

**Add NFTBan audit rules in `/etc/audit/rules.d/nftban.rules`:**

```conf
# Monitor NFTBan configuration changes
-w /etc/nftban/ -p wa -k nftban_config

# Monitor Suricata configuration
-w /etc/suricata/ -p wa -k suricata_config

# Monitor firewall changes
-w /usr/sbin/nft -p x -k nftables_exec
-w /usr/bin/nftban -p x -k nftban_exec

# Monitor systemd service changes
-w /etc/systemd/system/nftban-core.service -p wa -k nftban_service
```

**Load audit rules:**
```bash
augenrules --load
systemctl restart auditd
```

### Audit Trail

**Generate audit report:**

```bash
#!/bin/bash
# Save as /usr/local/bin/nftban-audit-report.sh

echo "=== NFTBan Security Audit Report ==="
echo "Generated: $(date)"
echo ""

echo "=== Configuration Changes (Last 30 days) ==="
ausearch -k nftban_config -ts recent | grep -v "type=CONFIG_CHANGE" || echo "No changes"

echo ""
echo "=== Ban Statistics ==="
nftban list banned --stats

echo ""
echo "=== Most Banned IPs (Last 7 days) ==="
journalctl -u nftban-core --since "7 days ago" | grep "Banned" | \
    awk '{print $NF}' | sort | uniq -c | sort -rn | head -20

echo ""
echo "=== Suricata Alerts Summary ==="
journalctl -u nftban-suricata --since "7 days ago" | grep alert | \
    wc -l | xargs echo "Total alerts:"

echo ""
echo "=== Health Check Status ==="
nftban health check

echo ""
echo "=== Feed Update Status ==="
nftban feeds status
```

**Make executable and schedule:**
```bash
chmod +x /usr/local/bin/nftban-audit-report.sh

# Weekly audit report
echo "0 9 * * 1 /usr/local/bin/nftban-audit-report.sh | mail -s 'NFTBan Audit Report' compliance@example.com" | crontab -
```

### Retention Policies

**Configure log retention based on compliance requirements:**

**Example for PCI DSS (requires 1 year retention):**

```conf
# /etc/logrotate.d/nftban
/var/log/nftban/*.log {
    daily
    rotate 365        # Keep 1 year
    compress
    delaycompress
    notifempty
    missingok
    create 0640 nftban nftban
    sharedscripts
}
```

**Suricata logs (dual-output model):**

```conf
# /etc/logrotate.d/nftban-suricata

# Alert-only log (daemon reads this) - low volume
/var/log/nftban/suricata/eve-alerts.json {
    daily
    rotate 7
    compress
    delaycompress
    notifempty
    missingok
    create 0640 suricata nftban
    copytruncate
    size 50M
    postrotate
        systemctl kill -s USR2 suricata.service >/dev/null 2>&1 || true
    endscript
}

# Optional audit log (higher volume when enabled)
/var/log/nftban/suricata/eve-audit.json {
    daily
    rotate 3
    compress
    delaycompress
    notifempty
    missingok
    create 0640 suricata nftban
    copytruncate
    size 100M
}

# Standard Suricata logs
/var/log/nftban/suricata/*.log {
    weekly
    rotate 4
    compress
    delaycompress
    notifempty
    missingok
    create 0640 suricata nftban
    copytruncate
}
```

---

## Security Hardening Checklist

Use this checklist to verify your security posture:

### Initial Setup
- [ ] Whitelist your management IP address
- [ ] Keep console access credentials available
- [ ] Document emergency procedures
- [ ] Test SSH access from backup IP/location

### SSH Security
- [ ] Disable password authentication
- [ ] Use SSH keys only (ED25519 recommended)
- [ ] Disable root login
- [ ] Change default SSH port (optional)
- [ ] Enable 2FA/TOTP (recommended)
- [ ] Set login grace timeout (30s)
- [ ] Limit authentication attempts (MaxAuthTries 3)
- [ ] Restrict allowed users (AllowUsers directive)

### Firewall Configuration
- [ ] Verify deny-by-default policy active
- [ ] Minimize open ports (only what's needed)
- [ ] Enable DDoS protection
- [ ] Configure connection tracking (sysctl)
- [ ] Review firewall rules regularly
- [ ] Test firewall rules before applying

### Intrusion Detection
- [ ] Enable Suricata IDS
- [ ] Configure Suricata rules for your services
- [ ] Set appropriate ban thresholds
- [ ] Test alert triggers
- [ ] Review Suricata logs regularly

### Threat Intelligence
- [ ] Enable threat feeds
- [ ] Configure feed update schedule (6 hours recommended)
- [ ] Enable geo-blocking (if applicable)
- [ ] Download GeoIP database
- [ ] Review blocked countries quarterly

### Monitoring
- [ ] Enable automated health checks (daily)
- [ ] Configure statistics tracking
- [ ] Set up daily email reports
- [ ] Review logs weekly
- [ ] Monitor disk space (log files)
- [ ] Check ban statistics regularly

### Maintenance
- [ ] Schedule regular system updates (weekly)
- [ ] Configure log rotation (prevent disk fill)
- [ ] Set up automated backups (daily)
- [ ] Test restore procedures (quarterly)
- [ ] Document all configuration changes
- [ ] Review security posture weekly

### Advanced
- [ ] Implement rate limiting for services
- [ ] Configure SYN flood protection (sysctl)
- [ ] Set up geo-blocking policies
- [ ] Enable audit logging (auditd) if required
- [ ] Integrate with SIEM (optional)
- [ ] Implement incident response procedures

---

## References

- [Security Architecture](Security-Architecture) - Security model, access control, Polkit, FHS auto-heal
- [CLI Commands Reference](CLI-Commands-Reference) - All CLI commands
- [Configuration Reference](Configuration-Reference) - Full configuration options
- [Suricata IDS Integration](Suricata-IDS-Integration) - Suricata setup and rules
- [Timer Schedule](Timer-Schedule) - Timer architecture (RBL, health, maintenance)
- [Installation Guide](Installation-Guide) - Installation and prerequisites
