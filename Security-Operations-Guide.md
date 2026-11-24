# Security Operations Guide

> Type: Troubleshooting / Operator Reference
> Scope: Real operator scenarios, diagnosis, and response procedures
> Terminology: [Glossary & Vocabulary](Glossary-and-Vocabulary)

---

## Purpose

> See also: [Health Model](Health-Model) | [CLI Commands](CLI-Commands-Reference) | [Known Limitations](Known-Limitations-and-Validation-Scope)

This page provides real-world operational procedures for NFTBan administrators.
Every procedure starts with kernel evidence verification. Claims without
evidence are not valid.

---

## First Response: Check System Health

Before any investigation, establish the current system state:

```bash
# Step 1: Kernel-derived health (authoritative)
nftban health

# Step 2: If DEGRADED or DOWN — check findings
nftban validate --json | jq '.status, .findings'

# Step 3: Check daemon
systemctl status nftband

# Step 4: Check kernel structure
nft list tables
nft list chain ip nftban input | grep ANCHOR
```

**Rule:** Start from kernel truth, not from symptoms. The validator tells you
what is structurally wrong. Findings tell you what to fix.

---

## Scenario: System Shows DEGRADED

### Diagnosis

```bash
# What is wrong?
nftban validate --json | jq '.findings[] | {code, severity, message, remediation}'
```

### Common findings and fixes

| Finding | Meaning | Fix |
|---|---|---|
| VAL-SERVICE-001 | Daemon not running | `systemctl start nftband` |
| VAL-CHAIN-004 | Chain exists but empty (B80-3) | `nftban {module} enable` |
| VAL-CHAIN-002 | Helper chain missing (module enabled) | `nftban {module} enable` or `nftban firewall rebuild` |
| VAL-CONS-001 | Config says enabled, kernel says missing | `nftban {module} enable` or `nftban firewall rebuild` |
| VAL-TIMER-001 | No timers active | `systemctl start nftban-maintenance.timer` |
| VAL-ANCHOR-001 | Anchor missing | `nftban firewall rebuild` |
| VAL-GEOBAN-001 | GeoIP database missing | `nftban geoban update` |

### If rebuild is needed

```bash
nftban firewall rebuild
# Atomic: validates before loading. If invalid, keeps existing ruleset.
```

---

## Scenario: Brute-Force Attack on SSH

### Verify LoginMon is running

```bash
# Check module state
nftban login status

# Check daemon is processing events
journalctl -u nftband --since "10 min ago" | grep "login_failed" | tail -5
```

### Check if bans are being issued

```bash
# Check journal for ban events
journalctl -u nftband --since "1 hour ago" | grep "EVENT.*banned" | tail -10

# Check kernel set for active bans
nft list set ip nftban blacklist_manual_ipv4
# Elements with timeout = active bans

# Check enforcement counter
nft list counter ip nftban input_blacklist_manual_drop
# Counter > 0 = drops happening on banned IPs
```

**Important:** `input_blacklist_manual_drop` is shared with operator manual
bans and portscan bans. It proves manual-blacklist-family enforcement but
cannot attribute drops to LoginMon specifically. Journal evidence is required
for attribution.

### If LoginMon is not detecting

```bash
# Check source bindings
journalctl -u nftband | grep "LOGINMON.*resolved_by" | tail -5
# Expected: resolved_by=distroconf
# Warning: resolved_by=fallback or warning=hardcoded_probe

# Check if auth log exists
ls -la /var/log/secure /var/log/auth.log 2>/dev/null

# Check if daemon module is registered
journalctl -u nftband | grep "module_start.*login" | tail -3
```

---

## Scenario: High Bot Traffic (HTTP)

### Verify BotGuard is active

```bash
# Check module state
nftban botguard status

# Check classification sets (kernel evidence)
for s in http_bot_suspect http_bot_pending http_bot_ban http_bot_grey http_bot_emergency; do
    count=$(nft -j list set ip nftban $s 2>/dev/null | jq '.nftables[].set.elem | length' 2>/dev/null || echo "0")
    echo "$s: $count entries"
done
```

### Interpreting set population

| Set populated | Meaning |
|---|---|
| `suspect` > 0 | IPs under observation (rate exceeded threshold) |
| `pending` > 0 | IPs awaiting verification |
| `ban` > 0 | Confirmed bots — traffic dropped |
| `grey` > 0 | Throttled IPs (suspicious but not banned) |
| `emergency` > 0 | Emergency blocks (severe abuse) |
| All empty | IDLE — no HTTP bot traffic above threshold |

**Empty sets on a high-traffic host:** Check if BotGuard module is registered
in daemon (`journalctl -u nftband | grep botguard`). Check if the jump rule
is reachable (`nft list chain ip nftban input | grep bot_guard`).

---

## Scenario: Feed Spike (Blacklist Surge)

### Check feed sync status

```bash
# Check last sync
journalctl -u nftband | grep "SYNC.*Feeds" | tail -3

# Check loaded ranges
nft list set ip nftban blacklist_ipv4 | head -5
# Shows interval set with CIDR ranges

# Check enforcement
nft list counter ip nftban input_blacklist_drop
```

**Attribution limitation:** `input_blacklist_drop` is shared between feeds
and geoban. Cannot determine which source caused specific drops. Sync logs
provide provenance.

### If feeds fail to load

```bash
# Check feed config files exist
grep -E '^FEED_.*_ENABLED=' /etc/nftban/conf.d/feeds.conf

# Check feed data files
ls -la /var/lib/nftban/feeds/

# Force update
nftban feeds update
```

---

## Scenario: False Positive (Legitimate IP Blocked)

### Diagnose

```bash
# Check if IP is in any set
nftban check 192.0.2.10

# Search across all sets
nftban search 192.0.2.10
```

### Resolve

```bash
# Remove ban
nftban unban 192.0.2.10

# Add to whitelist (permanent protection)
nftban whitelist add 192.0.2.10

# Verify
nftban check 192.0.2.10
```

### Prevent recurrence

```bash
# Add to whitelist file (survives rebuild)
echo "192.0.2.10" >> /etc/nftban/whitelist.d/custom.list
nftban firewall rebuild
```

---

## Scenario: Debugging DEGRADED State

### Decision tree

```
nftban validate --json | jq '.status'
    │
    ├── "protected" → system is fine
    ├── "idle" → system is fine (no traffic)
    ├── "degraded" → check findings:
    │   │
    │   ├── VAL-SERVICE-001 → daemon stopped
    │   │   └── systemctl start nftband
    │   │
    │   ├── VAL-CHAIN-* → structural problem
    │   │   └── nftban firewall rebuild
    │   │
    │   ├── VAL-CONS-001 → config/kernel mismatch
    │   │   └── nftban {module} enable
    │   │
    │   ├── VAL-TIMER-* → timers stopped
    │   │   └── systemctl start nftban-maintenance.timer
    │   │
    │   └── VAL-GEOBAN-001 → GeoIP database issue
    │       └── nftban geoban update
    │
    └── "down" → critical failure
        └── check: nft list tables
            ├── tables exist → nftban firewall rebuild
            └── tables missing → reinstall or nftban firewall rebuild
```

---

## Scenario: After Firewall Rebuild

All counters reset to zero after rebuild. This is expected.

```bash
# Verify structure is intact
nftban validate --json | jq '.status'
# Expected: "protected" or "idle"

# Check anchors
nft list chain ip nftban input | grep ANCHOR
# All 7 must be present

# Counters will accumulate naturally as traffic flows
# Zero immediately after rebuild = NEUTRAL, not failure
```

---

## Scenario: Daemon Crash Recovery

```bash
# Check daemon status
systemctl status nftband

# Restart daemon
systemctl restart nftband

# Verify modules re-registered
journalctl -u nftband --since "1 min ago" | grep "module_start"

# Check health (kernel structure persists across daemon restart)
nftban health
```

**Key point:** Kernel rules persist when daemon crashes. Existing bans in
timeout sets continue enforcing. DDoS rate limits continue working. Only
new bans (LoginMon, BotGuard) require daemon.

---

## Emergency: Locked Out of SSH

If NFTBan blocks your SSH access:

### From console/IPMI/KVM

```bash
# Flush all nftban rules (allows all traffic)
nft flush table ip nftban
nft flush table ip6 nftban

# Or: add your IP to whitelist
nft add element ip nftban whitelist_ipv4 { YOUR_IP }

# Then rebuild properly
nftban firewall rebuild
```

### Prevention

```bash
# Verify SSH port is in service ports
nft list set ip nftban tcp_ports_in
# Must include your SSH port

# Verify your IP is whitelisted
nft list set ip nftban whitelist_ipv4
# Must include your management IP
```

---

## Log Locations

| Log | Path | Purpose |
|---|---|---|
| Daemon log | `/var/log/nftban/nftban.log` | Main daemon operations |
| Ban log | `/var/log/nftban/bans.log` | Ban/unban events |
| Portscan log | `/var/log/nftban/portscan.log` | Detection module |
| Portscan classic | `/var/log/nftban/portscan-classic.log` | Classic detector |
| Health incidents | `/var/log/nftban/health-incidents.log` | Health state changes |
| Installer log | `/var/log/nftban/installer.log` | Install/upgrade operations |

Log rotation is handled by OS logrotate (`/etc/logrotate.d/nftban`), not by
NFTBan maintenance service.

---

## Verification (MANDATORY)

Every operational action should end with verification:

```bash
# After any change — verify system state
nftban validate --json | jq '.status'

# After ban/unban — verify set state
nft list set ip nftban blacklist_manual_ipv4

# After rebuild — verify structure
nft list chain ip nftban input | grep ANCHOR

# After daemon restart — verify modules
journalctl -u nftband --since "1 min ago" | grep "module_start"
```

---

## Limitations

- **Validator is a snapshot.** It shows state at the moment of query. Transient
  issues (daemon restart, rebuild in progress) may show DEGRADED temporarily.
- **LoginMon enforcement not visible in validator.** The validator reports
  LoginMon as IDLE because journal queries are outside its scope. Use
  `nftban login status` for LoginMon-specific evidence.
- **Shared counter attribution.** Drop counters for blacklist and manual blacklist
  cannot attribute drops to specific sources (feeds vs geoban, LoginMon vs
  operator ban). Journal evidence is required for attribution.
- **Counter reset on rebuild.** All counters return to zero after rebuild.
  This is NEUTRAL, not an indication of problems.

## Operator contracts (in the repo `/docs`)

This guide is the human-facing walkthrough. The exact, version-stamped command / kernel / exit-code
contracts live in the repo under `docs/operator/` and are reviewed alongside code — use those when you
need the authoritative behavior:

- [Emergency recovery and rollback](https://github.com/itcmsgr/nftban/blob/main/docs/operator/EMERGENCY_RECOVERY_AND_ROLLBACK.md)
  — `nftban update rollback`, `nftban firewall rebuild`, emergency mode, self-lockout recovery.
  As of v1.237.0, emergency mode (daemon down) lets only `nftban whitelist add|remove`
  and `nftban flush` write to nftables directly, when `/run/nftban/.emergency_unlock`
  exists. `nftban ban` / `unban` always go through the daemon and fail while it is down.
  **Unreleased (v1.238, pending merge of #1521; to be re-checked on the final release
  commit):** the marker moves to the root-only `/run/nftban-writers/.emergency_unlock`
  and is honoured only as a regular root-owned file in that `root:root 0700` directory;
  the old path no longer enables anything. Remove the marker after recovery
  (`rm -f`, as root).
- [Ban forensics](https://github.com/itcmsgr/nftban/blob/main/docs/operator/BAN_FORENSICS.md)
  — `bans.log` format, which set means which origin, `nft list set` kernel-truth checks.
- [Production baseline](https://github.com/itcmsgr/nftban/blob/main/docs/operator/PRODUCTION_BASELINE.md)
  — what a healthy host looks like: version, health, validate, expected tables/sets, defaults.
- [Metrics truth](https://github.com/itcmsgr/nftban/blob/main/docs/operator/METRICS_TRUTH.md)
  — `stats.json`, the single `nftban.prom`, the `:9580` loopback bind rule, and the CLI-is-a-report caveat.
