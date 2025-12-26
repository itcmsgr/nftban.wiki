# Choosing Your NFTBan Installation Mode

**Quick Decision Guide**

---

## ⚠️ Before You Begin

**Important:** NFTBan uses nftables and cannot coexist with other firewall systems.

Before installing, you must disable any conflicting firewalls:
- **firewalld** (RHEL/CentOS/Fedora)
- **iptables service** (legacy systems)
- **ufw** (Ubuntu/Debian)

👉 **[See Firewall Conflict Detection Guide](Firewall-Conflict-Detection)** - Automatic detection and safe migration instructions.

---

## 🤔 Which Mode Should I Choose?

Use this guide to select the right installation mode for your infrastructure.

---

## 📊 Comparison Table

| Feature | Mode 1: CLI-Only | Mode 2: GUI + Prometheus |
|---------|------------------|--------------------------|
| **NFTables Firewall** | ✅ Yes | ✅ Yes |
| **nftban-core Binary** | ✅ Yes (ban, unban, geoip, feeds) | ✅ Yes |
| **Login Monitoring** | ✅ Yes | ✅ Yes |
| **Login Alerts** | ✅ Yes (email) | ✅ Yes (email) |
| **Threat Feeds** | ✅ Yes | ✅ Yes |
| **Portscan Detection** | ✅ Yes | ✅ Yes |
| **DDoS Protection** | ✅ Yes | ✅ Yes |
| **Geographic Blocking** | ✅ Yes | ✅ Yes |
| **Web GUI** | ❌ No | ✅ Yes (nftban-ui) |
| **Prometheus Metrics** | ❌ No | ✅ Yes |
| **Grafana Dashboards** | ❌ No | ✅ Yes |
| **Suricata IDS** | ❌ No | ✅ Yes |
| **RAM Usage** | ~50MB | ~200MB |
| **CPU Usage** | Minimal | Moderate |
| **Disk Space** | ~100MB | ~500MB |

---

## 🖥️ Mode 1: CLI-Only (Low Resources)

**Choose this if:**
- ✅ You have limited resources (1GB RAM or less)
- ✅ You want minimal resource usage
- ✅ You prefer command-line management
- ✅ You don't need monitoring dashboards
- ✅ You're running a small website or service
- ✅ You want maximum performance with minimal overhead

**What you get:**
- **nftban-core** binary (ban, unban, geoip, feeds operations)
- NFTables firewall with all protection features
- Login monitoring module (detects failed logins, brute force)
- Login alerts via email
- Threat feed blocking
- Portscan detection and banning
- DDoS protection rules
- Geographic blocking (GeoBan)
- Complete CLI commands (`nftban` command)
- JSON export capability

**What you DON'T get:**
- No web interface (nftban-ui)
- No Prometheus metrics
- No Grafana dashboards
- No Suricata IDS integration
- No advanced statistics UI

**Typical Use Cases:**
- Personal VPS hosting
- Small business websites
- Development servers
- Budget-constrained environments
- Embedded systems or edge devices

---

## 🚀 Mode 2: GUI + Prometheus

**Choose this if:**
- ✅ You have adequate resources (2GB+ RAM)
- ✅ You want a web interface for management
- ✅ You need monitoring and metrics
- ✅ You use Prometheus/Grafana infrastructure
- ✅ You manage multiple servers centrally
- ✅ You want optimized Go-based services
- ✅ You need advanced reporting and statistics

**What you get (everything from Mode 1 PLUS):**
- **Web GUI** (nftban-ui binary - Go HTTP server on port 3940)
  - Visual dashboard
  - Real-time statistics
  - Configuration management
  - Log viewer
  - Block/unblock interface
  - REST API for automation

- **Prometheus Metrics** (port 9090)
  - 50+ metrics exposed
  - Block counts, set sizes
  - Module status monitoring
  - Performance metrics
  - Feed health tracking

- **Suricata IDS Integration**
  - Deep packet inspection
  - Advanced threat detection
  - IDS-based scoring and banning

- **Grafana Support**
  - Pre-built dashboards
  - Alert rules
  - Historical data visualization

**Typical Use Cases:**
- Production web servers
- Enterprise environments
- Managed hosting providers
- Security-focused deployments
- Servers with existing Prometheus/Grafana
- Multi-server management

---

## ⚖️ Decision Flow Chart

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

---

## 🔄 Can I Switch Modes Later?

**Yes!** You can upgrade or downgrade at any time.

### Upgrade from Mode 1 → Mode 2
```bash
# Your existing firewall rules remain intact
# Simply install the additional components:
curl -sSL https://install.nftban.com/upgrade-to-gui | bash
```

### Downgrade from Mode 2 → Mode 1
```bash
# Disable GUI and Suricata
nftban gui disable

# This will:
# - Stop nftban-ui service
# - Disable Suricata IDS
# - Disable Prometheus metrics
# - Keep nftban-core (still needed for CLI operations)
# - Your firewall continues working normally
```

---

## 💾 Resource Requirements Details

### Mode 1: CLI-Only
```
RAM:         50-100 MB
CPU:         < 1% average
Disk:        100 MB
Network:     Minimal (feed updates)
Processes:   5-8
```

### Mode 2: GUI + Prometheus
```
RAM:         200-300 MB
CPU:         2-5% average
Disk:        500 MB
Network:     Moderate (metrics scraping)
Processes:   12-15
```

---

## 🔐 Security Considerations

Both modes provide the **same security features**:
- ✅ NFTables firewall protection
- ✅ Fail2ban integration
- ✅ Threat feed blocking
- ✅ DDoS protection
- ✅ Portscan detection
- ✅ Geoban capability

Mode 2 adds:
- ⚠️ Web UI port exposure (8080) - should be firewalled or use reverse proxy
- ⚠️ Prometheus metrics port (9090) - contains no sensitive data

**Recommendation:** If security is your top priority and you don't need GUI, choose Mode 1 for minimal attack surface.

---

## 📈 Performance Comparison

### Threat Feed Processing

**Both Modes (nftban-core):**
- Processing time: ~1-2 seconds per feed
- Memory usage: 10-15 MB during processing
- Method: Go binary with optimized parsing
- Same performance in both modes

### GeoIP Lookups

**Both Modes (nftban-core):**
- Lookup time: ~1-5ms per IP
- Method: In-memory MaxMind database (nftban-core)
- Same performance in both modes

### Difference

The main difference is **not performance**, but **features**:
- Mode 1: CLI-only management
- Mode 2: + Web GUI + Prometheus + Suricata IDS

---

## 🎯 Recommendations by Server Type

### VPS / Cloud Server (1GB RAM)
👉 **Mode 1: CLI-Only**
- Minimal overhead
- All protection features
- Command-line management

### VPS / Cloud Server (2GB+ RAM)
👉 **Mode 2: GUI + Prometheus**
- Full monitoring capability
- Web interface convenience
- Better long-term visibility

### Dedicated Server
👉 **Mode 2: GUI + Prometheus**
- Ample resources available
- Justify investment with monitoring
- Easier management

### Embedded / Edge Device
👉 **Mode 1: CLI-Only**
- Resource constraints critical
- No need for GUI on edge devices
- Minimal footprint

### Production Web Server
👉 **Mode 2: GUI + Prometheus**
- Monitoring is essential
- Quick incident response via GUI
- Integration with existing observability stack

---

## 📝 Summary

**Choose Mode 1 if:**
- Limited resources (< 2GB RAM)
- Prefer CLI management
- Want minimal overhead
- Don't need monitoring dashboards

**Choose Mode 2 if:**
- Have adequate resources (2GB+ RAM)
- Want web GUI convenience
- Need Prometheus metrics
- Use Grafana for visualization
- Manage production workloads

---

**Next Steps:**
- 🔹 [Install Mode 1: CLI-Only](Mode-1-CLI-Only-Installation)
- 🔹 [Install Mode 2: GUI + Prometheus](Mode-2-GUI-Prometheus-Installation)
- 🔹 [Go Build Requirements](Go-Build-Requirements) (Mode 2 only)
- 🔹 [Return to Home](Home)
