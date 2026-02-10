# Suricata IDS Integration

NFTBan integrates with Suricata IDS for deep packet inspection, providing automated threat detection and response beyond simple log parsing.

---

## Command Overview

```
USAGE:
  nftban suricata <subcommand> [options]

CORE:
  status              Show Suricata integration status
  filters             List all detection filters and their state
  enable <FILTER>     Enable a detection filter
  disable <FILTER>    Disable a detection filter
  set-threshold       Set scoring threshold for a filter
  set-action          Set action (alert/drop) for a filter

PROFILES:
  profile-detect      Auto-detect optimal profile for this system
  profile-apply       Apply a specific profile (minimal/standard/maximum)
  profile-show        Show current profile configuration
  profile-validate    Validate profile configuration

SERVICE DETECTION:
  scan                Quick scan for running services
  scan-deep           Deep service detection with port probing

RULES MANAGEMENT:
  rules-generate      Generate enabled rules list from config
  rules-stats         Show rule statistics (enabled/disabled/total)
  rules-init          Initialize rule management system
  rules-verify        Verify rules are present and loadable
  rules-ensure        Auto-download rules if missing

SID STATISTICS:
  sid-stats           Show signature trigger statistics
  sid-info <SID>      Show details for a specific SID
  sid-top             Show top triggered signatures
  sid-recent          Show recently triggered signatures
  stats-daemon        Run statistics collection daemon

CUSTOM RULES:
  custom-add          Add a custom Suricata rule
  custom-remove       Remove a custom rule by SID
  custom-edit         Edit an existing custom rule
  custom-list         List all custom rules
  custom-validate     Validate custom rules syntax
  custom-enable       Enable a custom rule
  custom-disable      Disable a custom rule
  custom-backup       Backup custom rules
  custom-rollback     Restore from backup

RECOMMENDATIONS:
  recommend           Get rule recommendations based on detected services
  recommend-summary   Show recommendation summary
```

---

## Prerequisites

Before using Suricata integration, ensure rules are downloaded:

```bash
# Download Suricata rules (required once after install)
suricata-update update-sources
suricata-update

# Restart Suricata to load rules
systemctl restart suricata

# Verify rules are loaded
nftban suricata status
# Should show: Rules Loaded: 45,234 (or similar non-zero count)
```

**IMPORTANT:** Suricata can start and run with 0 rules loaded. This is a valid state for EVE logging, but provides NO IDS protection. Always verify `rules_loaded > 0` before relying on Suricata for threat detection.

NFTBan will detect this condition and show:
- `nftban status` → `Suricata IDS........ BROKEN (0 rules loaded!)`
- `nftban health check` → `CRITICAL: Suricata running with 0 rules loaded`

---

## Quick Start

```bash
# Check Suricata status
nftban suricata status

# Auto-detect and apply optimal profile
nftban suricata profile-detect
nftban suricata profile-apply standard

# Scan for services and generate rules
nftban suricata scan
nftban suricata rules-generate

# View active filters
nftban suricata filters
```

---

## Profiles

NFTBan provides three resource-optimized Suricata profiles:

| Profile | CPU/RAM | Ring Size | Memory (approx) | HTTP Body | TCP Timeout | Use Case |
|---------|---------|-----------|-----------------|-----------|-------------|----------|
| **minimal** | 2c/2GB | 20k | ~80 MB | Disabled | 60s | Small VPS |
| **standard** | 4c/4-8GB | 50k | ~400 MB | 20KB request | 60s | Most servers (default) |
| **maximum** | 8c+/8-16GB | 100k | ~1.6 GB | 30KB request | 60s | High-traffic servers |

### Profile Commands

```bash
# Auto-detect optimal profile based on system resources
nftban suricata profile-detect

# Apply a specific profile
nftban suricata profile-apply minimal
nftban suricata profile-apply standard
nftban suricata profile-apply maximum

# Show current profile
nftban suricata profile-show

# Validate profile configuration
nftban suricata profile-validate
```

### Profile Files

```
/etc/nftban/suricata/profiles/
├── minimal.yaml      # 2 cores, 2GB RAM
├── standard.yaml     # 4 cores, 4-8GB RAM (default)
└── maximum.yaml      # 8+ cores, 8-16GB RAM
```

---

## Detection Filters

Filters control which Suricata rule categories are active and how they score IPs.

```bash
# List all filters with status
nftban suricata filters

# Enable a filter
nftban suricata enable SSH_BRUTE_FORCE
nftban suricata enable WEB_ATTACKS

# Disable a filter
nftban suricata disable POLICY_VIOLATIONS

# Set scoring threshold (ban after N points)
nftban suricata set-threshold SSH_BRUTE_FORCE 50

# Set action (alert or drop)
nftban suricata set-action WEB_ATTACKS alert
nftban suricata set-action SSH_BRUTE_FORCE drop
```

### Available Filters

| Filter | Description | Default Threshold |
|--------|-------------|-------------------|
| `SSH_BRUTE_FORCE` | SSH login attempts | 50 |
| `WEB_ATTACKS` | SQL injection, XSS, etc. | 100 |
| `EXPLOIT_ATTEMPTS` | Known CVE exploits | 25 |
| `MALWARE_CNC` | C2 communication | 10 |
| `PORTSCAN` | Port scanning activity | 75 |
| `DOS_ATTACKS` | DoS/DDoS patterns | 50 |

---

## Alert Routing (v1.11.0+)

NFTBan routes each Suricata alert to exactly one module, preventing duplicate scoring.

### Routing Precedence

| Priority | Method | Description |
|----------|--------|-------------|
| 1 | SID Override | Explicit SID-to-module mapping |
| 2 | Category Match | Normalized category prefix/contains |
| 3 | Service Port | Destination port context |
| 4 | Keywords | Fallback pattern matching |
| 5 | Priority | ddos (100) > portscan (50) > login (25) |

### Module Ownership

| Module | Categories | Keywords |
|--------|------------|----------|
| `login` | attempted-admin, unsuccessful-user | brute, auth, password, login |
| `portscan` | attempted-recon, network-scan | portscan, nmap, masscan |
| `ddos` | attempted-dos, denial-of-service | flood, amplification |

### Tiebreak Rules

| Condition | Winner |
|-----------|--------|
| Port 22 + brute/auth/password | `login` |
| Port 21 + brute | `login` |
| brute + scan in signature | `login` |
| DDoS category, rate gate not met | `other` |

### Rate Gate

DDoS requires volume threshold before classification:

| Setting | Value | Description |
|---------|-------|-------------|
| Threshold | 10 events | Minimum from same IP |
| Window | 10 seconds | Time window |

### Deduplication

| Setting | Value |
|---------|-------|
| EventID | hash(timestamp + IPs + ports + SID + proto) |
| Capacity | 100K events |
| TTL | 1 hour |

### Routing Configuration

```
/etc/nftban/suricata/routing.conf
├── [sid_override]     # SID to module mappings
├── [category_map]     # Category to module mappings
├── [service_ports]    # Port to module context
├── [keywords]         # Fallback patterns
├── [tiebreak]         # Conflict resolution
├── [rate_gate]        # Volume thresholds
└── [dedup]            # Deduplication settings
```

---

## Service Scanning

NFTBan auto-detects running services to recommend appropriate rules.

```bash
# Quick scan (checks common ports)
nftban suricata scan

# Deep scan (full port scan + service fingerprinting)
nftban suricata scan-deep
```

### Example Output

```
Service Detection Results
=========================

Detected Services:
  ✓ SSH (22/tcp)         - OpenSSH 8.9
  ✓ HTTP (80/tcp)        - nginx/1.24
  ✓ HTTPS (443/tcp)      - nginx/1.24
  ✓ MySQL (3306/tcp)     - MySQL 8.0 (localhost only)
  ✓ Redis (6379/tcp)     - Redis 7.0 (localhost only)

Recommended Rule Categories:
  • emerging-web_server
  • emerging-sql
  • emerging-exploit
  • emerging-scan
```

---

## Rules Management

NFTBan uses an **Alert-First** approach: all rules start in `alert` mode (log only), and users promote specific SIDs to `drop` mode after review.

### Alert-First Workflow

```
┌─────────────────────────────────────────────────────────────────┐
│  1. DETECT     Auto-detect services, recommend rules            │
│  2. ALERT      All rules start as 'alert' (log only)            │
│  3. REVIEW     Monitor sid-top, review false positives          │
│  4. PROMOTE    Move trusted SIDs to 'drop' for IPS mode         │
└─────────────────────────────────────────────────────────────────┘
```

### Rule Set Logic

The effective ruleset is computed as:

```
Final = (AutoDetected ∪ UserWhitelist) − UserBlacklist
```

| File | Purpose |
|------|---------|
| `suricata.auto.conf` | Auto-detected rules from `scan` |
| `suricata.local.conf` | User overrides (whitelist/blacklist) |
| `suricata.effective.conf` | Merged result (read-only) |
| `drop-sids.conf` | SIDs promoted to DROP action |

### Configuration Files

```
/etc/nftban/suricata/config/
├── suricata.auto.conf       # Auto-generated from scan
├── suricata.local.conf      # User overrides
├── suricata.effective.conf  # Merged (generated)
└── drop-sids.conf           # IPS mode SIDs

/etc/nftban/suricata/rules/
├── custom.rules             # User custom rules (SID 9000000-9999999)
├── enabled.list             # Enabled rule categories
└── disabled.list            # Explicitly disabled rules
```

### Workflow Commands

```bash
# Step 1: Initialize and detect services
nftban suricata rules-init
nftban suricata scan

# Step 2: Apply recommendations (alert mode)
nftban suricata recommend --apply

# Step 3: Monitor triggered SIDs
nftban suricata sid-top
nftban suricata sid-recent

# Step 4: Promote trusted SIDs to drop
nftban suricata set-action 2024897 drop
nftban suricata set-action 2100498 drop

# Step 5: Regenerate rules
nftban suricata rules-generate
```

### Generate Enabled Rules

```bash
# Generate rules list based on current config
nftban suricata rules-generate

# Show rule statistics
nftban suricata rules-stats

# Initialize rule management (first-time setup)
nftban suricata rules-init
```

### Rule Stats Output

```
Suricata Rule Statistics
========================

Total Rules:     45,234
Enabled:         12,456 (27.5%)
Disabled:         32,778 (72.5%)

By Category:
  emerging-web_server:    2,345 enabled
  emerging-exploit:       1,890 enabled
  emerging-malware:       3,456 enabled
  emerging-scan:            567 enabled
```

---

## SID Statistics

Track which signatures (SIDs) are triggering and how often.

```bash
# Show all SID statistics
nftban suricata sid-stats

# Get info for a specific SID
nftban suricata sid-info 2024897

# Show top triggered SIDs
nftban suricata sid-top

# Show recently triggered SIDs
nftban suricata sid-recent

# Run stats collection daemon (background)
nftban suricata stats-daemon
```

### Example: sid-top Output

```
Top Triggered Signatures (Last 24h)
===================================

 Rank  SID       Triggers  Unique IPs  Signature
 ----  -------   --------  ----------  ---------
 1     2024897      1,234         456  ET SCAN SSH Brute Force
 2     2100498        987         234  ET WEB_SERVER SQL Injection
 3     2024792        654         123  ET EXPLOIT Apache Struts
 4     2019401        432          89  ET MALWARE CnC Beacon
 5     2024681        321          67  ET SCAN Nmap OS Detection
```

---

## Custom Rules

Add your own Suricata rules for custom detection.

### Add a Custom Rule

```bash
# Add a new custom rule
nftban suricata custom-add 'alert http any any -> any any (msg:"Custom: Block Bad Bot"; content:"BadBot"; http_user_agent; sid:9000001; rev:1;)'

# List custom rules
nftban suricata custom-list

# Validate syntax
nftban suricata custom-validate
```

### Manage Custom Rules

```bash
# Enable/disable a custom rule
nftban suricata custom-enable 9000001
nftban suricata custom-disable 9000001

# Edit a custom rule
nftban suricata custom-edit 9000001 'alert http any any -> any any (msg:"Custom: Block Bad Bot v2"; content:"BadBot"; http_user_agent; classtype:bad-unknown; sid:9000001; rev:2;)'

# Remove a custom rule
nftban suricata custom-remove 9000001
```

### Backup & Restore

```bash
# Backup custom rules
nftban suricata custom-backup

# List backups
ls /etc/nftban/suricata/backups/

# Restore from backup
nftban suricata custom-rollback custom-rules-2024-01-15.bak
```

### Custom Rules Location

```
/etc/nftban/suricata/rules/
├── custom.rules          # Your custom rules
├── enabled.list          # Currently enabled rules
└── disabled.list         # Explicitly disabled rules
```

---

## Recommendations Engine

Get intelligent rule recommendations based on your server's services.

```bash
# Get full recommendations
nftban suricata recommend

# Get summary only
nftban suricata recommend-summary
```

### Example Output

```
Rule Recommendations for This Server
====================================

Based on detected services: SSH, nginx, MySQL

RECOMMENDED TO ENABLE:
  ✓ emerging-web_server (2,345 rules) - nginx detected
  ✓ emerging-sql (1,234 rules) - MySQL detected
  ✓ emerging-exploit (3,456 rules) - Always recommended
  ✓ emerging-scan (567 rules) - Always recommended

RECOMMENDED TO DISABLE (not needed):
  ✗ emerging-games (234 rules) - No game servers detected
  ✗ emerging-voip (456 rules) - No VoIP services detected
  ✗ emerging-scada (123 rules) - No SCADA systems detected

Apply recommendations:
  nftban suricata recommend --apply
```

---

## EVE Output Model

NFTBan uses a dual-output EVE model for optimal performance:

| File | Purpose | Default |
|------|---------|---------|
| `eve-alerts.json` | Alert-only output for daemon (low I/O) | Enabled |
| `eve-audit.json` | Full forensic log for admins | Disabled |
| `eve-stats.json` | Stats/flow log for capacity planning | Disabled |

### Log Paths

```
/var/log/nftban/suricata/
├── eve-alerts.json       # Daemon reads this (alert-only)
├── eve-audit.json        # Optional (enable for forensics)
├── eve-stats.json        # Optional (enable for stats)
└── suricata.log          # Suricata main log
```

---

## Configuration Files

| File | Purpose |
|------|---------|
| `/etc/nftban/nftban.conf` | Main config (EVE path, thresholds) |
| `/etc/nftban/conf.d/suricata.conf` | Suricata-specific settings |
| `/etc/nftban/suricata/profiles/*.yaml` | Resource profiles |
| `/etc/nftban/suricata/rules/custom.rules` | Custom rules |

---

## Daemon Mode

Run the Suricata integration daemon for real-time alert processing:

```bash
# Run daemon (foreground)
nftban suricata daemon

# Run stats daemon (for SID statistics)
nftban suricata stats-daemon
```

The daemon:
- Watches `/var/log/nftban/suricata/eve-alerts.json`
- Scores IPs based on triggered signatures
- Auto-bans IPs exceeding threshold
- Integrates with nftables via NFTBan core

---

## Systemd Services

| Service | Purpose |
|---------|---------|
| `nftban-suricata.service` | Main Suricata integration daemon |
| `nftban-suricata-stats.service` | SID statistics collector |
| `nftban-suricata-update.timer` | Automatic rule updates |

```bash
# Check service status
systemctl status nftban-suricata

# View logs
journalctl -u nftban-suricata -f
```

---

## Troubleshooting

### Common Issues

```bash
# Check if Suricata is running
systemctl status suricata

# Verify EVE output exists
ls -la /var/log/nftban/suricata/eve-alerts.json

# Check Suricata config syntax
suricata -T -c /etc/suricata/suricata.yaml

# View recent alerts
tail -f /var/log/nftban/suricata/eve-alerts.json | jq '.alert'
```

### Rules Not Loading (0 rules)

If `nftban suricata status` shows 0 rules loaded:

```bash
# Check if suricata-update was run
ls -la /var/lib/suricata/rules/suricata.rules

# If file missing or empty, download rules:
suricata-update update-sources
suricata-update
systemctl restart suricata

# Verify rules loaded
nftban suricata rules verify

# Or auto-fix (downloads if missing)
sudo nftban suricata rules ensure
```

**Common causes:**
- Package installed but `suricata-update` never ran
- Rules path mismatch between suricata.yaml and actual location
- Network issues preventing rule download

### Performance Tuning

If experiencing high CPU:
1. Use `profile-detect` to check if current profile matches resources
2. Disable unused protocol parsers in profile
3. Reduce `ring-size` for memory-constrained systems
4. Disable `eve-audit.json` if enabled

---

## System-Level Performance Tuning (v1.12.6+)

NFTBan Suricata profiles include optimized YAML settings, but maximum performance requires system-level tuning.

### Baseline Profile Optimizations (v1.12.6, updated v1.12.7)

All NFTBan Suricata profiles now include:

| Setting | Value | Impact |
|---------|-------|--------|
| `ring-size` | 20k/50k/100k | **PRIMARY memory factor** (see Memory Sizing below) |
| `tpacket-v3` | yes | Better packet batching under load (all distros default to V2) |
| `mpm-algo` | hs | Hyperscan pattern matching (auto-fallback) |
| `stream.inline` | yes | Faster alert emission |
| `checksum-validation` | no | Skip redundant validation (kernel/NIC does this) |
| `stream.bypass` | yes | Skip deep inspection after 1MB transferred |
| `cpu-affinity` | yes | Prevent scheduler jitter (all profiles) |

**Note (v1.12.7):** Memory is determined by `ring-size`, NOT tpacket version. Verified via strace testing (Feb 2026): V2 vs V3 difference at idle is ~1MB. All distributions (Ubuntu, Debian, RHEL, AlmaLinux, Rocky) default to tpacket-v2 when not explicitly configured.

### Disable irqbalance

irqbalance can cause jitter on multi-core systems by moving IRQs between CPUs. Disable it for consistent Suricata performance:

```bash
# Stop and disable irqbalance
sudo systemctl stop irqbalance
sudo systemctl disable irqbalance

# Verify it's disabled
systemctl is-enabled irqbalance
# Expected: disabled
```

### Disable NIC Offloading

Hardware offloading can interfere with Suricata's deep packet inspection. Disable offloading on the capture interface:

```bash
# Replace eth0 with your interface name
IFACE="eth0"

# Disable all offloading features
sudo ethtool -K $IFACE gro off lro off gso off tso off rx off tx off

# Verify settings
ethtool -k $IFACE | grep -E 'generic-receive-offload|large-receive-offload|generic-segmentation-offload|tcp-segmentation-offload'
# All should show: off
```

To make this persistent across reboots, create a systemd service:

```bash
# Create /etc/systemd/system/disable-nic-offload.service
[Unit]
Description=Disable NIC offloading for Suricata
After=network.target
Before=suricata.service

[Service]
Type=oneshot
ExecStart=/usr/sbin/ethtool -K eth0 gro off lro off gso off tso off rx off tx off
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable disable-nic-offload
```

### RSS Queue Tuning

For multi-core systems, tune RSS (Receive Side Scaling) to match worker threads:

```bash
# Check current RSS queue count
ethtool -l eth0

# Set RSS queues (match to Suricata worker count)
# Standard profile: 4 queues, Maximum profile: 8 queues
sudo ethtool -L eth0 combined 4
```

### Memory Sizing Guide

Memory usage is determined by `ring-size`, NOT tpacket version:

```
RAM ≈ ring-size × 2KB × capture_threads
```

| Profile | ring-size | Threads | Memory (approx) |
|---------|-----------|---------|-----------------|
| Minimal | 20,000 | 2 | ~80 MB |
| Standard | 50,000 | 4 | ~400 MB |
| Maximum | 100,000 | 8 | ~1.6 GB |

**Quick Reference (4 threads):**

| ring-size | Memory |
|-----------|--------|
| 20,000 | ~160 MB |
| 50,000 | ~400 MB |
| 100,000 | ~800 MB |
| 200,000 | ~1.6 GB |

**Recommended by link speed:**

| Workload | ring-size | Notes |
|----------|-----------|-------|
| 1–2.5 Gbps typical | 20000 | Conservative, most VPS |
| 5–10 Gbps or bursty | 50000 | Good cross-distro default |
| 10+ Gbps, DDoS bursts | 100000 | Only if RAM allows |

**Tuning procedure:**
1. Start with `ring-size: 20000` (or 50000 if busy link)
2. Run under load for 10-30 minutes
3. Check for drops: `grep -i drop /var/log/suricata/stats.log`
4. If drops occur, increase by +10k or +25k
5. Stop when drops disappear or you hit RAM budget

**Note:** All distributions default to tpacket-v2. NFTBan profiles explicitly enable tpacket-v3 for better batching under load, but this has minimal memory impact (~1MB difference).

### Verification Commands

After applying system tuning:

```bash
# 1. Verify tpacket-v3 is active (no warning in log)
sudo grep -i "tpacket" /var/log/suricata/suricata.log

# 2. Check Suricata memory usage
ps aux | grep suricata | awk '{print $6/1024 " MB"}'

# 3. Check for packet drops
sudo suricatasc -c "iface-stat eth0" 2>/dev/null | grep -i drop

# 4. Check Hyperscan is being used
sudo grep -i "mpm" /var/log/suricata/suricata.log

# 5. Verify offloading is disabled
ethtool -k eth0 | grep -E "(gro|lro|gso|tso|rx-checksumming|tx-checksumming)"

# 6. Check capture statistics (kernel packets should be > 0)
sudo grep "capture.kernel_packets" /var/log/suricata/stats.log | tail -3
```

### Complete Tuning Checklist

```
□ NFTBan profile applied (minimal/standard/maximum)
□ irqbalance disabled
□ NIC offloading disabled
□ RSS queues configured (multi-core systems)
□ Suricata restarted after changes
□ Verification commands passed
```

---

## See Also

- [Configuration Reference](Configuration-Reference) - All config options
- [FHS Compliance](FHS-Compliance) - File paths and permissions
- [Security Operations Guide](Security-Operations-Guide) - Operational procedures
- [CLI Commands Reference](CLI-Commands-Reference) - All CLI commands
