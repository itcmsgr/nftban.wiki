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

## 📊 Installation Modes Explained

**IMPORTANT:** Both modes give you access to ALL features. The difference is what's **installed by default** and **enabled automatically**.

| Feature | Mode 1: CLI-Only | Mode 2: GUI + Prometheus |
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

---

## 🖥️ Mode 1: CLI-Only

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
nftban metrics enable        # Prometheus metrics
```

**Key advantage:** Start minimal, grow as needed. No resource waste on unused features.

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
- ✅ You want everything enabled from day one
- ✅ You need monitoring and metrics out-of-the-box
- ✅ You use Prometheus/Grafana infrastructure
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

- **Prometheus Metrics** (port 9090)
  - 50+ firewall metrics
  - Block counts and set sizes
  - Module health monitoring
  - Performance tracking
  - Feed status indicators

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

**Yes! Modes are just installation presets. You can add/remove components anytime.**

### Add Components to Mode 1 (Upgrade)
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

### Remove Components from Mode 2 (Downgrade)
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
- ✅ Login monitoring (built-in detection module)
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
