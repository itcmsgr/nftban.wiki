# Suricata IDS Integration

> Last verified: v1.218.7.

NFTBan's Suricata integration is an **opt-in EVE-alert ingestion path** handled by the `nftban-core` (Go) daemon. **Suricata is the external IDS/DPI engine — NFTBan is not the DPI engine; it consumes Suricata's EVE JSON output.** Suricata is **not** installed or running in a base NFTBan install — it is set up separately via `setup/install_suricata.sh`. When enabled, the daemon tails `/var/log/nftban/suricata/eve-alerts.json` and routes **eligible** alerts to a single scoring filter (login / portscan / ddos). Not every alert results in a ban — an alert must pass its filter's classification, scoring, and threshold before enforcement, and the filter's action (`observe` / `log` / `ban`) governs what happens. Supported `nftban suricata` subcommands: `status`, `filters`, `daemon`, `enable <FILTER>`, `disable <FILTER>`, `set-threshold <FILTER> <N>`, `set-action <FILTER> <ACTION>`. The `profile-*`, `scan*`, `rules-*`, `sid-*`, `custom-*`, `recommend*`, and `stats-daemon` commands from earlier revisions were **removed in v1.92** and no longer exist.

---

## Command Overview

`nftban suricata` forwards to the `nftban-core` (Go) dispatcher. The dispatcher accepts only the subcommands below:

```
USAGE:
  nftban suricata <subcommand> [options]

SUBCOMMANDS:
  status                          Show Suricata integration status
  filters                         List detection filters and their state
  daemon                          Run the alert-ingestion daemon (foreground)
  enable <FILTER>                 Enable a scoring filter
  disable <FILTER>                Disable a scoring filter
  set-threshold <FILTER> <N>      Set the scoring threshold for a filter
  set-action <FILTER> <ACTION>    Set the action (observe / log / ban) for a filter
```

Any other subcommand returns `unknown suricata action`. The `profile-*`, `scan`/`scan-deep`,
`rules-*`, `sid-*`, `custom-*`, `recommend`/`recommend-summary`, and `stats-daemon` commands
documented in earlier revisions of this page were **removed in v1.92** and no longer exist.

Filter definitions (names, keywords, thresholds, actions) are read from
`/etc/suricata/filters.conf`, with per-host overrides in `/etc/suricata/filters.conf.local`.
See the shipped `filters.conf` and the [Configuration Reference](Configuration-Reference)
for the canonical contract.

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
# Should show: Rules Present: 45,234 (or similar non-zero count)
```

**IMPORTANT:** Suricata can start and run with 0 rules present. This is a valid state for EVE logging, but provides NO IDS protection. Always verify `rules_present > 0` before relying on Suricata for threat detection.

NFTBan will detect this condition and show:
- `nftban status` → `Suricata IDS........ BROKEN (0 rules present!)`
- `nftban health check` → `CRITICAL: Suricata running with 0 rules present`

---

## Quick Start

```bash
# Check Suricata integration status
nftban suricata status

# List scoring filters and their state
nftban suricata filters

# Enable a filter and tune its scoring
nftban suricata enable ssh
nftban suricata set-threshold ssh 80
nftban suricata set-action ssh ban
```

---

## Resource Profiles (static config)

The `profile-detect` / `profile-apply` / `profile-show` / `profile-validate` commands were
**removed in v1.92**. The resource-tier YAML files still ship as static configuration and are
selected during `setup/install_suricata.sh`; there is no longer a CLI to detect or switch them
at runtime.

```
/etc/nftban/suricata/profiles/
├── minimal.yaml      # ~2 cores, 2GB RAM
├── standard.yaml     # ~4 cores, 4-8GB RAM (default)
└── maximum.yaml      # ~8+ cores, 8-16GB RAM
```

The tiers differ mainly in `ring-size` (see [System-Level Performance Tuning](#system-level-performance-tuning)
below). The Gbps figures in the sizing tables are **operator sizing guidance**, not measured
NFTBan throughput.

---

## Detection Filters

Filters control which EVE alerts are scored and how. Each filter matches alert
signatures/categories by keyword and accumulates a score per source IP; when the score crosses
the filter's threshold, the configured action is applied. Filter names come from
`/etc/suricata/filters.conf`.

```bash
# List all filters with status
nftban suricata filters

# Enable / disable a filter
nftban suricata enable ssh
nftban suricata disable rdp

# Set scoring threshold (act after N points)
nftban suricata set-threshold ssh 80

# Set action (observe / log / ban)
nftban suricata set-action http ban
nftban suricata set-action dns observe
```

Changes are written to `/etc/suricata/filters.conf.local` (overrides layered over the shipped
`filters.conf`).

### Shipped Filters (defaults)

The default `filters.conf` enables the following. Thresholds and actions below are the shipped
defaults — treat `filters.conf` as the source of truth if they drift.

| Filter | Keywords (abridged) | Default Threshold | Default Action |
|--------|---------------------|-------------------|----------------|
| `ssh` | ssh, brute, bruteforce | 80 | ban |
| `http` | http, web, wordpress, sqli, xss, rfi, lfi | 100 | ban |
| `mail` | smtp, imap, pop3, sasl, postfix, dovecot | 90 | ban |
| `dns` | dns, query, amplification, nxdomain | 120 | observe |
| `scan` | scan, probe, portscan, nmap, masscan, zmap | 70 | ban |
| `exploit` | exploit, cve, vulnerability, shellcode, rce | 60 | ban (permanent) |
| `ddos` | flood, amplification, reflection, syn flood | 50 | ban |
| `malware` | malware, trojan, backdoor, botnet, c2, miner… | 40 | ban (permanent) |
| `botnet` | botcc, bot, linux botnet, netupdater… | 50 | ban (permanent) |

(WordPress/web-app attacks are covered by the `http` filter's keyword set — there is no separate
`wp_login`/`joomla`/`drupal` filter in the shipped config.)

Filters shipped **disabled** by default (enable if the service is in use): `ftp`, `rdp`,
`mysql`, `postgresql`.

---

## Alert Routing (v1.19.0+)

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

## Removed Commands (v1.92)

Earlier revisions of this page documented a service-scanning / rules-management / SID-statistics
/ custom-rules / recommendations surface. Those subcommands — `scan`, `scan-deep`,
`rules-generate`, `rules-stats`, `rules-init`, `rules-verify`, `rules-ensure`, `sid-stats`,
`sid-info`, `sid-top`, `sid-recent`, `custom-add`, `custom-list`, `custom-enable`,
`custom-disable`, `custom-edit`, `custom-remove`, `custom-backup`, `custom-rollback`,
`recommend`, and `recommend-summary` — were **removed in v1.92** and now return
`unknown suricata action`.

Suricata rule management (downloading/enabling rule categories) is handled by the native
`suricata-update` tool, not by `nftban suricata`. NFTBan only ingests the resulting EVE alerts.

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
```

The daemon:
- Watches `/var/log/nftban/suricata/eve-alerts.json`
- Routes each EVE alert to a single scoring filter (login / portscan / ddos)
- Scores source IPs and bans those crossing a filter threshold
- Integrates with nftables via NFTBan core

The separate `stats-daemon` subcommand was **removed in v1.92**.

---

## Systemd Services

In a normal install the daemon runs under a wrapper unit rather than being launched by hand.

| Service | Purpose |
|---------|---------|
| `nftban-suricata.service` | Suricata alert-ingestion daemon (wrapper) |
| `suricata-update.service` / `.timer` | Native `suricata-update` rule refresh |

```bash
# Check service status
systemctl status nftban-suricata

# View logs
journalctl -u nftban-suricata -f
```

There is no `nftban-suricata-stats.service` — the SID-statistics collector was removed in v1.92.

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

If `nftban suricata status` shows 0 rules present:

```bash
# Check if suricata-update was run
ls -la /var/lib/suricata/rules/suricata.rules

# If file missing or empty, download rules with the native tool:
suricata-update update-sources
suricata-update
systemctl restart suricata

# Confirm rules present
nftban suricata status
```

Rule download/verification is handled by the native `suricata-update` tool. The
`nftban suricata rules verify` / `rules ensure` commands were **removed in v1.92** and no
longer exist.

**Common causes:**
- Package installed but `suricata-update` never ran
- Rules path mismatch between suricata.yaml and actual location
- Network issues preventing rule download

### Performance Tuning

If experiencing high CPU:
1. Reduce `ring-size` for memory-constrained systems (edit the profile YAML)
2. Disable unused protocol parsers in the profile
3. Disable `eve-audit.json` if enabled
4. Apply a smaller resource tier (`minimal.yaml`) via `setup/install_suricata.sh`

---

## System-Level Performance Tuning (v1.19.0+)

NFTBan Suricata profiles include optimized YAML settings, but maximum performance requires system-level tuning.

### Baseline Profile Optimizations (v1.19.0, updated v1.12.7)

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

**Sizing guidance by link speed (starting points, not benchmarks):**

The Gbps figures below are conservative operator guidance for choosing a starting `ring-size` on
a given link — they are **not** measured NFTBan throughput. Always tune against observed packet
drops on your own host (see the tuning procedure).

| Link (guidance) | ring-size | Notes |
|-----------------|-----------|-------|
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
