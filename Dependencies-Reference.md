# Dependencies Reference

**Version:** 1.0.0 | **Updated:** December 2025

This page documents all NFTBan dependencies organized by installation profile.

---

## Quick Reference

| Profile | Required Packages | Use Case |
|---------|------------------|----------|
| **Core Only** | nftables, curl, jq, bash, systemd | Basic firewall |
| **+ IDS** | + suricata, suricata-update | Intrusion detection |
| **+ Monitoring** | + prometheus, node_exporter | Metrics & dashboards |
| **+ GUI** | + PAM, golang, polkit | Web interface |
| **Full** | All of the above | Complete system |

---

## Installation Profiles

### Profile A: Core Installation (Minimal)

**Use case:** Servers that just need IP blocking, no GUI

| Package | RHEL/Rocky/Alma | Debian/Ubuntu | Purpose |
|---------|-----------------|---------------|---------|
| **nftables** | `nftables` | `nftables` | Firewall mechanism |
| **curl** | `curl` | `curl` | Download threat feeds |
| **jq** | `jq` | `jq` | Parse JSON configs & feeds |
| **bash** | `bash` | `bash` | Shell scripts |
| **systemd** | `systemd` | `systemd` | Service management |
| **iproute** | `iproute` | `iproute2` | IP address detection |

**Install:**
```bash
# RHEL/Rocky/Alma/CentOS
dnf install -y nftables curl jq bash systemd iproute

# Debian/Ubuntu
apt-get install -y nftables curl jq bash systemd iproute2
```

---

### Profile B: IDS Integration (Core + Suricata)

**Use case:** Servers needing advanced threat detection

| Package | RHEL/Rocky/Alma | Debian/Ubuntu | Purpose |
|---------|-----------------|---------------|---------|
| *All from Profile A* | | | |
| **suricata** | `suricata` | `suricata` | IDS engine |
| **suricata-update** | `suricata-update` | `python3-suricata-update` | Rule updates |

**Note:** RHEL family requires **EPEL** repository.

**Install:**
```bash
# RHEL/Rocky/Alma/CentOS
dnf install -y epel-release
dnf install -y suricata suricata-update

# Debian/Ubuntu
apt-get install -y suricata python3-suricata-update
```

---

### Profile C: Monitoring (Core + Prometheus)

**Use case:** Need dashboards and metrics

| Package | RHEL/Rocky/Alma | Debian/Ubuntu | Purpose |
|---------|-----------------|---------------|---------|
| *All from Profile A* | | | |
| **prometheus** | See note below | `prometheus` | Metrics database |
| **node_exporter** | See note below | `prometheus-node-exporter` | System metrics |

**RHEL/CentOS Note:** Prometheus is NOT available in standard repos for CentOS 9/10. See [Prometheus Binary Installation](#prometheus-binary-installation-rhelcentos) below.

**Install (Debian/Ubuntu only):**
```bash
apt-get install -y prometheus prometheus-node-exporter
```

---

### Profile D: GUI (Full Installation)

**Use case:** Complete management with web interface

| Package | RHEL/Rocky/Alma | Debian/Ubuntu | Purpose | Type |
|---------|-----------------|---------------|---------|------|
| *All from Profiles A+B+C* | | | | |
| **golang** | `golang` | `golang-go` | Build Go binaries | BUILD |
| **gcc** | `gcc` | `gcc` | CGO compilation | BUILD |
| **pam-devel** | `pam-devel` | `libpam0g-dev` | PAM headers | BUILD |
| **polkit** | `polkit` | `policykit-1` | Authorization | RUNTIME |
| **PAM** | `pam` | `libpam0g` | Authentication | RUNTIME |

**Install:**
```bash
# RHEL/Rocky/Alma/CentOS
dnf install -y golang gcc pam-devel polkit pam

# Debian/Ubuntu
apt-get install -y golang-go gcc libpam0g-dev policykit-1 libpam0g
```

---

## Package Name Mapping

NFTBan uses abstract package keys that map to distro-specific names:

| Abstract Key | RHEL Family | Debian Family | Config Location |
|-------------|-------------|---------------|-----------------|
| `nftables` | nftables | nftables | distros/*.conf |
| `curl` | curl | curl | distros/*.conf |
| `jq` | jq | jq | distros/*.conf |
| `suricata` | suricata | suricata | distros/*.conf |
| `suricata_update` | suricata-update | python3-suricata-update | distros/*.conf |
| `mail` | s-nail | mailutils | distros/*.conf |
| `golang` | golang | golang-go | distros/*.conf |
| `iproute` | iproute | iproute2 | distros/*.conf |
| `prometheus` | golang-github-prometheus | prometheus | distros/*.conf |
| `node_exporter` | golang-github-prometheus-node-exporter | prometheus-node-exporter | distros/*.conf |

**Config files:** `/etc/nftban/distros/`

---

## Go Module Dependencies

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

## Runtime Components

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

## Known Issues & Workarounds

### Prometheus Binary Installation (RHEL/CentOS)

**Issue:** Prometheus is NOT available in repos for CentOS 9, CentOS 10, RHEL 9, Rocky 9, Alma 9.

**Workaround:**
```bash
cd /tmp

# Download Prometheus
PROM_VER="2.54.1"
wget https://github.com/prometheus/prometheus/releases/download/v${PROM_VER}/prometheus-${PROM_VER}.linux-amd64.tar.gz
tar xzf prometheus-${PROM_VER}.linux-amd64.tar.gz
cp prometheus-${PROM_VER}.linux-amd64/{prometheus,promtool} /usr/local/bin/
chmod +x /usr/local/bin/{prometheus,promtool}

# Download Node Exporter
NODE_VER="1.8.2"
wget https://github.com/prometheus/node_exporter/releases/download/v${NODE_VER}/node_exporter-${NODE_VER}.linux-amd64.tar.gz
tar xzf node_exporter-${NODE_VER}.linux-amd64.tar.gz
cp node_exporter-${NODE_VER}.linux-amd64/node_exporter /usr/local/bin/
chmod +x /usr/local/bin/node_exporter
```

### EPEL Repository (RHEL Family)

**Issue:** Some packages (suricata, fail2ban) require EPEL.

**Solution:**
```bash
dnf install -y epel-release
```

---

## Feature to Package Mapping

| Feature | Required Packages | Optional |
|---------|------------------|----------|
| **IP Banning** | nftables, jq | - |
| **Feed Downloads** | curl, jq | wget |
| **GeoIP Lookup** | Go binary (built-in) | - |
| **Login Monitor** | systemd, jq | mail (alerts) |
| **Fail2ban Integration** | fail2ban | - |
| **Suricata IDS** | suricata, suricata-update | - |
| **CLI** | bash, jq, nftables | - |
| **GUI** | golang, PAM, polkit, systemd | prometheus |
| **Metrics** | prometheus, node_exporter | grafana |
| **Email Alerts** | mail (s-nail/mailutils) | - |

---

## Version Requirements

| Component | Minimum | Recommended | Notes |
|-----------|---------|-------------|-------|
| Linux Kernel | 4.18 | 5.10+ | For nftables support |
| nftables | 0.9.3 | 1.0.0+ | Core requirement |
| bash | 4.0 | 5.0+ | For shell scripts |
| systemd | 219 | 240+ | Service management |
| Go (build) | 1.21 | 1.22+ | For GUI build |
| Suricata | 6.0 | 7.0+ | IDS integration |
| Prometheus | 2.30 | 2.54+ | Metrics (optional) |

---

## Supported Distributions

| Distribution | Version | Status | Notes |
|--------------|---------|--------|-------|
| **Debian** | 11 (Bullseye) | Full | All packages in repos |
| **Debian** | 12 (Bookworm) | Full | All packages in repos |
| **Ubuntu** | 22.04 LTS | Full | All packages in repos |
| **Ubuntu** | 24.04 LTS | Full | All packages in repos |
| **Rocky Linux** | 8, 9 | Partial | Prometheus needs binary install |
| **AlmaLinux** | 8, 9 | Partial | Prometheus needs binary install |
| **CentOS Stream** | 9, 10 | Partial | Prometheus needs binary install |
| **Fedora** | 39, 40 | Full | All packages in repos |
| **RHEL** | 8, 9 | Partial | Prometheus needs binary install |

---

## Quick Install Commands

### Minimal (Core Only)
```bash
# RHEL/Rocky/Alma
dnf install -y nftables curl jq

# Debian/Ubuntu
apt-get install -y nftables curl jq
```

### Standard (Core + IDS)
```bash
# RHEL/Rocky/Alma
dnf install -y epel-release
dnf install -y nftables curl jq suricata suricata-update

# Debian/Ubuntu
apt-get install -y nftables curl jq suricata python3-suricata-update
```

### Full (Core + IDS + GUI)
```bash
# RHEL/Rocky/Alma
dnf install -y epel-release
dnf install -y nftables curl jq suricata suricata-update \
               golang gcc pam-devel polkit

# Debian/Ubuntu
apt-get install -y nftables curl jq suricata python3-suricata-update \
                   golang-go gcc libpam0g-dev policykit-1 \
                   prometheus prometheus-node-exporter
```

---

## Related Pages

- [Mode 1: CLI-Only Installation](Mode-1-CLI-Only-Installation)
- [Mode 2: GUI + Prometheus Installation](Mode-2-GUI-Prometheus-Installation)
- [Go Build Requirements](Go-Build-Requirements)
- [FHS Compliance](FHS-Compliance)
- [Configuration Reference](Configuration-Reference)

---

## Distro Config Files

NFTBan includes pre-configured distro profiles:

```
etc/nftban/distros/
├── rocky-9.conf
├── rocky-8.conf
├── almalinux-9.conf
├── almalinux-8.conf
├── centos-9.conf
├── centos-10.conf
├── centos-stream-9.conf
├── centos-stream-10.conf
├── fedora-39.conf
├── fedora-40.conf
├── debian-11.conf
├── debian-12.conf
├── ubuntu-20.04.conf
├── ubuntu-22.04.conf
└── ubuntu-24.04.conf
```

Each file defines:
- Package manager commands
- Package name mappings
- Service names
- File paths
- Repository requirements (EPEL, etc.)
