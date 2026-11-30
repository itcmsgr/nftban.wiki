# BotScan (Web Access-Log Abuse Scanner)

BotScan is a log-driven detector that reads web server access logs and bans source
IPs that match web-abuse patterns or cross volume thresholds. It is the owner of
web-endpoint abuse detection.

> Last verified: configuration file, defaults, schedule and CLI against v1.237.0 (2026-11-23); detection internals v1.218.7.

---

> **Is BotScan banning or only logging on my server, and what happened to one IP?** See [BotScan Action Modes](BotScan-Action-Modes): check your mode, then follow one IP from detection to the kernel.

## Role and boundary

BotScan is a **scanner**, not a runtime traffic guard. It reacts to what is already
recorded in the access log, on a timer cadence — it is not in the packet path.

| Module | Owns | Does not own |
|--------|------|--------------|
| **BotScan** | Web access-log abuse — pattern matches and endpoint-volume floods | Packet-rate enforcement; credential-failure scoring |
| **BotGuard** | Runtime HTTP burst/concurrency behavior (the `http_bot_guard` nft chain) | Access-log content; endpoint-volume detection |
| **Login Monitoring** | Credential-failure / `auth_failure` events from auth logs | The 200-body result of a web request |

---

## How it works

- **Trigger model:** a timer-driven batch scanner, not realtime. A flood is detected
  on the next scan cycle, not at request time.
- **Source:** web server access logs, read by the BotScan collector
  (`nftban-botscan-collector.service`, running as the `nftban` user with
  `CAP_DAC_READ_SEARCH`) into the spool directory `/run/nftban/botscan`. The scanner
  (`nftban-botscan.service`) reads the spool — it does not need elevated read
  capability itself.
- **Latency:** detection lag equals the collector/scanner timer cadence (as of
  v1.237.0: collector every 5 min, scanner every 10 min, each with a small random
  delay). BotScan is for sustained abuse, not single-packet response.
- **Health:** when no web access log is present or readable, BotScan reports
  `WARN_NO_LOGS` / `NO_LOGS` rather than appearing healthy with no input.

---

## Detection classes

### 404 flood
Per-IP count of `404` responses within a window. Default threshold `BOTSCAN_404_THRESHOLD=50`
within `BOTSCAN_404_WINDOW=300` seconds.

### Exploit / webshell / scanner patterns
Configurable URL/User-Agent patterns with per-pattern threshold, window, and ban
duration. Managed with `nftban botscan patterns …`.

### Bad-bot / AI-bot categories
User-Agent category lists (`badbots`, `aibots`, `scanner`, `custom`). Enable or
disable banning per bot with `nftban botscan blockbot <name>` / `allowbot <name>`.

### Verified-crawler handling
A crawler claiming to be Googlebot/Bingbot by User-Agent is verified by
forward-confirmed reverse DNS (FCrDNS) before being exempted, because the User-Agent
string alone is spoofable. Verification is fail-closed and controlled by
`BOTSCAN_VERIFY_CRAWLERS` (default `true`). A spoofed crawler is treated as a bad bot.

### Endpoint-flood protection (XML-RPC / wp-login)
As of **v1.190.1**, BotScan counts requests to a watched endpoint **per source IP,
per endpoint, per window**, independent of response status, and bans an IP that
exceeds the threshold.

- **Why status-independent:** `POST /xmlrpc.php` and `POST /wp-login.php` floods are
  frequently answered with `200 OK` — the request is well-formed, the payload is the
  attack. A detector keyed on error status alone never sees them.
- **Volume-based:** a single request never bans, so legitimate XML-RPC traffic
  (Jetpack, pingbacks, mobile apps) below the threshold is unaffected. It is **not** a
  blanket URL-pattern ban.
- **Defaults** (built-in; these keys are not in the shipped file. Set them in
  `/etc/nftban/conf.d/botscan/main.conf.local` to change them):

| Setting | Default | Meaning |
|---------|---------|---------|
| `BOTSCAN_ENDPOINT_FLOOD_ENABLED` | `true` | Master switch. |
| `BOTSCAN_ENDPOINT_FLOOD_METHOD` | `POST` | HTTP method counted. |
| `BOTSCAN_ENDPOINT_FLOOD_THRESHOLD` | `30` | Requests per window, per IP, per endpoint, before a ban. |
| `BOTSCAN_ENDPOINT_FLOOD_WINDOW` | `60` | Window length, in seconds. |
| `BOTSCAN_ENDPOINT_FLOOD_BAN` | `3600` | Ban duration, in seconds. |
| `BOTSCAN_ENDPOINT_FLOOD_ENDPOINTS` | `xmlrpc.php wp-login.php` | Space-separated watched endpoints. |

---

## Configuration

As of v1.237.0, BotScan reads built-in defaults, then
`/etc/nftban/conf.d/botscan/main.conf`, then `/etc/nftban/conf.d/botscan/main.conf.local`
(last value wins). The `.local` file must be readable by the scanner (mode `0640`, group
`nftban`); an unreadable file is ignored with a `[WARN] botscan: … NOT readable` message.
Pattern definitions ship under `/etc/nftban/patterns.d/botscan/` with a three-tier
`override.local` no-clobber model.

Key defaults: `BOTSCAN_ENABLED="true"`, `BOTSCAN_ACTION_MODE="both"` (`alert` | `ban` |
`both`), `BOTSCAN_404_THRESHOLD=50`, `BOTSCAN_404_WINDOW=300`, `BOTSCAN_404_BAN=3600`,
`BOTSCAN_VERIFY_CRAWLERS=true`, `BOTSCAN_LOG_FILE=/var/log/nftban/botscan.log`, plus the
endpoint-flood settings above.

---

## Systemd units

| Unit | Purpose |
|------|---------|
| `nftban-botscan-collector.service` | Collector — reads access logs as `nftban` + `CAP_DAC_READ_SEARCH`, writes the spool `/run/nftban/botscan`. |
| `nftban-botscan-collector.timer` | Runs the collector every 5 min (2 min after boot). |
| `nftban-botscan.service` | Scanner — classifies spooled log lines and emits ban signals. |
| `nftban-botscan.timer` | Runs the scanner every 10 min (5 min after boot). |

---

## Enforcement path

BotScan does not write nftables directly. The scanner emits a batch signal
(`/var/lib/nftban/botguard/batch_signals.jsonl`) that the daemon (`nftband`) applies
to the nftables ban set. Both IPv4 and IPv6 sources are handled. No new nftables
rules or schema fields are introduced by the access-log detectors — they feed the
existing ban/enforcement path.

### Known issues (v1.237.0)

Measured on lab hosts running v1.237.0, with BotGuard enabled (the normal path, where
BotScan signals go through BotGuard):
- **The requested ban duration is not kept.** BotScan's per-rule duration (for example
  `BOTSCAN_404_BAN`, `BOTSCAN_ENDPOINT_FLOOD_BAN`) travels with the signal, but the ban
  that reaches the blacklist carries none, so the daemon's 1-hour default applies and the
  ban is escalated (`bans.log` shows `3600` for these bans).
- **A short request becomes a blacklist ban as well as a throttle.** A signal asking for
  1800 s or less becomes BotGuard "grey" (throttle); BotGuard then also publishes a ban
  event for that change, so the address is additionally banned for 1 hour.
- **`bans.log` records BotScan bans as `ddos`** (or as `manual` when BotScan runs outside
  the processor and calls `nftban ban --source botscan`). Use `botscan.log` to see that
  BotScan made the decision; `src_ddos` counters include these bans.

**As of v1.238.4 (#1520 and #1517 via #1526):**
- a grey decision stays a throttle in `http_bot_grey` with no blacklist entry;
- a BotScan ban lasts the requested duration, capped at BotGuard's ban TTL;
- `bans.log` records these bans as `botscan`; class, duration and kernel set are
  unchanged by the label. There is no separate `src_botscan` counter.

The BotGuard-disabled path keeps its fixed mapping (grey 3600 s, ban 86400 s).

**IPv6 sources (v1.237.0 and earlier).** A grey or ban decision for an IPv6 address did
not reach the IPv6 sets `http_bot_grey6` / `http_bot_ban6`. **As of v1.238.4 (
#1530):** fixed; see [BotGuard › Limitations](BotGuard#limitations) for the cause, the
stray IPv4-typed sets that may remain on upgraded hosts, and check commands.

---

## Verification

```bash
# 1. What BotScan decided (report layer)
grep -E 'endpoint_flood|404 flood|pattern' /var/log/nftban/botscan.log

# 2. Kernel evidence — the banned IP is in the active ban set
nftban search <ip>
nft list set ip nftban blacklist_manual_ipv4 2>/dev/null | grep <ip>

# 3. Scanner ran and is healthy
systemctl status nftban-botscan.service
nftban botscan status
```

A log line is a report, not proof of enforcement — confirm the ban in kernel state.
When the ban duration elapses, the entry is removed on the normal expiry path.

---

## Limitations

- **Not realtime.** Detection lag equals the scanner timer cadence; BotScan addresses
  sustained abuse, not single-request response.
- **Requires readable access logs.** No web log, or an unreadable one, means no
  BotScan coverage (surfaced in health as `WARN_NO_LOGS` / `NO_LOGS`).
- **Low-and-slow L7 floods** that stay under both the endpoint-flood volume threshold
  and the BotGuard burst rate are not detected by either module.

---

## References

- BotGuard (runtime HTTP burst/concurrency): [BotGuard](BotGuard)
- Login Monitoring (credential-failure owner): [Login-Monitoring](Login-Monitoring)
- Source: `cli/lib/nftban/core/nftban_botscan.sh`, `cli/lib/nftban/cli/cmd_botscan.sh`
