# Mode 2: GUI + Prometheus Installation

**Full-featured NFTBan with Web GUI and monitoring**

---

## 🎯 What This Mode Includes

✅ **Everything from Mode 1 PLUS:**
- Web GUI (Go HTTP server on port 3940)
- Prometheus metrics exporter (port 9090)
- Grafana dashboard support
- 3 Go binaries/services:
  1. **nftban-ui** - Web interface HTTP daemon
  2. **nftban-feeds** - Optimized threat feed processor
  3. **nftban-geoip** - Fast GeoIP lookup service

✅ **Enhanced Performance:**
- Feed processing: 5-10x faster (Go vs bash)
- GeoIP lookups: 100x faster (in-memory database)
- Real-time statistics dashboard
- Advanced reporting capabilities

---

## 📋 Prerequisites

### System Requirements
- **OS:** RHEL/Rocky/AlmaLinux 8+ or Fedora 38+
- **RAM:** 2GB minimum, 4GB recommended
- **Disk:** 500MB free space
- **CPU:** 2+ cores recommended
- **Root access**
- **Go 1.21+** (for building binaries)

### Network Requirements
- Outbound HTTPS (443) for feed updates
- SSH access for management
- Port 3940 for Web GUI (can be changed)
- Port 9090 for Prometheus metrics (can be changed)
- SMTP for email alerts (optional)

### Optional Requirements
- **Metrics Backend** (choose ONE):
  - Prometheus server (traditional)
  - VictoriaMetrics (recommended - 10x compression, faster queries)
- Grafana (for dashboards)
- Reverse proxy (nginx/apache) for HTTPS to GUI

### Package Dependencies

See **[Dependencies Reference](Dependencies-Reference)** for complete list.

**Full mode packages needed:**
- Core: nftables, curl, jq, bash, systemd
- IDS: suricata, suricata-update
- Monitoring: prometheus OR victoriametrics, node_exporter
- GUI: golang, gcc, pam-devel, polkit

---

## 🚀 Installation Steps

### Step 1: Download Installation Script

```bash
# Download the full installer (GUI + Prometheus)
curl -sSL https://install.nftban.com/full -o /tmp/install-nftban-full.sh
chmod +x /tmp/install-nftban-full.sh
```

### Step 2: Install Go (if not already installed)

```bash
# Check if Go is installed
go version

# If not installed, install Go 1.21+
curl -OL https://go.dev/dl/go1.21.6.linux-amd64.tar.gz
rm -rf /usr/local/go
tar -C /usr/local -xzf go1.21.6.linux-amd64.tar.gz

# Add to PATH
echo 'export PATH=$PATH:/usr/local/go/bin' >> /etc/profile
source /etc/profile

# Verify installation
go version
```

### Step 3: Run Full Installer

```bash
# Install NFTBan with GUI and Prometheus
/tmp/install-nftban-full.sh
```

**What the installer does:**
1. ✅ Installs all Mode 1 components (NFTables, Fail2ban, etc.)
2. ✅ Builds 3 Go binaries (nftban-ui, nftban-feeds, nftban-geoip)
3. ✅ Installs Prometheus exporters
4. ✅ Sets up systemd services for Go daemons
5. ✅ Configures web GUI on port 3940
6. ✅ Enables metrics collection
7. ✅ Downloads GeoIP database
8. ✅ Configures Prometheus textfile collector

### Step 4: Verify Go Services

```bash
# Check all 3 Go services
systemctl status nftban-ui
systemctl status nftban-feeds
systemctl status nftban-geoip

# Check service logs
journalctl -u nftban-ui -f
journalctl -u nftban-feeds -f
journalctl -u nftban-geoip -f
```

### Step 5: Access Web GUI

```bash
# GUI should be accessible at:
http://YOUR_SERVER_IP:3940

# Default credentials (change immediately!):
Username: admin
Password: nftban
```

### Step 6: Verify Prometheus Metrics

```bash
# Check metrics file
cat /var/lib/node_exporter/textfile_collector/nftban.prom

# Check metrics exporter timer
systemctl status nftban-metrics-exporter.timer

# Manually trigger metrics update
systemctl start nftban-metrics-exporter.service
```

---

## 🏗️ Go Build Requirements

See detailed guide: **[Go-Build-Requirements](Go-Build-Requirements)**

### Three Go Components

#### 1. nftban-ui (Web GUI HTTP Daemon)

**Purpose:** Provides web interface for NFTBan management

**Source:** `/usr/src/nftban/cmd/ui/`

**Build:**
```bash
cd /usr/src/nftban
go build -o /usr/local/bin/nftban-ui ./cmd/ui
```

**Service:** `nftban-ui.service`

**Port:** 3940 (configurable in `/etc/nftban/ui.conf`)

**Features:**
- Dashboard with real-time statistics
- Ban/unban interface
- Whitelist management
- Feed configuration
- Geoban controls
- Log viewer
- Configuration editor

#### 2. nftban-feeds (Threat Feed Processor)

**Purpose:** Fast, optimized threat feed downloading and processing

**Source:** `/usr/src/nftban/cmd/feeds/`

**Build:**
```bash
cd /usr/src/nftban
go build -o /usr/local/bin/nftban-feeds ./cmd/feeds
```

**Service:** `nftban-feeds.service`

**Features:**
- Concurrent feed downloads
- Efficient IP parsing
- Deduplication
- Automatic retries
- Feed health monitoring
- 5-10x faster than bash scripts

**Performance:**
- Bash: ~5-10 seconds per feed
- Go: ~1-2 seconds per feed

#### 3. nftban-geoip (GeoIP Lookup Service)

**Purpose:** Fast GeoIP lookups for country-based blocking

**Source:** `/usr/src/nftban/cmd/geoip/`

**Build:**
```bash
cd /usr/src/nftban
go build -o /usr/local/bin/nftban-geoip ./cmd/geoip
```

**Service:** `nftban-geoip.service`

**Features:**
- In-memory MaxMind GeoIP database
- HTTP API for lookups
- Batch lookup support
- 100x faster than external commands

**Performance:**
- Bash (geoiplookup): ~100-500ms per IP
- Go (in-memory): ~1-5ms per IP

---

## 📁 Directory Structure (Mode 2 Additions)

```
/etc/nftban/
├── ui.conf                     # Web GUI configuration
├── geoip.conf                  # GeoIP service config
└── prometheus.conf             # Metrics configuration

/usr/local/bin/                 # Go binaries
├── nftban-ui                   # Web GUI daemon
├── nftban-feeds                # Feed processor
└── nftban-geoip                # GeoIP service

/usr/lib/nftban/exporters/      # Prometheus exporters
├── nftban_prometheus_exporter.sh
├── nftban_feeds_exporter.sh
├── nftban_ddos_exporter.sh
└── nftban_login_exporter.sh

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

---

## 🔧 Configuration

### Web GUI: `/etc/nftban/ui.conf`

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

### GeoIP Service: `/etc/nftban/geoip.conf`

```bash
# Service settings
GEOIP_ENABLED="true"
GEOIP_MODE="go"                 # Use Go binary
GEOIP_DATABASE_PATH="/var/lib/nftban/geoip/GeoLite2-Country.mmdb"
GEOIP_UPDATE_INTERVAL="86400"   # 24 hours
GEOIP_API_PORT="9091"

# MaxMind settings
GEOIP_MAXMIND_LICENSE_KEY=""    # Optional: for automatic updates
GEOIP_DATABASE_TYPE="country"   # or "city" for more detail
```

### Prometheus: `/etc/nftban/prometheus.conf`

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

### Feeds (Go Mode): `/etc/nftban/conf.d/feeds.conf`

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

---

## 🔐 IMPORTANT: Whitelist Your IP Before Accessing GUI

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
- Only whitelisted IPs can access the HTTPS interface
- This prevents unauthorized access even if credentials are compromised
- Members of the `nftban-web` group (GID 986) need whitelisted IPs

**Additional Firewall Configuration:**

If using firewalld:
```bash
# Allow port 3940 only from your IP
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="YOUR.IP.ADDRESS" port port="3940" protocol="tcp" accept'
firewall-cmd --reload
```

If using direct nftables rules:
```bash
# Allow only whitelisted IP to access GUI
nft add rule inet filter input tcp dport 3940 ip saddr YOUR.IP.ADDRESS accept
nft add rule inet filter input tcp dport 3940 drop
```

---

## 🖥️ Web GUI Features

### Dashboard

Access: `http://YOUR_SERVER:3940/`

**Displays:**
- Total blocked IPs (real-time)
- Ban rate (per hour/day)
- Active modules status
- Feed health
- Recent bans (last 50)
- Top blocked countries
- Charts and graphs

### Ban Management

Access: `http://YOUR_SERVER:3940/bans`

**Features:**
- Search and filter bans
- Manual ban/unban
- Bulk operations
- Import/export ban lists
- Ban history

### Whitelist Management

Access: `http://YOUR_SERVER:3940/whitelist`

**Features:**
- Add/remove whitelist entries
- CIDR range support
- Comments and tagging
- Validation before adding

### Feed Configuration

Access: `http://YOUR_SERVER:3940/feeds`

**Features:**
- Enable/disable feeds
- Manual feed updates
- Feed statistics
- Last update timestamps
- Feed health status

### Geoban Controls

Access: `http://YOUR_SERVER:3940/geoban`

**Features:**
- Country blocking interface
- Country whitelist
- Map visualization
- Bulk country operations
- Test IP lookups

### Log Viewer

Access: `http://YOUR_SERVER:3940/logs`

**Features:**
- Real-time log streaming
- Log filtering
- Search functionality
- Download logs

### Configuration Editor

Access: `http://YOUR_SERVER:3940/config`

**Features:**
- Edit all config files
- Syntax validation
- Configuration backup
- Restart services from GUI

---

## 📊 Metrics Backend (Prometheus or VictoriaMetrics)

NFTBan supports two metrics backends. Choose ONE:

| Feature | Prometheus | VictoriaMetrics |
|---------|------------|-----------------|
| **Compression** | Standard | 10x better |
| **Query Speed** | Good | 20x faster |
| **Memory Usage** | Higher | Lower |
| **Default Port** | 9090 | 8428 |
| **Web UI** | Basic | Built-in VMUI |
| **Recommendation** | Traditional | **Recommended** |

### Enable Metrics via CLI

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

### Available Metrics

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

### Prometheus Configuration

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

### Example Prometheus Queries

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

### VictoriaMetrics Configuration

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

---

## 📈 Grafana Dashboard

> **Note:** Grafana works with both Prometheus and VictoriaMetrics. VictoriaMetrics is 100% Prometheus-compatible for queries.

### Import Dashboard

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

### Dashboard Panels

**Overview:**
- Total blocks gauge
- Ban rate graph
- Module status indicators
- Feed health status

**Detailed Statistics:**
- Blocks by type (feed, geoban, fail2ban)
- Top blocked countries
- Feed performance
- Exporter duration

**Alerts:**
- High ban rate
- Feed update failures
- Exporter errors
- Service health

---

## 🔐 Security Considerations

### 1. Secure the Web GUI

```bash
# Option A: Bind to localhost only and use SSH tunnel
vi /etc/nftban/ui.conf
UI_BIND_ADDRESS="127.0.0.1"

# SSH tunnel from your machine:
ssh -L 3940:localhost:3940 root@YOUR_SERVER

# Access via: http://localhost:3940

# Option B: Use reverse proxy with HTTPS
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

### 2. Firewall the GUI Port

```bash
# Only allow specific IPs to access GUI
nft add rule inet filter input tcp dport 3940 ip saddr YOUR.IP.ADDRESS accept
nft add rule inet filter input tcp dport 3940 drop

# Or use firewalld
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="YOUR.IP.ADDRESS" port port="3940" protocol="tcp" accept'
firewall-cmd --reload
```

### 3. Change Default Password

```bash
# Via CLI
nftban user passwd admin

# Or via Web GUI
# Login → Settings → Change Password
```

### 4. Enable TLS for Web GUI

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

### 5. Restrict Prometheus Metrics

```bash
# Metrics contain no sensitive data, but if concerned:
# Use firewall to restrict access to Prometheus server only
nft add rule inet filter input tcp dport 9100 ip saddr PROMETHEUS.SERVER.IP accept
nft add rule inet filter input tcp dport 9100 drop
```

---

## 🐛 Troubleshooting

### Web GUI Not Accessible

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

### Go Services Failing

```bash
# Check Go binary exists
ls -la /usr/local/bin/nftban-*

# Check service files
systemctl cat nftban-ui
systemctl cat nftban-feeds
systemctl cat nftban-geoip

# Check for port conflicts
ss -tlnp | grep -E '3940|9091'

# Rebuild binaries
cd /usr/src/nftban
go build -o /usr/local/bin/nftban-ui ./cmd/ui
go build -o /usr/local/bin/nftban-feeds ./cmd/feeds
go build -o /usr/local/bin/nftban-geoip ./cmd/geoip

# Restart services
systemctl restart nftban-ui nftban-feeds nftban-geoip
```

### Prometheus Metrics Not Updating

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

### GeoIP Lookups Failing

```bash
# Check service
systemctl status nftban-geoip

# Check database exists
ls -la /var/lib/nftban/geoip/*.mmdb

# Download database manually
curl -L "https://download.maxmind.com/app/geoip_download?edition_id=GeoLite2-Country&license_key=YOUR_KEY&suffix=tar.gz" -o /tmp/geoip.tar.gz
tar -xzf /tmp/geoip.tar.gz -C /var/lib/nftban/geoip --strip-components=1

# Test lookup
curl http://localhost:9091/lookup?ip=8.8.8.8
```

---

## 📈 Performance Optimization

### For High-Traffic Servers

```bash
# Increase Go service workers
vi /etc/nftban/ui.conf
UI_WORKERS="8"                  # Default: 4

# Increase feed concurrency
vi /etc/nftban/conf.d/feeds.conf
FEEDS_CONCURRENT_DOWNLOADS="10" # Default: 5

# Use SSD for GeoIP database
# Move to SSD mount if available
mv /var/lib/nftban/geoip /mnt/ssd/nftban-geoip
ln -s /mnt/ssd/nftban-geoip /var/lib/nftban/geoip
```

### Memory Optimization

```bash
# Limit Go memory usage via systemd
vi /etc/systemd/system/nftban-ui.service

[Service]
MemoryMax=256M
MemoryHigh=200M

systemctl daemon-reload
systemctl restart nftban-ui
```

---

## 📚 Additional Resources

- **Go Build Requirements:** [Go-Build-Requirements](Go-Build-Requirements)
- **Prometheus Setup:** [Prometheus-Setup](Prometheus-Setup)
- **Metrics Reference:** [Metrics-Reference](Metrics-Reference)
- **Grafana Dashboards:** [Grafana-Dashboards](Grafana-Dashboards)
- **Troubleshooting:** [Troubleshooting](Troubleshooting)

---

**Installation complete!** Access your NFTBan Web GUI at `http://YOUR_SERVER:3940`

**Next Steps:**
- 🔹 Secure the Web GUI (HTTPS, firewall)
- 🔹 Change default password
- 🔹 Configure Prometheus scraping
- 🔹 Import Grafana dashboard
- 🔹 Enable all desired feeds
- 🔹 Configure geoban if needed
