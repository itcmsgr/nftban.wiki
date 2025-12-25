# Go Build Requirements

**Building the Go components for NFTBan**

---

## 🎯 Overview

NFTBan requires **2 Go binaries**:

**Mode 1 (CLI-Only):**
1. **nftban-core** - Core operations (ban, unban, geoip, feeds)

**Mode 2 (GUI + Prometheus):**
1. **nftban-core** - (same as Mode 1)
2. **nftban-ui** - Web GUI HTTP server (port **3940**)

All binaries are located in `/home/gituser/github/nftban/cmd/`

---

## 📋 Prerequisites

### System Requirements
- **Go 1.21+** (tested with 1.21.6)
- **GCC** (for CGO compilation - PAM authentication)
- **PAM development headers** (`pam-devel` package)
- **Root access** for installation

### Install Go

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

### Install Build Dependencies

```bash
# RHEL/Rocky/AlmaLinux
dnf install -y gcc pam-devel

# Fedora
dnf install -y gcc pam-devel

# Debian/Ubuntu (if needed)
apt-get install -y gcc libpam0g-dev
```

---

## 🏗️ Component 1: nftban-core (Core Operations)

**Purpose:** Core functionality - ban, unban, geoip lookups, feed processing

**Source:** `/home/gituser/github/nftban/cmd/nftban-core/`

**Version:** 1.0.x

**Type:** CLI tool (no daemon)

### Features

- **Ban/Unban operations** - Add/remove IPs from blacklist
- **GeoIP lookups** - Fast in-memory MaxMind database
- **Feed processing** - Optimized threat feed parsing
- **IP validation** - IPv4/IPv6 support
- **Set management** - nftables set operations

### Build Command

```bash
cd /home/gituser/github/nftban

# Build nftban-core
go build -o /usr/lib/nftban/bin/nftban-core ./cmd/nftban-core

# Verify binary
/usr/lib/nftban/bin/nftban-core --version
```

---

## 🏗️ Component 2: nftban-ui (Web GUI)

**Purpose:** HTTP web interface for NFTBan management

**Source:** `/home/gituser/github/nftban/cmd/nftban-ui/`

**Version:** 1.0.x

**Port:** **3940** (HTTP, configurable)

### Features

- **PAM Authentication** (uses system users)
- **JWT session management**
- **Modern web UI** (embedded static files)
- **REST API** (50+ endpoints)
- **Prometheus metrics** (internal exporter)
- **TLS required** (HTTPS only)
- **Security hardening** (systemd)

### Build Command

```bash
cd /home/gituser/github/nftban

# Build nftban-ui
go build -o /usr/sbin/nftban-ui ./cmd/nftban-ui

# Verify binary
/usr/sbin/nftban-ui --version
```

### Build with Metadata (Production)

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

### Configuration File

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
REQUIRED_GROUP=nftban-web
BLOCK_ROOT_LOGIN=true
MAX_LOGIN_ATTEMPTS=5
LOCKOUT_DURATION=15
```

### Generate TLS Certificates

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

### Systemd Service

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

### Enable and Start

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

### Access Web GUI

```bash
# Access via HTTPS (port 3940, NOT 8080!)
https://YOUR_SERVER_IP:3940

# Default login: use system PAM users (e.g., your regular user account)
# User must be in 'nftban-web' group
```

### Create Web Users

```bash
# Create dedicated web user (optional)
useradd -r -s /sbin/nologin -d /var/lib/nftban nftban-webadmin

# Create group for web access
groupadd nftban-web

# Add users to web group
usermod -aG nftban-web your_username
usermod -aG nftban-web nftban-webadmin

# Set password
passwd your_username
```

---

## 📊 Summary Table

| Component | Type | Location | Purpose | Required For |
|-----------|------|----------|---------|--------------|
| **nftban-core** | CLI Tool | `/usr/lib/nftban/bin/` | Ban, unban, geoip, feeds | Mode 1 & 2 |
| **nftban-ui** | Service | `/usr/sbin/` | Web GUI (port 3940) | Mode 2 only |

**Key Points:**
- **nftban-core** is ALWAYS required (both modes)
- **nftban-ui** is ONLY for Mode 2 (GUI + Prometheus)
- All geoip and feed operations are in nftban-core (no separate binaries)

### Build Command

```bash
cd /home/gituser/github/nftban-dev

# Build nftban-feeds
go build -o /usr/sbin/nftban-feeds ./cmd/nftban-feeds

# Verify binary
/usr/sbin/nftban-feeds --version
# Output: nftban-feeds v0.6.0
```

### Usage

```bash
# Parse feed from stdin
cat /tmp/firehol_level1.netset | /usr/sbin/nftban-feeds --action parse > /tmp/cleaned_ips.txt

# Or with curl
curl -s https://iplists.firehol.org/files/firehol_level1.netset | /usr/sbin/nftban-feeds > /tmp/ips.txt

# The tool:
# - Removes comments (lines starting with #)
# - Validates IP addresses and CIDR blocks
# - Deduplicates entries
# - Outputs only valid IPs/CIDRs (one per line)
```

### Integration with NFTBan

The bash feed scripts in `/usr/lib/nftban/modules/feeds.sh` detect and use `nftban-feeds` if available:

```bash
# Auto-detection in feeds module
if command -v nftban-feeds &>/dev/null; then
    # Use Go binary (fast!)
    curl -s "$FEED_URL" | nftban-feeds --action parse
else
    # Fallback to bash (slower)
    curl -s "$FEED_URL" | grep -vE '^#|^$' | awk '{print $1}'
fi
```

### Performance Comparison

**Test:** Parse FIREHOL_LEVEL1 feed (10,056 IPs)

```bash
# Bash method (slow)
time curl -s https://iplists.firehol.org/files/firehol_level1.netset | \
  grep -vE '^#|^$' | awk '{print $1}' | sort -u > /tmp/bash.txt
# Real: 5.2 seconds

# Go method (fast)
time curl -s https://iplists.firehol.org/files/firehol_level1.netset | \
  nftban-feeds > /tmp/go.txt
# Real: 0.3 seconds

# Speedup: 17x faster!
```

### No Service Required

Unlike `nftban-ui` and `nftban-geoip`, the `nftban-feeds` binary is a **CLI tool** and does not run as a daemon. It's invoked by bash scripts when updating feeds.

---

## 🏗️ Component 3: nftban-geoip (GeoIP Lookup)

**Purpose:** Fast in-memory GeoIP lookups (10-30x faster than bash)

**Source:** `/home/gituser/github/nftban-dev/cmd/nftban-geoip/main.go`

**Version:** 0.6.0

**Type:** CLI tool (stdin/stdout)

### Features

- **MaxMind GeoLite2** database support
- **In-memory lookups** (extremely fast: ~1-5ms per IP)
- **Batch mode** (process multiple IPs via stdin)
- **Single IP mode** (command-line)
- **City and Country** data

### Build Command

```bash
cd /home/gituser/github/nftban-dev

# Build nftban-geoip
go build -o /usr/sbin/nftban-geoip ./cmd/nftban-geoip

# Verify binary
/usr/sbin/nftban-geoip --version
# Output: nftban-geoip v0.6.0
```

### Download GeoIP Database

```bash
# Create directory
mkdir -p /var/lib/nftban

# Option 1: Download GeoLite2-City (recommended - includes city data)
curl -L "https://git.io/GeoLite2-City.mmdb" -o /var/lib/nftban/GeoLite2-City.mmdb

# Option 2: Download GeoLite2-Country (smaller, faster, country-only)
curl -L "https://git.io/GeoLite2-Country.mmdb" -o /var/lib/nftban/GeoLite2-Country.mmdb

# Set permissions
chown nftban:nftban /var/lib/nftban/GeoLite2-*.mmdb
chmod 644 /var/lib/nftban/GeoLite2-*.mmdb
```

**Note:** MaxMind now requires a (free) license key for official downloads. Use the links above for mirrors, or register at https://dev.maxmind.com/geoip/geolite2-free-geolocation-data

### Usage

```bash
# Single IP lookup
/usr/sbin/nftban-geoip --ip 8.8.8.8
# Output: 8.8.8.8,United States,US,Mountain View

# Batch mode (process multiple IPs)
echo -e "8.8.8.8\n1.1.1.1\n9.9.9.9" | /usr/sbin/nftban-geoip --batch
# Output:
# 8.8.8.8,United States,US,Mountain View
# 1.1.1.1,Australia,AU,Sydney
# 9.9.9.9,United States,US,Berkeley

# Custom database path
/usr/sbin/nftban-geoip --db /path/to/GeoLite2-Country.mmdb --ip 8.8.8.8
```

### Output Format

```
IP,Country,CountryCode,City
```

- **IP:** The queried IP address
- **Country:** Full country name (e.g., "United States")
- **CountryCode:** ISO 2-letter code (e.g., "US")
- **City:** City name (or "Unknown" if using Country database)

### Integration with NFTBan Geoban

The geoban module automatically detects and uses `nftban-geoip` if available:

```bash
# Auto-detection in geoban module
if command -v nftban-geoip &>/dev/null; then
    # Use Go binary (fast!)
    COUNTRY=$(nftban-geoip --ip "$IP" | cut -d, -f3)
else
    # Fallback to external command (slow)
    COUNTRY=$(geoiplookup "$IP" | awk -F': ' '{print $2}' | cut -d',' -f1)
fi
```

### Performance Comparison

**Test:** Lookup 1,000 IP addresses

```bash
# Bash method (geoiplookup command)
time while read ip; do geoiplookup "$ip" >/dev/null; done < ips.txt
# Real: 3 minutes 20 seconds

# Go method (nftban-geoip batch mode)
time cat ips.txt | nftban-geoip --batch > /tmp/results.txt
# Real: 8 seconds

# Speedup: 25x faster!
```

### No Service Required

Like `nftban-feeds`, the `nftban-geoip` binary is a **CLI tool** and does not run as a daemon. It's invoked by bash scripts when performing geoban operations.

---

## 📊 Summary of Go Components

| Component | Type | Port | Purpose | Performance Gain |
|-----------|------|------|---------|------------------|
| **nftban-ui** | Service | 3940 (HTTPS) | Web GUI | N/A (new feature) |
| **nftban-feeds** | CLI Tool | N/A | Feed parsing | 20-50x faster |
| **nftban-geoip** | CLI Tool | N/A | GeoIP lookups | 10-30x faster |

---

## 🔨 Build All Components (Quick Script)

```bash
#!/bin/bash
# Build all 3 Go components

set -e

cd /home/gituser/github/nftban-dev

echo "Building nftban-ui..."
go build -o /usr/sbin/nftban-ui ./cmd/nftban-ui

echo "Building nftban-feeds..."
go build -o /usr/sbin/nftban-feeds ./cmd/nftban-feeds

echo "Building nftban-geoip..."
go build -o /usr/sbin/nftban-geoip ./cmd/nftban-geoip

echo "Setting permissions..."
chmod 755 /usr/sbin/nftban-ui
chmod 755 /usr/sbin/nftban-feeds
chmod 755 /usr/sbin/nftban-geoip
chown root:root /usr/sbin/nftban-{ui,feeds,geoip}

echo "Verifying..."
/usr/sbin/nftban-ui --version
/usr/sbin/nftban-feeds --version
/usr/sbin/nftban-geoip --version

echo "✅ All components built successfully!"
```

Save as `/tmp/build-nftban-go.sh` and run:

```bash
chmod +x /tmp/build-nftban-go.sh
/tmp/build-nftban-go.sh
```

---

## 🧪 Testing

### Test nftban-ui

```bash
# Start in foreground (for testing)
/usr/sbin/nftban-ui --config /etc/nftban/ui.conf --port 3940

# In another terminal, test API
curl -k https://localhost:3940/api/v1/status
```

### Test nftban-feeds

```bash
# Test with sample feed
echo -e "8.8.8.8\n# Comment\n1.1.1.1\ninvalid\n8.8.8.8" | /usr/sbin/nftban-feeds
# Expected output:
# 8.8.8.8
# 1.1.1.1
# (duplicates and invalid entries removed)
```

### Test nftban-geoip

```bash
# Download database first
curl -L "https://git.io/GeoLite2-City.mmdb" -o /var/lib/nftban/GeoLite2-City.mmdb

# Test single IP
/usr/sbin/nftban-geoip --ip 8.8.8.8

# Test batch
echo -e "8.8.8.8\n1.1.1.1" | /usr/sbin/nftban-geoip --batch
```

---

## 🐛 Troubleshooting

### Build Fails with PAM Error

```bash
# Error: pam.h: No such file or directory

# Solution: Install PAM development headers
dnf install -y pam-devel
```

### nftban-ui Won't Start (TLS Error)

```bash
# Error: failed to load TLS certificate

# Solution: Generate certificates
mkdir -p /etc/nftban/ssl
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/nftban/ssl/key.pem \
  -out /etc/nftban/ssl/cert.pem
```

### nftban-geoip Database Not Found

```bash
# Error: GeoIP database not found

# Solution: Download database
curl -L "https://git.io/GeoLite2-City.mmdb" -o /var/lib/nftban/GeoLite2-City.mmdb
```

### Permission Denied Errors

```bash
# Ensure proper ownership
chown -R nftban:nftban /var/lib/nftban
chown -R nftban:nftban /var/log/nftban
chown -R nftban:nftban /etc/nftban/ssl
chmod 600 /etc/nftban/ssl/key.pem
```

---

## 📚 Additional Resources

- **Mode 2 Installation:** [Mode-2-GUI-Prometheus-Installation](Mode-2-GUI-Prometheus-Installation)
- **Prometheus Setup:** [Prometheus-Setup](Prometheus-Setup)
- **Troubleshooting:** [Troubleshooting](Troubleshooting)
- **Architecture:** [Architecture](Architecture)

---

**Build complete!** You now have all 3 Go components installed.

**Access Web GUI:** `https://YOUR_SERVER:3940`
