# BotScan Action Modes

Explains what `BOTSCAN_ACTION_MODE` does in NFTBan v1.238.4: whether BotScan only logs or also bans, where a ban goes, what is logged and counted, and how to verify a ban in the kernel.

> **As of v1.238.4** (commit `1f9baf21`). Every statement is traced to source in the [Evidence appendix](#evidence-appendix). Statements marked *(code-derived)* were read in source and not run on a host. Numbers in brackets such as **[E12]** point to the appendix.

**In my configured mode, will BotScan alert or ban, and how do I check what happened to one IP?** Sections 1 to 3 answer this. Run the commands as root. The examples use the documentation address `203.0.113.10`. Replace it with the address you are checking.

## 1. What mode am I in?

```bash
nftban botscan status | grep -E 'Enabled|Action Mode'
```

```text
Enabled:        true
Action Mode:    both
```

- This reads `/etc/nftban/conf.d/botscan/main.conf` and then `main.conf.local`. These are the same files the scanner reads **[E3][E33s]**.
- `Enabled: true` with `Action Mode: both` means BotScan scans and bans. No action needed.
- `Enabled: false` means the scanner is disabled **now**. If you are looking into an earlier ban, still follow the steps in section 3: the mode then may have been different.
- Use this command, not `nftban status` or `nftban botscan stats`. Those two can show a different mode from the one the scanner uses (gaps G3 and G4).

## 2. Will it alert or ban in that mode?

| Mode shown | What BotScan does |
|---|---|
| `alert` | Ordinary detections log `[ALERT] Would ban …` in the journal and are not banned **[E5][E6]**. If you enabled HTTP campaign detection, its signals can still be emitted (gap G2). Campaign detection is off by default **[E13][E14]**. |
| `ban` | Detects and bans. Same behaviour as `both` **[E1][E9]**. |
| `both` (shipped default) | Detects and bans. The daemon adds the address to `blacklist_manual_ipv4` or `blacklist_manual_ipv6` **[E1][E25][E33a]**. |
| anything else (for example a typo such as `Alert`) | Bans. Only the exact value `alert` stops bans (gap G3) **[E5]**. |


## 3. What happened to this one IP?

Run the steps in order. Stop at the first result that answers your question. Use `grep -F` as shown: it matches the address literally (the dots in an IPv4 address are not wildcards). A missing line means "no matching record found in this log", not that nothing happened.

### Step 1: Did the scanner decide to ban it?

```bash
grep -F '|203.0.113.10|' /var/log/nftban/botscan.log | tail -3
```

```text
2026-11-30T09:12:04+00:00|botscan-404|203.0.113.10|3600|SIGNAL|404 flood: 63 in 41s (request time)
```

- A `SIGNAL` line means the scanner sent a ban request to the daemon. The fields are time, rule source, IP, requested seconds, action, and reason **[E9]**. This line does not prove the ban was applied. Go to Step 3.
- A `SKIPPED_SHARED_EDGE` line means BotScan refused to ban the address because it belongs to a CDN edge range **[E11]**:

  ```text
  2026-11-30T09:12:04+00:00|botscan-404|203.0.113.10|0|SKIPPED_SHARED_EDGE|skipped: address is a shared CDN edge (…); the web log records the proxy, not the client; configure real-IP restoration in the web server — 404 flood: 63 in 41s (request time)
  ```

  Next action: configure real-IP restoration in the web server (see [Why a ban may be skipped](#why-a-ban-may-be-skipped)).
- If there is no line and the mode is `alert`, the decision is only in the journal. Go to Step 2.
- If there is no line and the mode is `ban` or `both`: no matching record was found in this log. Because of the known reporting gaps (see [Known gaps](#known-gaps-as-of-v12384)), that alone does not prove what happened; continue with Step 4 to check the kernel.

### Step 2 (alert mode): What would it have banned?

```bash
journalctl -u nftban-botscan.service --since today | grep -F '203.0.113.10'
```

```text
Nov 30 09:12:04 web1 nftban-botscan[48211]: [ALERT] Would ban 203.0.113.10 for 3600s: 404 flood: 63 in 41s (request time)
```

- BotScan matched this address and did not ban it, because the mode is `alert` **[E6]**.
- If detect-only is what you want, no action needed.
- If you want this kind of match to be banned, switch the mode (see [Changing the mode](#changing-the-mode)).
- If there is no line: no matching record was found in the journal entries that are still kept (the journal may have rotated).

### Step 3: Did the daemon apply it?

The daemon handles BotScan signals in one of two ways, depending on whether BotGuard (HTTP Guard) is enabled. First, check which way applies on this host:

```bash
grep -H '^HTTP_BOTGUARD_ENABLED=' /etc/nftban/conf.d/botguard/main.conf /etc/nftban/conf.d/botguard/main.conf.local /etc/nftban/nftban.conf.local 2>/dev/null
```

```text
/etc/nftban/conf.d/botguard/main.conf:HTTP_BOTGUARD_ENABLED="false"
```

The last file in the output wins, because the daemon reads `main.conf`, then `main.conf.local`, then `nftban.conf.local` **[E21a]**. In this example BotGuard is disabled, which is the shipped default **[E21]**.

**If BotGuard is disabled:**

```bash
grep -F 'ip=203.0.113.10 ' /var/log/nftban/botguard.log | tail -1
```

```text
2026-11-30 09:13:01 [INFO   ] botscan ban → blacklist_manual_ipv4 ip=203.0.113.10 ttl=86400s requested=3600s reason=botscan:botscan-404
```

- The daemon queued the ban in `blacklist_manual_ipv4`. The rule asked for 3600 seconds and the daemon enforces 86400 seconds: a `ban` gets 24 hours and a `grey` gets 1 hour **[E26][E30]**.
- `bans.log` has no line for this ban. That is a known gap (G1), not a failure.
- Go to Step 4.
- If there is no line, look for `botscan ban skipped` (CDN edge **[E32]**) in `botguard.log`, or for `never-ban exempt` in `journalctl -u nftband` **[E25]**.

**If BotGuard is enabled:**

```bash
grep -F '|203.0.113.10|' /var/log/nftban/bans.log | tail -1
```

```text
2026-11-30|09:13:01|botscan|203.0.113.10|UNK|BANNED|batch_signal:ban|9f3c2a7b1d4e6f08|3600|escalated
```

- The daemon banned the address with source `botscan`, for the requested 3600 seconds (capped at `HTTP_BOT_BAN_TTL`) **[E28][E34][E36]**.
- Go to Step 4.
- A `grey` decision (rule duration of 1800 seconds or less) writes no `bans.log` line. It only throttles the address through `http_bot_grey` **[E28]**.

### Step 4: Is it in the kernel now?

```bash
nft get element ip nftban blacklist_manual_ipv4 '{ 203.0.113.10 }'
```

```text
table ip nftban {
	set blacklist_manual_ipv4 {
		type ipv4_addr
		flags timeout
		elements = { 203.0.113.10 timeout 1d expires 23h46m12s }
	}
}
```

- The address is blocked now and the ban expires at the time shown. No action needed.
- For IPv6, use `nft get element ip6 nftban blacklist_manual_ipv6 '{ 2001:db8::10 }'`.
- With BotGuard enabled, the address is also in `http_bot_ban` (or `http_bot_ban6` for IPv6) **[E29]**.
- `nftban search 203.0.113.10` gives the same answer through the CLI **[E44]**. Do not use `nftban check`, because it does not look in this set (G5).

If the result is instead:

```text
Error: Could not process rule: No such file or directory
```

the address is not in the set. Compare the time in Step 3 with the `ttl` shown there:

- If the ttl has passed, the ban has expired. No action needed.
- If the ttl has not passed, check the BotScan hand-off:

  ```bash
  nftban health | grep -A5 'HTTP Exploit Scanner'
  ```

  A line `Handoff: … BROKEN — bans not applied` means signals are not reaching the kernel **[E35]**. Report it with that output.

## Tasks

| I want to… | Command | How I know it worked |
|---|---|---|
| See the current mode | `nftban botscan status` (line `Action Mode:`), or `nftban health` (BotScan block, `Config:` line) | `alert` means detect-only. `ban` or `both` means BotScan enforces. These two commands read `main.conf` and `main.conf.local`, the same files the scanner reads **[E3][E33][E35]**. |
| Switch from `alert` to `both` | Edit `/etc/nftban/conf.d/botscan/main.conf.local` and set `BOTSCAN_ACTION_MODE="both"`. Keep the file readable by group `nftban` (mode 0640, `root:nftban`). | `nftban botscan status` shows `Action Mode: both`. After the next scheduled run (up to about 12 minutes, or start one with `systemctl start nftban-botscan.service`), the journal has no new `Would ban` lines, and `/var/log/nftban/botscan.log` gets `SIGNAL` lines for new detections **[E9][E17][E18][E20]**. No daemon restart is needed. |
| Check that a ban reached the kernel | `nft get element ip nftban blacklist_manual_ipv4 '{ <ip> }'` (IPv6: `ip6 nftban blacklist_manual_ipv6`). Also `grep 'botscan ban →' /var/log/nftban/botguard.log` when BotGuard is disabled. | The element prints with `timeout` and `expires`. A `botscan ban → blacklist_manual_ipv4 ip=<ip> ttl=86400s requested=7200s …` line shows the daemon queued it **[E26]**. |
| See what BotScan would ban (alert mode) | `journalctl -u nftban-botscan.service \| grep 'Would ban'` | Each line names the address, the requested duration, and the rules that matched **[E6]**. These events are not written to `botscan.log` in alert mode (see G7). |
| Find why a ban was skipped | `grep SKIPPED_SHARED_EDGE /var/log/nftban/botscan.log`, then `grep 'botscan ban skipped' /var/log/nftban/botguard.log`, then `nftban botscan status` (line `CDN edges: … bans skipped`) | The scanner writes a `SKIPPED_SHARED_EDGE` line that names the CDN range **[E11]**. The daemon logs `botscan ban skipped: … shared CDN edge` **[E32]**. A never-ban exemption (admin, whitelist, system, or live SSH address) is logged in the daemon journal as `never-ban exempt` **[E27]**. |
| See the requested and enforced duration | `nftban botscan status` (line `Ban duration:`) | `last ban requested 7200s, enforced 86400s` **[E16]**. This line reads only the BotGuard-disabled path (see G6). |

## Mode table

| Mode | Detects | Bans in kernel | Where it is logged | What is counted |
|---|---|---|---|---|
| `alert` | Yes. Rule matches, 404 flood, and endpoint flood are evaluated **[E5][E6][E8]**. | No, for rule, 404, and endpoint-flood matches **[E5][E8]**. Exception: HTTP campaign signals are not affected by alert mode (G2). | Journal (`nftban-botscan`): `[ALERT] Would ban …`, `[ALERT] Would NOT ban … shared CDN edge`, `Banned: N IPs` **[E6][E11][E15]**. `botscan.log`: `SKIPPED_SHARED_EDGE` lines only **[E11]**. | `bans_emitted` counts every "would ban" decision **[E7]**. `signals_emitted` is not increased, because no signal file is written **[E10]**. |
| `ban` | Yes | Yes | Same as `both` | Same as `both` |
| `both` (default) | Yes | Yes, through the daemon: `blacklist_manual_ipv4`/`_ipv6` in all cases, plus `http_bot_ban`/`http_bot_ban6` when BotGuard is enabled (see [Where a ban goes](#where-a-ban-goes)) | Journal: `Banned: N IPs`. `botscan.log`: `SIGNAL` and `SKIPPED_SHARED_EDGE` lines. `botguard.log`: `botscan ban → …` (BotGuard disabled) or a classification line (BotGuard enabled). `bans.log`: a `botscan` line only when BotGuard is enabled (G1) **[E9][E26][E34]**. | `bans_emitted` and `signals_emitted` on the scanner side **[E7][E10]**. Daemon `BanCount` and `batch_signals_applied` **[E26][E24]**. `nftban_bans_total` and Prometheus ban metrics only when BotGuard is enabled (G1, G8). |

The value check is `== "alert"`. Any other value enforces, including a mistyped value such as `Alert` or `detect` (G3) **[E5][E8]**.

## Prerequisites

- NFTBan v1.238.4.
- Root, for `nft`, `journalctl`, and to read `/var/lib/nftban/botguard/botscan_ban_evidence.jsonl`, which the daemon creates with mode 0600 **[E40]**.
- `BOTSCAN_ENABLED="true"` (the shipped default) **[E1]**.
- `jq`, for the JSON reads below.

## How BotScan runs

- `nftban-botscan.timer` starts `nftban-botscan.service` 10 minutes after the previous run, plus up to 2 minutes of random delay **[E20]**.
- The service is a oneshot unit. It runs `/usr/lib/nftban/sbin/nftban-botscan-processor` as user `nftban`, and its output goes to the journal under the identifier `nftban-botscan` **[E19]**.
- Each run loads the BotScan configuration again: first `conf.d/botscan/main.conf`, then `main.conf.local` **[E3][E18]**.
- The processor sets `BOTSCAN_BATCH_SIGNAL_MODE=true` **[E18]**. Because of this, a scheduled run does not ban anything itself. It writes ban requests ("signals") to `/var/lib/nftban/botguard/batch_signals.jsonl` **[E9][E10]**.
- The `nftband` daemon reads that file about every 60 seconds and makes the kernel change **[E22][E23][E24]**.

## Where a ban goes

How a scheduled run turns a detection into a signal *(code-derived)*:

- A rule, 404-flood, or endpoint-flood decision becomes one JSON line in `batch_signals.jsonl` **[E9][E10]**.
- A requested duration of 1800 seconds or less is sent as `action=grey`. A longer one is sent as `action=ban` **[E9]**.
- An endpoint-flood decision is always sent as `ban` **[E8]**.
- Each signal carries the rule's requested duration as `requested_ttl_sec` **[E10]**.

The daemon processes the signal file about every 60 seconds (`HTTP_BOT_FAST_LOOP_INTERVAL`, shipped as `60`) **[E22][E23]**. Signals older than 45 minutes are counted as expired and not applied **[E24]**. Which path runs depends on `HTTP_BOTGUARD_ENABLED` in `/etc/nftban/conf.d/botguard/main.conf`, which ships as `"false"` **[E21]**.

### BotGuard disabled (shipped default)

The daemon runs a separate BotScan consumer that does not use BotGuard classification **[E22]**. For each `ban` or `grey` signal, the daemon:

1. Skips the address if it is in a shared CDN edge range. It writes a WARN line to `botguard.log` **[E32]**.
2. Suppresses signals whose request class looks like browser traffic **[E25]**.
3. Skips never-ban addresses (admin, whitelist, system, live SSH) **[E25][E27]**.
4. Queues the ban in the opqueue for `blacklist_manual_ipv4` or `blacklist_manual_ipv6`, with a fixed timeout **[E25][E30]**:
   - `grey` gets 3600 seconds.
   - `ban` gets 86400 seconds.
   - The rule's own duration is not used. It is recorded as "requested" next to the enforced value **[E30]**.
5. Writes a record to `botscan_ban_evidence.jsonl` and the line `botscan ban → <set> ip=<ip> ttl=<n>s requested=<n>s reason=…` to `botguard.log` **[E26][E40]**.

The opqueue applies queued changes to the kernel every 100 ms by default. After a successful add, it records `source=botscan` for that element in the daemon's source index **[E30][E31]**.

This path does not publish a ban event. Because of that, it writes nothing to `bans.log`, does not update the Prometheus ban metric, and does not run persistent-offender escalation **[E26][E34]** (G1).

### BotGuard enabled

The BotGuard module processes the signals **[E28]**. A shared CDN edge is skipped, and browser-like request classes are suppressed **[E28]**.

- A `grey` signal adds the address to `http_bot_grey` or `http_bot_grey6` for `HTTP_BOT_GREY_TTL`, shipped as 1800 seconds **[E21][E28]**. It does not create a blacklist ban **[E28]**.
- A `ban` signal:
  - adds the address to `http_bot_ban` or `http_bot_ban6` for the rule's requested duration, capped at `HTTP_BOT_BAN_TTL` (shipped as 345600 seconds, 96 hours) **[E21][E28][E29]**;
  - publishes a ban event with that duration **[E28]**. The daemon's ban handler then:
    - adds the address to `blacklist_manual_ipv4` or `blacklist_manual_ipv6` with the same timeout **[E33a][E34]**;
    - writes a `bans.log` line with source `botscan` **[E34][E36]**;
    - updates the Prometheus ban metric with source label `botguard` **[E34]**;
    - starts a persistent-offender escalation check **[E34]**.

The state change is applied only when the state changes. A new `ban` signal for an address that BotGuard already holds as banned is not enforced again **[E28]**.

Both paths go through the same opqueue, and both run the never-ban check again before adding an element **[E27]**.

### Manual `nftban botscan check`

A manual run does not set `BOTSCAN_BATCH_SIGNAL_MODE` **[E37]**. In `ban` or `both` mode it calls `nftban ban <ip> --timeout <requested> --source botscan` directly. It then writes a `BANNED` line to `botscan.log` **[E9]**. That ban uses the rule's own duration, not the daemon mapping above. The daemon's IPC handler logs it to `bans.log` with source `botscan` **[E38]** *(code-derived; not run)*.

## What is logged where

| Sink | Written by | `alert` | `ban`/`both`, BotGuard disabled | `ban`/`both`, BotGuard enabled |
|---|---|---|---|---|
| Journal `nftban-botscan` (`journalctl -u nftban-botscan.service`) | scanner stdout **[E19]** | `[ALERT] Would ban …`, `[ALERT] Would NOT ban …`, `Banned: N IPs`, `BOTSCAN_SHARED_EDGE skipped=…` **[E6][E11][E15]** | `Banned: N IPs`, `BOTSCAN_SHARED_EDGE …` | same as disabled |
| `/var/log/nftban/botscan.log` (`TS\|source\|ip\|seconds\|ACTION\|reason`) | scanner **[E9][E11]** | `SKIPPED_SHARED_EDGE` only | `SIGNAL` (signal written; not proof of enforcement), `SKIPPED_SHARED_EDGE` | same as disabled |
| `/var/log/nftban/botguard.log` | daemon **[E26][E32]** | nothing from BotScan | `botscan ban → <set> ip=… ttl=…s requested=…s`, `botscan ban skipped: … shared CDN edge`, `batch consumer: applied=… expired=…` **[E24]** | classification line from `LogClassification`, `botscan ban skipped …`, `batch consumer: …` **[E28]** |
| `/var/log/nftban/bans.log` (`DATE\|TIME\|SOURCE\|IP\|COUNTRY\|STATUS\|REASON\|BANID\|TIMEOUT\|CLASS`) | daemon ban-event handler or IPC handler **[E34][E36][E38]** | nothing | **nothing** (G1) | `botscan` line, `ban` decisions only (not `grey`) |
| `/var/lib/nftban/botguard/botscan_ban_evidence.jsonl` | daemon **[E40]** | nothing | one record per queued ban, with `ttl_sec` and `requested_ttl_sec` | **nothing** for per-address bans (G6) |

## What is counted

| Counter | Where it appears | What increases it | Counts "would ban" in alert mode? | Counts real kernel bans? |
|---|---|---|---|---|
| `bans_emitted` (per run), `bans_emitted_total` | Journal `Banned: N IPs`. `/var/lib/nftban/botscan/runstate.json`. `nftban health` BotScan `Runtime: bans_emitted=` **[E7][E15][E35][E41]** | Each rule, 404-flood, or endpoint-flood decision made by the scanner **[E7]** | **Yes** | No. It is a scanner decision count. It also counts rule and 404 decisions that were then skipped as a shared CDN edge (G9). It does not count daemon-side suppressions or exemptions. |
| `signals_emitted_total` | `runstate.json` **[E10][E41]** | Each line written to `batch_signals.jsonl`, including campaign signals **[E10]** | No | No. It counts signals handed to the daemon. |
| `shared_edge_skipped_last` / `_total` | `nftban botscan status`, line `CDN edges: … bans skipped: last cycle X, total Y` **[E11][E16a]** | Scanner-side CDN edge skips **[E11]** | Yes. The guard runs before the mode check. | n/a |
| `batch_signals_applied`, `_expired`, `_shared_edge_skipped`, `batch_handoff_errors` | `/var/lib/nftban/botguard/botscan_consumer_status.json`. Health `Handoff:` line **[E24][E39][E35]** | Daemon consumer **[E24]** | No | `applied` counts queued bans on the disabled path. On the enabled path it counts every non-campaign signal that was processed, including ones that were suppressed **[E24]**. |
| `Ban duration:` | `nftban botscan status` **[E16]** | Last record in `botscan_ban_evidence.jsonl` | No | Only for the BotGuard-disabled path (G6) |
| Health `enforcement PROVEN/UNPROVEN` | `nftban health` (only on a DEGRADED or NO_INPUT verdict) **[E35]** | The evidence file exists and is not empty | No | Only for the BotGuard-disabled path (G6) |
| `Blocked (24h)`, `Blocked (Total)` | `nftban botscan stats` **[E42]** | `BANNED` lines in `botscan.log` | No | Only manual `check` runs. Scheduled runs write `SIGNAL`, so this shows 0 (G4). |
| `nftban_bans_total`, `nftban_bans_last_24h`, … | Prometheus exporter, `nftban stats` **[E43]** | `BANNED` lines in `bans.log` | No | Only BotGuard-enabled BotScan bans (G1) |
| `nftban_bans_by_source{source=…}`, `bans_by_source.*` | Prometheus exporter, `nftban stats` **[E43]** | `bans.log` source field | No | **No `botscan` bucket exists** (G8) |
| A Prometheus metric specific to BotScan | — | NOT FOUND in `cli/lib/nftban/exporters/` or `internal/metrics/` **[E43]** | — | — |

## Changing the mode

1. As root, add the key to the module override file. `nftban botscan enable` creates this file as `root:nftban` 0640 when it does not exist **[E17]**.

   ```bash
   # /etc/nftban/conf.d/botscan/main.conf.local
   BOTSCAN_ACTION_MODE="both"     # or "alert" for detect-only
   ```

2. Check that the scanner's account can read it. An unreadable override is ignored with a warning **[E3]**.

   ```bash
   ls -l /etc/nftban/conf.d/botscan/main.conf.local    # expect -rw-r----- root nftban
   ```

3. Nothing needs to be restarted. Each scheduled run reads the configuration again **[E3][E18]**. To apply it now instead of at the next timer run:

   ```bash
   systemctl start nftban-botscan.service
   journalctl -u nftban-botscan.service -n 50
   ```

There is no `nftban botscan mode` subcommand. The subcommands are `enable, disable, status, stats, config, check, patterns, history, test, bots, blockbot, allowbot, help` **[E45]**. Do not use `nftban config set` for this key (G3).

## Why a ban may be skipped

- **Shared CDN edge.** If the web server logs a CDN edge address as the client (no real-IP restoration), banning it would block every visitor routed through that edge. BotScan refuses to do this in all modes. The scanner checks the packaged ranges in `/usr/lib/nftban/data/botscan_shared_edges.tsv` and any ranges cached by `nftban trust` **[E11][E12]**. The daemon checks the same ranges again **[E32]**. The fix is real-IP restoration in the web server (nginx `real_ip`, Apache `mod_remoteip`) **[E16a]**. If no range data loads, the journal says `BOTSCAN_SHARED_EDGE ranges=UNMEASURED … NOT protected` **[E15]**.
- **Never-ban exemption** (admin, management, whitelist, system, or live SSH address): refused before it is queued **[E25][E27]**.
- **Browser-like request class**: suppressed by the daemon so it does not ban on request class alone **[E25][E28]**.
- **Stale signal**: older than 45 minutes when the daemon reads it **[E24]**.
- **Verified search crawler**: exempt from the 404-flood rule only, after a forward-confirmed reverse DNS check **[E8a]**.

## Known gaps as of v1.238.4

These are limited to gaps proven in code or measured on the fleet.

- **G1 — No `bans.log` line for BotScan bans when BotGuard is disabled.** *Measured on the fleet by the lead (register `BUG-BANSLOG-BOTSCAN-BANS-NOT-RECORDED-WHEN-BOTGUARD-DISABLED`); confirmed in code.* `bans.log` is written only by the daemon's ban-event handler and its IPC ban handler **[E34][E38]**. The BotGuard-disabled path calls `opQueue.EnqueueBan` directly. It publishes no ban event and writes no ban log line **[E25][E26]**. The opqueue does not write `bans.log` **[E31]**. As a result, these bans are also missing from `nftban_bans_total`, `nftban stats`, the Prometheus ban metric, and persistent-offender escalation.
- **G2 — Alert mode does not stop HTTP campaign signals** *(code-derived)*. `nftban_botscan_campaign_eval` checks only `BOTSCAN_CAMPAIGN_ENABLED` and server pressure, not `BOTSCAN_ACTION_MODE` **[E13]**. With `BOTSCAN_CAMPAIGN_ENABLED="true"` (shipped `false`), campaign signals are written and applied even when the mode is `alert` **[E13][E14]**.
- **G3 — Mode value and config precedence are inconsistent** *(code-derived)*:
  - Only the exact string `alert` disables bans. The schema declares a plain string with no allowed-value list **[E5][E4]**.
  - `nftban config set` writes to the central `/etc/nftban/nftban.conf.local` **[E46]**. `nftban status` applies that file last **[E33]**. The scanner never reads it after `main.conf` **[E3]**. The shipped `main.conf` sets `BOTSCAN_ACTION_MODE="both"` with a plain assignment **[E1]**, so a central `alert` setting is shown by `nftban status` but not used by the scanner.
- **G4 — `nftban botscan stats` reads stale or empty sources.** It reads the mode from `main.conf` only, not `.local` **[E42]**. Its `Blocked` counts look for `BANNED` lines, which scheduled runs never write because they write `SIGNAL` lines **[E9][E42]**. `nftban botscan history` has the same `BANNED`-only filter **[E42a]**.
- **G5 — `nftban check <ip>` does not see BotScan bans.** It queries only `whitelist_*` and `blacklist_*`. With no match, it reports `Default policy: DROP` / `blocked` **[E44a]**. Use `nft get element … blacklist_manual_*` or `nftban search <ip>` **[E44]**.
- **G6 — Enforcement evidence covers only the BotGuard-disabled path.** `botscan_ban_evidence.jsonl` is written by `applyBotscanBanSignal` and by campaign handling, not by the BotGuard-enabled `applyBatchSignal` **[E40][E28]**. With BotGuard enabled, `nftban botscan status` `Ban duration:` shows no data, and health can say `enforcement UNPROVEN` while bans are being applied.
- **G7 — Alert-mode detections are only in the journal.** In alert mode, `botscan.log` gets no line for a would-ban decision **[E6][E9]**. Journal retention therefore decides how long that history is kept.
- **G8 — No `botscan` source in the by-source metrics.** The `bans_by_source` buckets are login, portscan, ddos, manual, feeds, suricata **[E43]**. BotScan lines in `bans.log` (BotGuard enabled) are counted in totals only. The Prometheus ban metric for that path uses source label `botguard` **[E34]**.
- **G9 — `bans_emitted` counts CDN edges that were skipped.** For rule and 404-flood decisions, `nftban_botscan_ban_ip` returns success after the shared-edge skip, and the caller still increases `bans_emitted` **[E7][E11]**. The endpoint-flood path does not count them **[E8]**.

## Evidence appendix

All paths are at tag `v1.238.4`. `bs.sh` = `cli/lib/nftban/core/nftban_botscan.sh`. `guard.go` = `internal/botguard/guard.go`.

| ID | Claim | Evidence | Status |
|---|---|---|---|
| E1 | Shipped `BOTSCAN_ENABLED="true"`, `BOTSCAN_ACTION_MODE="both"`. Comment: `alert` detect-only, `ban` enforce, `both` identical to `ban` | `etc/nftban/conf.d/botscan/main.conf:27-33` | ✅ VERIFIED |
| E2 | In-code default `both` | `bs.sh:62` | ✅ VERIFIED |
| E3 | Load order: defaults, then `main.conf`, then `main.conf.local` via `_source_local`. Warning if `.local` is unreadable. No central overlay | `bs.sh:56-58,148-160,164-167`; `cli/lib/nftban/lib/env.sh:55-62` | ✅ VERIFIED |
| E4 | Schema: type string, default `both`, no allowed-value list | `cli/lib/nftban/data/config-schema.json:9220-9229` | ✅ VERIFIED |
| E5 | Only `== "alert"` suppresses a ban | `bs.sh:2531-2534`, `bs.sh:1819` | ✅ VERIFIED |
| E6 | Alert prints `[ALERT] Would ban <ip> for <n>s: <reason>` to stdout and writes no `botscan.log` line | `bs.sh:2531-2534`, `bs.sh:1819-1820` | ✅ VERIFIED |
| E7 | `bans_emitted` increased after every rule/404 `ban_ip` call, whatever the mode | `bs.sh:1763-1766`, `bs.sh:1796-1799` | ✅ VERIFIED |
| E8 | Endpoint flood: edge guard, then `continue`. Alert prints Would ban. Otherwise writes a signal with `ban` and score 80. Counted after the if/else | `bs.sh:1817-1830` | ✅ VERIFIED |
| E8a | Verified crawler exempt from the 404 flood only | `bs.sh:1780-1790` | ✅ VERIFIED |
| E9 | Batch mode: duration ≤1800 gives grey (score 50), otherwise ban (80). Writes a signal and a `SIGNAL` line. Direct mode calls `nftban ban … --timeout --source` and writes `BANNED` | `bs.sh:2536-2563` | ✅ VERIFIED |
| E10 | Signal file `/var/lib/nftban/botguard/batch_signals.jsonl`. `signals_emitted` increased. `requested_ttl_sec` added. flock append | `bs.sh:2284-2373` (counter `:2296`, file `:2298`, TTL `:2328-2332`) | ✅ VERIFIED |
| E11 | Shared-edge guard: alert prints `Would NOT ban`. `botscan.log` `SKIPPED_SHARED_EDGE`. `shared_edge_skipped` counter. Runs before the mode check | `bs.sh:2509-2519`, `bs.sh:2528-2529` | ✅ VERIFIED |
| E12 | Edge sources: packaged TSV plus `nftban trust` cache (cloudflare, fastly, quiccloud) | `bs.sh:2446-2475` | ✅ VERIFIED |
| E13 | Campaign eval checks only `BOTSCAN_CAMPAIGN_ENABLED` and pressure, then writes `ban` signals | `bs.sh:2213-2258` | ✅ VERIFIED |
| E14 | Campaign shipped off | `bs.sh:100`; `etc/nftban/conf.d/botscan/main.conf:99` | ✅ VERIFIED |
| E15 | Journal summary lines `BOTSCAN_SHARED_EDGE …`, `Banned: $banned IPs` (`banned` = `bans_emitted`) | `bs.sh:3039-3052` | ✅ VERIFIED |
| E16 | `Ban duration:` derived from the evidence file (`ttl_sec`, `requested_ttl_sec`) | `bs.sh:3088-3105`, `bs.sh:3148` | ✅ VERIFIED |
| E16a | Status `CDN edges:` line from `runstate.json` `shared_edge_skipped_last/_total`. Real-IP advice | `bs.sh:3150-3164` | ✅ VERIFIED |
| E17 | `enable` creates `main.conf.local` as 640 `root:nftban` | `cli/lib/nftban/cli/cmd_botscan.sh:441-447` | ✅ VERIFIED |
| E18 | Processor sources `bs.sh` on each run, exports `BOTSCAN_BATCH_SIGNAL_MODE=true`, runs `nftban_botscan_check` | `cli/sbin/nftban-botscan-processor:79-98` | ✅ VERIFIED |
| E19 | Unit: oneshot, `User=nftban`, journal, `SyslogIdentifier=nftban-botscan` | `install/systemd/nftban-botscan.service:37-48` | ✅ VERIFIED |
| E20 | Timer `OnUnitActiveSec=10min`, `RandomizedDelaySec=2min` | `install/systemd/nftban-botscan.timer:44,50` | ✅ VERIFIED |
| E21 | BotGuard shipped `HTTP_BOTGUARD_ENABLED="false"`, `HTTP_BOT_BAN_TTL="345600"`, `HTTP_BOT_GREY_TTL="1800"`, `HTTP_BOT_FAST_LOOP_INTERVAL="60"`. Go keys read | `etc/nftban/conf.d/botguard/main.conf:37,43,83,86`; `internal/botguard/config.go:255-301` | ✅ VERIFIED |
| E21a | BotGuard daemon config order: `main.conf`, then `main.conf.local`, then `/etc/nftban/nftban.conf.local` (highest) | `internal/botguard/config.go:184-210` | ✅ VERIFIED |
| E21b | Example log-line formats used in sections 1 and 3. `botguard.log`: `"%s [%-7s] %s"`. `bans.log`: 10 pipe-separated fields, `BANNED`, class `escalated` when timeout > 900. Reason `botscan:<Reasons[0]>`, where `Reasons[0]` is the scanner source such as `botscan-404` | `internal/botguard/logger.go:146-147`; `internal/banlog/banlog.go:66,87-89,191`; `cmd/nftband/daemon_init.go:242-248`; `guard.go:1087-1090`; `bs.sh:2289,2300-2311,2545` | ✅ VERIFIED (format). The rendering of the `nft get element` output and its error text is ⚠️ LIKELY: it comes from nftables, not NFTBan |
| E22 | BotGuard disabled: standalone consumer started, bans go to `blacklist_manual` | `guard.go:241-256`, `guard.go:1115-1135` | ✅ VERIFIED |
| E23 | Loop interval default 60 s | `internal/constants/timeouts.go:114`; `guard.go:1120-1123` | ✅ VERIFIED |
| E24 | Consumer: rename then consume, stale signals older than `WarmupMaxAge` (45 min) expired, `toManual := !Enabled`, stats, `batch consumer:` log | `guard.go:830-885`, `guard.go:969-1042`; `internal/botguard/config.go:174` | ✅ VERIFIED |
| E25 | `applyBotscanBanSignal`: edge skip, browser-like suppress, never-ban check, set v4/v6, `EnqueueBan(…, "botscan", …)` | `guard.go:1057-1100` | ✅ VERIFIED |
| E26 | Evidence record, `BanCount++`, botguard.log `botscan ban → …`. No event publish | `guard.go:1101-1112` | ✅ VERIFIED |
| E27 | opqueue `EnqueueBan` never-ban backstop | `internal/opqueue/queue.go:723-741`; enforcer pre-check `internal/botguard/enforcer.go:89-97` | ✅ VERIFIED |
| E28 | BotGuard-enabled `applyBatchSignal`: edge skip, suppress, state map, ban TTL = `botscanEffectiveBanTTL`, grey = `GreyTTL`, enforce only on a state change, `LogClassification`, `EventBan` only for ban with `duration` and `source=clock3_batch`. No evidence record | `guard.go:1315-1461`, `guard.go:795-802` | ✅ VERIFIED |
| E29 | State-to-set names `http_bot_ban`/`http_bot_grey`, with a `6` suffix for IPv6. Sets in the ip/ip6 nftban tables | `internal/botguard/types.go:72-96`; `internal/opqueue/nftbackend_wrapper.go:177-182` | ✅ VERIFIED |
| E30 | Disabled-path TTL constants: ban 86400, grey 3600, source `botscan`. Requested duration shown beside it | `guard.go:746-776` | ✅ VERIFIED |
| E31 | opqueue flush every 100 ms. Provenance (source) recorded after a successful add. No `bans.log` writer in opqueue | `internal/constants/timeouts.go:255`; `internal/opqueue/buffer.go:322-380`; `git grep banlog. internal/opqueue` returns no match | ✅ VERIFIED |
| E32 | Daemon edge skip: `BatchSignalsSharedEdgeSkipped++`, botguard.log `botscan ban skipped: …` | `internal/botguard/botscan_shared_edge.go:221-236` | ✅ VERIFIED |
| E33s | `nftban botscan status` loads the scanner's own config (`main.conf` + `.local`) and prints `Enabled:` and `Action Mode:` | `bs.sh:3108-3116`; `cli/lib/nftban/cli/cmd_botscan.sh:870-881` | ✅ VERIFIED |
| E33 | `nftban status` sources `main.conf`, `.local`, then the central overlay. Mode note | `cli/lib/nftban/cli/cmd_status.sh:1595-1620` | ✅ VERIFIED |
| E33a | Event ban stored in `blacklist_manual_*`: detector origin resolves to DetectorEphemeral, which is not replace-managed, so the hash ("manual") set is used | `internal/bansource/bansource.go:132-142,169`; `internal/nftbackend/backend.go:238-249,267-292` | ✅ VERIFIED |
| E34 | Daemon ban-event handler: `backend.Ban` with OriginDetector, `RecordBan`, `metrics.RecordBanWithIP(e.Source…)`, `banlog.LogBanFull` with the subscriber label, escalation check | `cmd/nftband/daemon_init.go:174-288` | ✅ VERIFIED |
| E35 | Health BotScan facts read `main.conf` + `.local`. Mode note. Evidence gives PROVEN/UNPROVEN. Hand-off line. `bans_emitted=` from `runstate.json` | `cli/lib/nftban/core/nftban_health_checks_modules.sh:996-1053,1168-1290` | ✅ VERIFIED |
| E36 | `subscriberBanLabel`: botguard + `clock3_batch` gives `botscan`. `SourceBotScan="botscan"`. `bans.log` line format | `cmd/nftband/ban_label.go:30-58`; `internal/banlog/banlog.go:51-62,191` | ✅ VERIFIED |
| E37 | `nftban botscan check` calls `nftban_botscan_check` without batch mode | `cli/lib/nftban/cli/cmd_botscan.sh:896-910` | ✅ VERIFIED |
| E38 | IPC ban handler logs `bans.log` with log source `botscan` for a `botscan` source | `cmd/nftband/ban_label.go:63-82`; `cmd/nftband/daemon_handlers_ban.go:270-283` | ⚠️ LIKELY (CLI→IPC route for the direct call not traced end to end) |
| E39 | Consumer status JSON fields | `internal/botguard/botscan_truth.go:75-83` | ✅ VERIFIED |
| E40 | Evidence record fields (`ttl_sec`, `requested_ttl_sec`, `set`, `source=botscan`), mode 0600. Called only from `guard.go:1103` and `campaign.go:307` | `internal/botguard/botscan_truth.go:110-150`; `git grep appendBotscanEvidence` | ✅ VERIFIED |
| E41 | `runstate.json` totals (`bans_emitted_total`, `signals_emitted_total`, `shared_edge_skipped_*`) | `cli/lib/nftban/core/nftban_botscan_adaptive.sh:157-200`; `bs.sh:3061-3069` | ✅ VERIFIED |
| E42 | `botscan stats`: mode from `main.conf` only. `Blocked` = `grep BANNED botscan.log` | `cli/lib/nftban/cli/cmd_botscan.sh:252-303` | ✅ VERIFIED |
| E42a | `botscan history` lists only `BANNED` lines | `cli/lib/nftban/cli/cmd_botscan.sh:587-617` | ✅ VERIFIED |
| E43 | Exporter counts `BANNED` lines in `bans.log`. By-source buckets without `botscan`. No BotScan-specific metric | `cli/lib/nftban/exporters/nftban_unified_exporter_collect.sh:475-600,1740-1755`; `git grep -i botscan` in exporters and `internal/metrics` finds only the module loop at `:913` | ✅ VERIFIED |
| E44 | `nftban search` checks `whitelist_*`, `blacklist_manual_*`, `blacklist_*` | `cli/lib/nftban/cli/cmd_search.sh:172-223,710-711` | ✅ VERIFIED |
| E44a | `nftban check` exists. It checks only `whitelist_*` and `blacklist_*`. No match gives `Default policy: DROP` | `cli/lib/nftban/cli/cmd_check.sh:61-118`; `cli/lib/nftban/core/nftban_ip_and_stats.sh:369-406` | ✅ VERIFIED |
| E45 | BotScan subcommand list. No `mode` subcommand | `cli/lib/nftban/cli/cmd_botscan.sh:861-955` | ✅ VERIFIED |
| E46 | `nftban config set` writes `NFTBAN_LOCAL_CONF` = `/etc/nftban/nftban.conf.local` | `cli/lib/nftban/core/nftban_config.sh:53,328-415` | ✅ VERIFIED |

**Not found in v1.238.4**

- A `BOTSCAN_ACTION_MODE` value list enforced in code or schema.
- A CLI command to change the mode.
- A Prometheus metric specific to BotScan.
- An `src_botscan` counter.

Confidence: HIGH for the code paths. MEDIUM for G2, G3, and G6, which are code-derived and not measured on a host.
