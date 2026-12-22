# Portscan Detection

> Type: Module
> Domain: Network reconnaissance and connection scanning
> Since: v1.80.x
> Config: `conf.d/portscan/main.conf` (`.local` override)
> Runtime: multiple modes — a Go daemon (`portscan`) module plus a classic kernel-logging + userspace-analysis path (and a Suricata-fed path where configured). Enforcement is centralized. Kernel logging emits **detection evidence** (LOG), not bans; a ban is issued through the daemon-owned path.
> Last verified: modes, detector schedule, thresholds, ban durations, configuration keys and CLI against v1.237.0 (2026-11-23)

---

## Purpose

> See also: [Glossary](Glossary-and-Vocabulary) | [Health Model](Health-Model) | [Architecture](Architecture-Overview) | [Known Limitations](Known-Limitations-and-Validation-Scope)

Portscan detection identifies hosts probing multiple closed ports in a time
window. It operates via a kernel-side logging chain and a userspace log
parser that aggregates events and issues bans. The kernel chain logs
suspicious connection attempts; the classic detector (or Suricata) analyzes
the logs and triggers bans via the manual blacklist.

---

## How It Works

Portscan detection has two stages:

### Stage 1: Kernel logging (always active when chain exists)

The `portscan_detection` chain logs new TCP SYN and UDP connections to
non-excluded ports. These log entries use the `NFTBAN_PORTSCAN:` prefix
and are written to the kernel journal or kern.log.

```
portscan_detection chain:
  TCP SYN to any port → LOG "NFTBAN_PORTSCAN:SYN" (rate-limited 10/sec burst 50)
  UDP to non-{53,123,443} → LOG "NFTBAN_PORTSCAN:UDP" (rate-limited 10/sec burst 50)
```

The log rate is `PORTSCAN_CLASSIC_LOG_RATE` / `PORTSCAN_CLASSIC_LOG_BURST` in
`conf.d/portscan/classic.conf` (defaults above), applied when the chain is rendered.

The chain **logs only — it does not drop traffic**. Detection and enforcement
happen in stage 2.

### Stage 2: Userspace analysis (requires classic detector or Suricata)

As of v1.237.0 the `portscan` module in `nftband` runs the classic detector
(`nftban_portscan_run` in `nftban_portscan.sh`) every 60 seconds. It:

1. Reads kernel log entries matching `NFTBAN_PORTSCAN:` prefix
2. Aggregates per source IP: ports contacted, time window, pattern type
3. Classifies scan patterns: vertical (many ports on one host), horizontal
   (one port across hosts), strobe (rapid burst), block (sequential range)
4. If thresholds are exceeded → issues a ban via `blacklist_manual_ipv4/ipv6`

**Input window.** In classic mode, `nftband` schedules the shell detector every 60
seconds (`bash -c 'source … && nftban_portscan_run'`). Each run takes at most the last
5,000 raw lines of new log input (journal or log file) and only then filters them for the
`NFTBAN_PORTSCAN:` prefix, keeping at most 1,000 matches. On busy hosts, unrelated log
lines can fill the 5,000-line input window, so scan records may be excluded before the
detector processes them. As of v1.237.0 this applies to both the journal and the log-file
source.

Bans from portscan detection land in the **shared manual blacklist set**
and are enforced at pipeline Phase 2 (BAN) by the
`input_blacklist_manual_drop` counter.

### Detection modes

| Mode | Source | Availability |
|---|---|---|
| `classic` | Kernel log parsing (`NFTBAN_PORTSCAN:` prefix) | Always available |
| `suricata` | Suricata alerts from `/var/log/nftban/suricata/eve-alerts.json` | Requires Suricata and its alert input |
| `auto` | Suricata if available, otherwise classic | Default |
| `hybrid` | Legacy value | Since v1.229.7 it resolves to unknown and is refused; set `classic` or `suricata` |

Suricata mode depends on Suricata alert input; see
[Known Limitations › Suricata alert input](Known-Limitations-and-Validation-Scope#suricata-alert-input-as-of-v12370).

**As of v1.238.4:**
- The Suricata binary is found at the configured path, the default path or through
  `PATH` (#1535). An explicit `PORTSCAN_MODE=suricata` while Suricata is not ready keeps
  `classic` and reports the transition as incomplete in `nftban portscan mode show`.
- In Suricata mode each EVE alert is acted on once; the read position persists across
  cycles and restarts (#1538).
- The stealth aggregate counts only events from the last 24 hours that are newer than
  the address's last PortScan ban, so an operator unban holds (#1540).
- Known limitation: in Suricata mode, alert scores are not carried from one daemon cycle
  to the next, so a slow scan whose alerts fall into different cycles may stay below the
  ban threshold. Classic mode is not affected.

---

## Kernel Objects

### Chain (1 per family, required when ENABLED)

| Chain | Rules | Purpose |
|---|---|---|
| `portscan_detection` | 2 (TCP SYN log + UDP log) | Logs connection attempts for userspace analysis |

The chain must have > 0 rules. A chain with 0 rules is DEGRADED (B80-3).

### No dedicated counters

**This is the critical evidence limitation of the portscan module.**

Unlike DDoS (which has `input_ct_ssh_drop`, `input_syn_rate_exceeded`, etc.),
portscan has **no dedicated named counter** in the nftables schema. The chain
only logs — it does not drop or count.

Consequences:
- The validator **cannot prove** portscan enforcement from kernel evidence alone
- Enforcement evidence requires parsing kernel logs (fragile, subject to
  rotation, rate limiting, and journal size limits)
- The validator reports effective state as IDLE due to lack of observable
  evidence — this represents "no measurable activity," not confirmed inactivity

Bans issued by the portscan detector are counted by `input_blacklist_manual_drop`,
but this counter is **shared** with operator manual bans and LoginMon bans.
It cannot attribute drops to portscan specifically.

---

## Configuration

| Key | File | Default | Meaning |
|---|---|---|---|
| `PORTSCAN_ENABLED` | `conf.d/portscan/main.conf` | `"false"` | Master enable/disable |
| `PORTSCAN_MODE` | `conf.d/portscan/main.conf` | `"auto"` | Detection mode |

### Classic detector thresholds

| Key | Default | Meaning |
|---|---|---|
| `PORTSCAN_CLASSIC_MIN_PORTS` | 5 | Minimum unique ports to begin tracking |
| `PORTSCAN_CLASSIC_TIME_WINDOW` | 60s | Detection aggregation window |
| `PORTSCAN_CLASSIC_VERTICAL_PORTS` | 10 | Ports on one host to trigger vertical scan detection |
| `PORTSCAN_CLASSIC_HORIZONTAL_TARGETS` | 5 | Hosts probed on one port to trigger horizontal detection |
| `PORTSCAN_CLASSIC_BLOCK_RANGE` | 20 | Sequential port range for block-scan detection |
| `PORTSCAN_CLASSIC_STROBE_PORTS` | 5 | Ports for strobe detection |
| `PORTSCAN_CLASSIC_GENERIC_CORROBORATE` | `"true"` | Generic-pattern corroboration (with `_GENERIC_CORROBORATE_PORTS`) |

All classes are evaluated over the single `PORTSCAN_CLASSIC_TIME_WINDOW`; strobe uses
a fixed 10-second window. The per-class window keys `PORTSCAN_CLASSIC_VERTICAL_WINDOW`,
`_HORIZONTAL_WINDOW`, `_BLOCK_WINDOW`, `_STROBE_WINDOW` and `PORTSCAN_CLASSIC_MIN_TARGETS`
are shipped but not applied (v1.237.0).

### Ban durations

| Scan type | Default | Key (`classic.conf`) |
|---|---|---|
| Vertical (many ports, one host) | 1800s (30 min) | `PORTSCAN_CLASSIC_BAN_VERTICAL` |
| Horizontal (one port, many hosts) | 3600s (1 hour) | `PORTSCAN_CLASSIC_BAN_HORIZONTAL` |
| Block (sequential port range) | 7200s (2 hours) | `PORTSCAN_CLASSIC_BAN_BLOCK` |
| Strobe (rapid burst) | 600s (10 min) | `PORTSCAN_CLASSIC_BAN_STROBE` |
| Other | 1800s | `PORTSCAN_CLASSIC_BAN_DEFAULT` |

Progressive banning (`PORTSCAN_CLASSIC_PROGRESSIVE_BAN="true"`): repeat offenders get
`PORTSCAN_CLASSIC_PROGRESSIVE_MULTIPLIER` (2) times the duration, up to
`PORTSCAN_CLASSIC_PROGRESSIVE_MAX` (86400s, 24h).

### Shipped keys that are not applied

As of v1.237.0 these keys have no reader: `PORTSCAN_MAX_BLOCKED_IPS`,
`PORTSCAN_MAX_BAN_DURATION`, `PORTSCAN_MIN_REBLOCK_INTERVAL`,
`PORTSCAN_WHITELIST_MONITORING`, `PORTSCAN_HYBRID_CLASSIC_LOGGING`,
`PORTSCAN_HYBRID_SURICATA_DETECT` (`main.conf`); the per-class window keys above; the
`PORTSCAN_CLASSIC_LOG_PORTS_*`, `_LOG_CLOSED_PORTS`, `_LOG_ALL_NEW`, `_CLEANUP_INTERVAL`,
`_STATE_TTL`, `_USE_METERS`, `_METER_SYN`, `_METER_NEW`, `_AUTO_TUNE`, `_AUTO_TUNE_PERIOD`,
`_BASELINE_RATE`, `_LOG_LEVEL`, `_LOG_ALL_DETECTIONS`, `_LOG_PORT_DETAILS` keys
(`classic.conf`); and most of `portscan/suricata.conf` (detection toggles, signature IDs,
patterns, poll interval, alert rate). Use the central whitelist
to exempt addresses: `nftban whitelist add --static <IP>`. Without `--static` the entry is
lost at the next firewall rebuild, reload or sync.

---

## State Model (v1.81)

This module follows the 4-axis model:

- **Config:** ENABLED / DISABLED
- **Structural:** PRESENT / MISSING (chain exists + jump rule in input chain)
- **Runtime:** PASS (no daemon dependency for kernel logging; userspace analysis
  is not part of runtime axis evaluation)
- **Effective:** IDLE (always, due to lack of observable evidence from kernel).
  The chain may be actively logging, but without a dedicated counter the
  validator has no kernel evidence to prove it.

### Truth table

| Config | Structural | Runtime | Effective | System Contribution |
|---|---|---|---|---|
| DISABLED | — | — | — | skip |
| DISABLED | PRESENT (residual) | PASS | — | valid residual (chain logs but no analysis) |
| ENABLED | PRESENT (chain exists) | PASS | IDLE (no evidence) | Module contributes no effective evidence; system state determined by other modules |
| ENABLED | PRESENT (chain exists, rules = 0) | PASS | — | DEGRADED (empty chain, B80-3) |
| ENABLED | MISSING | PASS | — | DEGRADED |

### Why this module contributes no effective evidence

When portscan is ENABLED and structurally PRESENT, the validator cannot prove
enforcement for this module using kernel evidence. The chain is logging and
the classic detector may be banning, but without a dedicated counter there is
no kernel proof. This module's effective axis is based on STRUCTURAL evidence
only. The overall system state is determined by other modules — if DDoS is
ENFORCING, the system is PROTECTED regardless of portscan's evidence gap.

---

## CLI Commands

```bash
nftban portscan status       # Show module state and configuration
nftban portscan enable       # Enable portscan detection
nftban portscan disable      # Disable portscan detection
nftban portscan check        # Run manual detection now (parse logs)
nftban portscan history      # View detected port scans (last 24h)
nftban portscan stats        # Portscan statistics
nftban portscan config       # Show detection configuration
nftban portscan test         # Test the detection rules
nftban portscan sync         # Sync logs from journalctl
nftban portscan mode [MODE]  # Show or set PORTSCAN_MODE (auto|classic|suricata)
nftban portscan reload       # Re-apply rules for the current config
```

---

## Verification (MANDATORY)

```bash
# Check if chain exists (structural)
nft list chain ip nftban portscan_detection
# Expected: chain with 2 log rules (TCP SYN + UDP)
# Empty chain = DEGRADED

# Check jump rule exists in input chain
nft list chain ip nftban input | grep portscan
# Expected: "jump portscan_detection"

# Check kernel logs for portscan events
journalctl -k --since "1 hour ago" | grep "NFTBAN_PORTSCAN" | head -5
# Shows logged connection attempts (if any)
# Zero entries = no suspicious traffic logged (NEUTRAL, not failure)

# Check module state via validator
nftban validate --json | jq '.modules.portscan'
# Expected: {"config":"enabled","structural":"present","effective":"idle"}
# effective is always "idle" — no counter evidence available

# Check if classic detector found anything
nftban portscan history
# Shows detected scans and bans issued (last 24h)
```

---

## Failure Modes

### DEGRADED: ENABLED but chain missing

**Symptom:** Validator reports `structural: "missing"` for portscan.
**Cause:** Module enabled but chain not loaded.
**Fix:** `nftban portscan enable` or `nftban firewall rebuild`

### DEGRADED: Chain exists but has 0 rules (B80-3)

**Symptom:** Finding VAL-CHAIN-004 for portscan_detection.
**Cause:** Failed enable or partial rebuild.
**Fix:** `nftban portscan enable`

### Detection running but 0 bans

**Symptom:** Kernel logs show `NFTBAN_PORTSCAN:` entries but `nftban portscan
history` shows no detections.
**Possible causes:**
- Thresholds not reached (scanners hit fewer ports than configured minimum)
- Log source misconfiguration (classic detector reading wrong file — see
  v1.81.1 portscan log-path collision fix)
- Log rotation or journal vacuuming removed evidence before analysis

**Not a cause:** Zero detections does NOT mean the module is broken. It may
mean no scanner exceeded the configured thresholds.

### Classic cycle stopped by the event log (EL9/EL10 Enforcing)

**Symptom:** classic mode on EL9/EL10 with SELinux Enforcing records no connection,
detects nothing and bans nothing, although `NFTBAN_PORTSCAN:` lines are logged.
**Cause:** for each scan event the classic detector calls `logger -t nftban-portscan-event`
and appends a line to `/var/log/nftban/portscan-events.log`. The cycle runs under
`set -Eeuo pipefail`. When the daemon's domain may not write `/dev/log`, `logger` exits 1
and the whole cycle stops at the first scan line; the lines it read are not read again.
Observed in the acceptance of the unpublished v1.238.1 candidate. The same `logger`
call is in v1.237.0; whether v1.237.0 is affected at run time is not verified.

**As of v1.238.4 (#1534):** the event log is best-effort.
- A failed `logger` call is ignored.
- A failed write to `portscan-events.log` prints one warning per cycle on stderr (the
  daemon's journal): `nftban: WARN portscan: event record not written to … detection
  continues, event logging is lost for this cycle`.
- Detection, state update and bans continue and keep their own results.

Check:

```bash
journalctl -u nftband --since "10 min ago" | grep 'event record not written'
journalctl -t nftban-portscan-event --since "10 min ago"
```

### Residual chain after disable

When portscan is DISABLED but the chain persists from a prior enable, the
chain continues logging to kernel journal. No analysis or banning occurs
because the classic detector does not run when disabled. This is a valid
residual state — informational, not DEGRADED.

---

## Limitations

- **No dedicated kernel counter.** This is the primary evidence gap. The
  validator cannot prove portscan enforcement from kernel alone. A future
  schema version may add a `portscan_drop` counter.
- **Log-based evidence is fragile.** Kernel log entries can be lost to
  `printk` rate limiting, journal vacuuming (`SystemMaxUse`), or logrotate.
  If log evidence is unavailable, the detector finds nothing — not because
  there are no scans, but because the evidence was lost.
- **Shared enforcement counter.** Bans issued by the portscan detector land
  in `blacklist_manual_ipv4/ipv6` and are counted by
  `input_blacklist_manual_drop`. This counter is shared with operator manual
  bans (`nftban ban`) and LoginMon bans. Per-source attribution requires
  daemon journal evidence (ban log CLASS field).
- **Rate-limited logging.** The kernel chain logs at 10/second burst 50.
  Under a fast portscan, most packets
  are NOT logged. The classic detector sees a sample, not the full scan.
  This is by design — logging every packet would overwhelm the journal.
- **Classic detector is shell-based.** The log parsing and aggregation runs
  in bash. On high-volume hosts, the input is bounded
  by the v1.82 Step 5 fix (tail -5000 input cap).

---

**Validation (v1.240.0 statements):** whitelist lifetimes: NFTBan v1.240.0, Debian 13, root console, IPv4 and IPv6, 2026-12-22: an entry added without `--static` was gone from the kernel set after `nftban sync`, `nftban firewall reload`, `nftban firewall rebuild` and a reboot; an entry added with `--static` stayed. Other distributions: not yet verified. Detection: the version at the top of this page applies.
