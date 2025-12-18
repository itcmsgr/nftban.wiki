# Choosing Your NFTBan Installation Mode

**Quick Decision Guide**

---

## 🤔 Which Mode Should I Choose?

Use this guide to select the right installation mode for your infrastructure.

---

## 📊 Comparison Table

| Feature | Mode 1: CLI-Only | Mode 2: GUI + Prometheus |
|---------|------------------|--------------------------|
| **NFTables Firewall** | ✅ Yes | ✅ Yes |
| **Fail2ban Integration** | ✅ Yes | ✅ Yes |
| **Login Alerts** | ✅ Yes (bash) | ✅ Yes (bash) |
| **Threat Feeds** | ✅ Yes (bash) | ✅ Yes (Go optimized) |
| **Portscan Detection** | ✅ Yes | ✅ Yes |
| **DDoS Protection** | ✅ Yes | ✅ Yes |
| **Geoban** | ✅ Yes (basic) | ✅ Yes (Go GeoIP) |
| **Web GUI** | ❌ No | ✅ Yes |
| **Prometheus Metrics** | ❌ No | ✅ Yes |
| **Grafana Dashboards** | ❌ No | ✅ Yes |
| **Go Binaries** | ❌ No | ✅ Yes (3 daemons) |
| **RAM Usage** | ~50MB | ~200MB |
| **CPU Usage** | Minimal | Moderate |
| **Disk Space** | ~100MB | ~500MB |

---

## 🖥️ Mode 1: CLI-Only

**Choose this if:**
- ✅ You have a low-end VPS (1GB RAM or less)
- ✅ You want minimal resource usage
- ✅ You prefer command-line management
- ✅ You don't need monitoring dashboards
- ✅ You're running a small website or service
- ✅ You want maximum performance with minimal overhead

**What you get:**
- NFTables firewall with all protection features
- Fail2ban integration for service protection
- Login alerts via email (bash scripts)
- Threat feed blocking (bash processing)
- Portscan detection and banning
- DDoS protection rules
- Basic geoban support
- Complete CLI commands (`nftban` command)
- JSON export capability

**What you DON'T get:**
- No web interface
- No Prometheus metrics
- No Grafana dashboards
- No Go binaries (nftban-geoip, nftban-feeds, nftban-ui)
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
- **Web GUI** (Go HTTP server on port 3940)
  - Visual dashboard
  - Real-time statistics
  - Configuration management
  - Log viewer
  - Block/unblock interface

- **Prometheus Metrics** (port 9090)
  - 50+ metrics exposed
  - Block counts, set sizes
  - Module status monitoring
  - Performance metrics
  - Feed health tracking

- **3 Go Binaries/Services:**
  1. **nftban-geoip** - Fast GeoIP lookups
  2. **nftban-feeds** - Optimized threat feed processing
  3. **nftban-ui** - HTTP daemon for web interface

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
# Stop and disable GUI services
systemctl stop nftban-ui nftban-feeds nftban-geoip
systemctl disable nftban-ui nftban-feeds nftban-geoip

# Uninstall Go binaries (optional)
rm -f /usr/local/bin/nftban-{ui,feeds,geoip}

# Your firewall continues working with bash scripts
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

**Mode 1 (Bash):**
- Processing time: ~5-10 seconds per feed
- Memory usage: 20-30 MB during processing
- Method: grep, awk, nft commands

**Mode 2 (Go):**
- Processing time: ~1-2 seconds per feed
- Memory usage: 10-15 MB during processing
- Method: Compiled binary with optimized parsing

### GeoIP Lookups

**Mode 1 (Bash):**
- Lookup time: ~100-500ms per IP
- Method: External geoiplookup command

**Mode 2 (Go):**
- Lookup time: ~1-5ms per IP
- Method: In-memory MaxMind database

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
