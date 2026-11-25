# HTTP Bot Guard

> **Archived.** This page describes an earlier NFTBan design and is kept for reference only; it is not maintained and may not match the current release. Current guide: [BotGuard](BotGuard).

Intelligent HTTP/HTTPS crawler detection and protection using kernel-native suspect marking.

**Version:** v1.20.0
**Status:** Phase 1 (Foundation)
**Module:** `botguard`

---

## Overview

HTTP Bot Guard provides graduated crawler detection and response using a three-clock hybrid architecture:

| Clock | Layer | Interval | Function |
|-------|-------|----------|----------|
| **Clock 1** | Kernel (nftables) | Per-packet | Suspect marking via rate meters |
| **Clock 2** | Go daemon | 60s (40s under pressure) | Classification, FCrDNS, set enforcement |
| **Clock 3** | Shell (botscan) | 10 minutes | HTTP log analysis, pattern matching |

**Key principle:** Kernel detects, Go decides, kernel enforces.

---

## CLI Commands

```bash
nftban botguard enable        # Enable HTTP Bot Guard
nftban botguard disable       # Disable HTTP Bot Guard
nftban botguard status        # Show status, set sizes, config
nftban botguard test <ip>     # Test IP classification
nftban botguard help          # Show help

# JSON output for scripting
nftban botguard status --json
nftban botguard test 1.2.3.4 --json
```

---

## Configuration

**Default config:** `/etc/nftban/conf.d/botguard/main.conf`
**User overrides:** `/etc/nftban/conf.d/botguard/main.conf.local`

The `.conf.local` file overrides default values. User settings are preserved during package upgrades (`%config(noreplace)` in RPM, `conffiles` in DEB).

### Key Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `HTTP_BOTGUARD_ENABLED` | `false` | Master enable/disable |
| `HTTP_BOT_FAST_LOOP_INTERVAL` | `60` | Classification loop interval (seconds) |
| `HTTP_BOT_FAST_LOOP_PRESSURE_INTERVAL` | `40` | Interval under conntrack pressure |
| `HTTP_BOT_SUSPECT_RATE` | `30/second` | Kernel suspect threshold |
| `HTTP_BOT_SUSPECT_BURST` | `60` | Kernel suspect burst allowance |
| `HTTP_BOT_SUSPECT_TIMEOUT` | `5m` | Suspect auto-expiry |
| `HTTP_BOT_TRIP_CONN` | `200` | Connection count to start analysis |
| `HTTP_BOT_CLEAR_CONN` | `150` | Connection count to stop analysis |
| `HTTP_BOT_EMERGENCY_CONN` | `500` | Emergency immediate block |
| `HTTP_BOT_AUTO_TUNE` | `true` | Auto-scale thresholds by CPU/RAM |
| `HTTP_BOT_LOG_LEVEL` | `INFO` | Log verbosity |
| `HTTP_BOT_LOG_DECISIONS` | `true` | Log allow/ban/grey decisions |

---

## Architecture

### NFTables Sets (12 total: 6 IPv4 + 6 IPv6)

| Set | Writer | Purpose |
|-----|--------|---------|
| `http_bot_suspect` / `http_bot_suspect6` | **Kernel** | Rate-exceeded IPs (auto-populated) |
| `http_bot_allow` / `http_bot_allow6` | Go | Verified crawlers (bypass limits) |
| `http_bot_ban` / `http_bot_ban6` | Go | Denied bots (full drop) |
| `http_bot_grey` / `http_bot_grey6` | Go | Suspicious IPs (penalty ladder) |
| `http_bot_emergency` / `http_bot_emergency6` | Go | Extreme pressure (immediate drop) |
| `http_bot_pending` / `http_bot_pending6` | Go | Awaiting classification (light throttle) |

### Enforcement Chain Order

```
1. ip saddr @http_bot_allow  → accept (bypass all limits)
2. ip saddr @http_bot_ban    → drop
3. ip saddr @http_bot_emergency → drop
4. ip saddr @http_bot_grey   → penalty ladder throttle
5. ip saddr @http_bot_pending → light throttle
6. Kernel suspect marking     → add to suspect set
7. Existing DDoS rules       → fallback (unchanged)
```

### Kernel-Native Suspect Detection

```nft
tcp dport {80, 443} ct state new meter http_bot_meter {
    ip saddr limit rate over 30/second
} add @http_bot_suspect { ip saddr timeout 5m }
```

Go reads only the suspect set (~20-100 IPs per tick), not the conntrack table.

---

## FHS Directories

| Path | Owner | Mode | Purpose |
|------|-------|------|---------|
| `/etc/nftban/conf.d/botguard/` | root:nftban | 0750 | Configuration |
| `/var/lib/nftban/botguard/` | nftban:nftban | 0750 | State data (batch signals) |
| `/var/log/nftban/botguard/` | nftban:nftban | 0750 | Logs |

---

## Go Package

**Location:** `pkg/botguard/`

| File | Purpose |
|------|---------|
| `guard.go` | Main controller, classification loop |
| `suspect.go` | Suspect set reader (kernel-populated) |
| `enforcer.go` | NFT set writer via OpQueue |
| `config.go` | Configuration loader |
| `types.go` | Structs, states, signals |

---

## Suricata Coexistence

Bot Guard operates in **parallel** with Suricata IDS (AF_PACKET mode):

- Suricata sees ALL packets (AF_PACKET captures before nftables)
- Bot Guard drops do NOT hide traffic from Suricata
- Bot Guard handles L3-L4 (rate, connections, DNS)
- Suricata handles L4-L7 (payloads, exploits, signatures)
- Both ban to nftables via OpQueue (no conflicts)

---

## Implementation Phases

| Phase | Scope | Status |
|-------|-------|--------|
| **Phase 1** | Kernel suspect marking + sets + classification loop | **v1.20.0** |
| Phase 2 | FCrDNS verification + allowed/denied crawlers + conntrack enrichment | Planned |
| Phase 3 | Batch integration + correction + netlink events | Planned |

---

**See Also:**
- [[CLI Commands Reference]]
- [[Configuration Reference]]
- [[Suricata IDS Integration]]
- [[Architecture Overview]]
