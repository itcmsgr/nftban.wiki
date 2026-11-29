# BotGuard (HTTP L7 Protection)

> Type: Module
> Layer: L2 — HTTP bot behavior (L7 classification, L3/L4 enforcement)
> Since: v1.80.x · Last verified: configuration, CLI and examples against v1.237.0 (2026-11-23); scoring internals v1.218.7
> Config: `conf.d/botguard/main.conf` (`.local` override)
> Daemon dependency: YES — daemon required for scoring and set population

---

## Purpose

> See also: [Glossary](Glossary-and-Vocabulary) | [Health Model](Health-Model) | [Architecture](Architecture-Overview) | [Known Limitations](Known-Limitations-and-Validation-Scope)

BotGuard is the HTTP-focused protection module that classifies and reacts to
suspicious bot-like behavior. It uses a kernel helper chain enforcing decisions
based on six classification sets, with daemon-side scoring logic. The kernel chain enforces
decisions (allow, throttle, ban, emergency drop) based on set membership.
The daemon watches HTTP traffic patterns, scores source IPs, and populates
the classification sets.

BotGuard handles burst and concurrency behavior only. For access-log
endpoint-volume floods — such as repeated `POST /xmlrpc.php` or `POST /wp-login.php`
answered with `200` — see [BotScan](BotScan#endpoint-flood-protection-xml-rpc--wp-login).

---

## How It Works

BotGuard operates across two layers:

### Kernel layer (enforcement)

The `http_bot_guard` helper chain is jumped to from the input chain for TCP
ports 80 and 443. It checks source IPs against six classification sets and
applies the corresponding verdict:

```
TCP dport {80, 443} → jump http_bot_guard
    │
    ├── IP in http_bot_allow     → ACCEPT (verified crawler)
    ├── IP in http_bot_ban       → DROP (denied bot)
    ├── IP in http_bot_emergency → DROP (emergency block)
    ├── IP in http_bot_grey      → throttle (5/sec burst 10)
    │   ├── within limit → ACCEPT
    │   └── exceeded     → DROP
    ├── IP in http_bot_pending   → throttle (15/sec burst 30)
    │   ├── within limit → ACCEPT
    │   └── exceeded     → DROP
    └── new connection > 30/sec  → mark as SUSPECT (add to suspect set)
        return to input chain
```

### Daemon layer (classification)

The Go daemon (`nftband`) runs the BotGuard module which:

1. Monitors HTTP connection patterns via kernel set population
2. Scores source IPs based on request rate, user-agent, behavior signals
3. Moves IPs between classification sets based on score thresholds:
   - High rate, unknown → SUSPECT (kernel auto-marks via meter)
   - Suspect + verification failed → PENDING → GREY → BAN
   - Suspect + verification passed → ALLOW
   - Emergency conditions → EMERGENCY

**The daemon is the writer. The kernel is the enforcer.** If the daemon stops,
existing set entries (with kernel-managed timeouts) continue enforcing, but
no new classifications or promotions occur.

---

## Kernel Objects

### Chain (1 per family, required when ENABLED)

| Chain | Rules (typical) | Purpose |
|---|---|---|
| `http_bot_guard` | 8 | Classification enforcement for HTTP traffic |

The chain must have > 0 rules. A chain with 0 rules is DEGRADED (B80-3).

### Jump rule (required when ENABLED)

```
tcp dport { 80, 443 } jump http_bot_guard
```

This jump must be present in the input chain and must be reachable (not
shadowed by a broad accept before it).

### Classification sets (6 per family, required when ENABLED)

| Set | Type | Timeout | Purpose | Evidence class |
|---|---|---|---|---|
| `http_bot_suspect` | hash, timeout | 5m | IPs under initial observation | OBSERVATIONAL |
| `http_bot_pending` | hash, timeout | varies | IPs awaiting verification | OBSERVATIONAL |
| `http_bot_allow` | hash, timeout | varies | Verified non-bots (crawlers, legit) | OBSERVATIONAL |
| `http_bot_grey` | hash, timeout | varies | Throttled IPs (suspicious but not banned) | ENFORCEMENT |
| `http_bot_ban` | hash, timeout | varies | Banned bots | ENFORCEMENT |
| `http_bot_emergency` | hash, timeout | varies | Emergency blocks (severe abuse) | ENFORCEMENT |

IPv6 variants use `6` suffix: `http_bot_suspect6`, `http_bot_pending6`, etc.

**Total required objects when ENABLED:** 6 sets + 1 chain + 1 jump rule per
family = 16 objects for dual-family.

### No dedicated named counters

BotGuard does not have dedicated named counters in the nftables schema.
The chain uses inline counters referencing `total_input_drop` for drop
verdicts, but there is no `botguard_drop` named counter.

Effective state is derived exclusively from set population (kernel-resident data),
not counter values:

| Evidence type | Source | What it proves |
|---|---|---|
| Enforcement sets populated (ban, grey, emergency) | Kernel set query | BotGuard is ENFORCING |
| Observation sets populated (suspect, pending) | Kernel set query | BotGuard is OBSERVING |
| All sets empty | Kernel set query | NEUTRAL (valid IDLE — no bot traffic) |

---

## Configuration

| Key | File | Default | Meaning |
|---|---|---|---|
| `HTTP_BOTGUARD_ENABLED` | `conf.d/botguard/main.conf` | `"false"` | Master enable/disable |

As of v1.237.0 the daemon reads, in order (last value wins): built-in defaults →
`conf.d/botguard/main.conf` → `conf.d/botguard/main.conf.local` →
`/etc/nftban/nftban.conf.local`. Put changes in a `.local` file.

Other shipped defaults in `main.conf` include `HTTP_BOT_TRIP_CONN="200"`,
`HTTP_BOT_CLEAR_CONN="150"`, `HTTP_BOT_EMERGENCY_CONN="500"`,
`HTTP_BOT_SUSPECT_RATE="30/second"`, `HTTP_BOT_SUSPECT_BURST="60"`, and the set TTLs
`HTTP_BOT_{ALLOW,BAN,GREY,EMERGENCY,PENDING}_TTL`. `HTTP_BOT_SUSPECT_METER` is shipped
but not read. Crawler lists: `conf.d/botguard/allowed_crawlers.conf`,
`conf.d/botguard/denied_crawlers.conf`.

---

## State Model (v1.81)

This module follows the 4-axis model:

- **Config:** ENABLED / DISABLED
- **Structural:** PRESENT / MISSING (6 sets + chain + jump exist per active family)
- **Runtime:** RUNNING / STOPPED / ERROR (daemon required for module operation)
- **Effective:** ENFORCING / OBSERVING / IDLE (from set population evidence)

### Set precedence (chain rule order)

```
emergency > ban > grey > pending > suspect > allow
```

The chain checks sets in this order. A match in an earlier set takes
precedence — an IP in both `ban` and `allow` is dropped (ban checked first).

### Effective state derivation

| Set population | Effective state |
|---|---|
| Ban, grey, or emergency set > 0 elements | ENFORCING |
| Suspect or pending set > 0 elements (enforcement sets empty) | OBSERVING |
| All 6 sets empty | IDLE (NEUTRAL — no bot traffic, valid per BUG-3 lesson) |

**BUG-3 context (v1.79.1):** Empty sets were previously misinterpreted as
"module broken." This was fixed — empty sets with BotGuard ENABLED and low
HTTP traffic = correct IDLE behavior.

### Truth table

| Config | Structural | Runtime | Effective | System Contribution |
|---|---|---|---|---|
| DISABLED | — | — | — | skip |
| ENABLED | PRESENT | RUNNING | ENFORCING | PROTECTED |
| ENABLED | PRESENT | RUNNING | OBSERVING | PROTECTED |
| ENABLED | PRESENT | RUNNING | IDLE | IDLE |
| ENABLED | PRESENT | STOPPED | — | DEGRADED (daemon required) |
| ENABLED | MISSING | — | — | DEGRADED (structural failure) |

### Daemon stopped behavior

When `nftband` stops:
- Existing set entries **continue enforcing** (kernel-managed timeouts)
- Banned IPs remain banned until timeout expires
- Throttled IPs remain throttled
- **No new classifications** — kernel rate tracking continues, but set
  population (suspect, pending, etc.) requires the daemon. No scoring
  or promotion occurs.
- System is DEGRADED, not DOWN — kernel enforcement persists

### Daemon restart behavior

After daemon restart, BotGuard sets may be temporarily empty until the module
re-registers and scoring resumes. This is a transient IDLE state if it resolves
within one scoring cycle. Persistent empty sets on a high-traffic HTTP host
after daemon restart indicate a problem (module not registered, scoring failure).

---

## CLI Commands

```bash
nftban botguard status       # Show module state and set populations
nftban botguard enable       # Enable BotGuard
nftban botguard disable      # Disable BotGuard
nftban botguard config       # Show configuration
nftban botguard stats        # Statistics
nftban botguard list         # List set contents
nftban botguard verify       # Verify kernel objects
nftban botguard test         # Test the rules
```

---

## Verification (MANDATORY)

IPv4 (`ip nftban` table):

```bash
# Check if chain exists (structural)
nft list chain ip nftban http_bot_guard
# Expected: chain with 8 rules (allow/ban/emergency/grey/pending/suspect)
# Empty chain = DEGRADED

# Check jump rule in input chain
nft list chain ip nftban input | grep "bot_guard"
# Expected: a rule containing "jump http_bot_guard"

# Check all 6 sets exist (structural)
for s in http_bot_suspect http_bot_pending http_bot_allow \
         http_bot_grey http_bot_ban http_bot_emergency; do
    nft list set ip nftban $s >/dev/null 2>&1 && echo "$s: PRESENT" || echo "$s: MISSING"
done
# All 6 must be PRESENT when ENABLED

# Check set population (effective state evidence)
nft -j list set ip nftban http_bot_ban | jq '.nftables[].set.elem | length'
# > 0 = addresses are listed. 0 or missing = check other enforcement sets

# Check module state via validator
nftban validate --json | jq '.modules.botguard'
# Expected when idle: {"config":"enabled","structural":"present","runtime":"RUNNING","effective":"idle"}
# Expected when enforcing: effective:"enforcing"

# Check daemon is running (runtime axis)
systemctl is-active nftband
# Expected: "active"
```

IPv6 (`ip6 nftban` table). The chain has the same name; the sets carry a `6` suffix:

```bash
nft list chain ip6 nftban http_bot_guard
nft list chain ip6 nftban input | grep "bot_guard"
# Expected: a rule containing "jump http_bot_guard"

for s in http_bot_suspect6 http_bot_pending6 http_bot_allow6 \
         http_bot_grey6 http_bot_ban6 http_bot_emergency6; do
    nft list set ip6 nftban $s >/dev/null 2>&1 && echo "$s: PRESENT" || echo "$s: MISSING"
done

nft -j list set ip6 nftban http_bot_ban6 | jq '.nftables[].set.elem | length'
```

Reading the results: a populated ban set shows that an address is listed. It does not
show that traffic from that address reached the rule. A nonzero counter on the matching
ban rule in `nft list chain ... http_bot_guard`, or an observed drop verdict, shows that
traffic actually reached the rule.

---

## Failure Modes

### DEGRADED: ENABLED but sets or chain missing

**Symptom:** Validator reports `structural: "missing"` for BotGuard.
**Cause:** Module enabled but kernel objects not loaded (failed enable, or
objects lost after rebuild without BotGuard enabled — the BOTGUARD-REBUILD-UX
bug fixed in v1.79.4).
**Fix:** `nftban botguard enable` or `nftban firewall rebuild`. As of v1.237.0
`botguard enable` also writes `HTTP_BOTGUARD_ENABLED=true`; use it when you want the
module on.

**Unreleased (v1.238.4, #1513 via #1525):** `nftban botguard apply` re-applies the rules without changing the operator's
setting; the firewall rebuild uses it instead of `botguard enable`.

### DEGRADED after a reboot on EL9/EL10 with SELinux enforcing

**Symptom (v1.237.0 and earlier):** after a reboot, BotGuard is enabled but the
`http_bot_guard` chain is missing and health shows DEGRADED until a manual
`nftban botguard apply`.
**Cause:** the daemon's start-up apply runs an nft probe that wrote its capture files to
`/tmp`. `nftband.service` runs with a private `/tmp`, and under the shipped SELinux policy
the daemon may not create files there, so the probe failed.

**Unreleased (v1.238.4, #1529 and #1533).** The probe no longer writes capture files.
It reads nft's output, error text and exit status through a pipe
(`_nftban_capture3` in `lib/nft_probe.sh`), so no directory, file or SELinux label is
involved and no SELinux policy change is needed. The PortScan and DDoS observe checks
and the DDoS Suricata block-rule listing capture the same way. A capture failure is
reported as "cannot read", never as "absent".

The PortScan journal batch, written only by the daemon, is the one remaining capture
file. It goes to the root-only runtime directory `/run/nftban-writers` (listed in the
unit's `ReadWritePaths`). If that directory is missing or unusable, the file goes to
`$TMPDIR` or `/tmp`; when this happens as root, a `nftban: WARN capture dir fallback`
line is printed on stderr (for the daemon, its journal).

History: the unpublished v1.238.1 candidate wrote the probe captures to
`/run/nftban-writers` (#1529). On EL9/EL10 Enforcing, `nftban-boot-content.service`
could not use files there, so its probe lost nft's listing and the durable bans and
whitelist were loaded only later, by the daemon. #1533 removed the capture files
for this reason. Package acceptance of v1.238.4 on EL9/EL10 is pending.

Check after the next reboot:

```bash
nftban botguard status
nft list chain ip nftban http_bot_guard
ls -ld /run/nftban-writers                              # expected: root root, mode 0700
journalctl -u nftband -b | grep 'capture dir fallback'  # expected: no output
```

### DEGRADED: ENABLED + PRESENT but daemon STOPPED

**Symptom:** Validator reports `runtime: "stopped"`.
**Cause:** nftband daemon not running.
**Impact:** Existing kernel bans persist. No new classifications possible.
**Fix:** `systemctl start nftband`

### All sets empty on a high-traffic HTTP host

**Symptom:** BotGuard ENABLED + RUNNING but all 6 sets show 0 elements on a
host with significant HTTP traffic.
**Possible causes:**
- BotGuard module not registered in daemon (check journal for `module_start: botguard`)
- Scoring thresholds too high (no IP exceeds the 30/sec suspect marking rate)
- Jump rule shadowed by an earlier accept for ports 80/443

**Diagnosis:**
```bash
# Check module registration
journalctl -u nftband | grep -i botguard | tail -5

# Check if HTTP traffic reaches BotGuard chain
# (no direct counter — observe anchor_detect and SYN meter)
nft list counter ip nftban anchor_detect
```

### Sets present but module DISABLED

When `HTTP_BOTGUARD_ENABLED="false"` but BotGuard chain and sets still exist
in kernel, this is a valid residual state (same pattern as DDoS/Portscan).
The chain continues processing HTTP traffic based on existing set entries
until they expire. Not DEGRADED.

---

## Limitations

- **State changes also publish a ban event (v1.237.0, from code reading).** BotGuard
  publishes a ban event when an address changes state, not only for a ban decision, and
  that event carries no duration, so the daemon adds a 1-hour blacklist ban. For the
  grey (throttle) state this was measured with BotScan signals (see
  [BotScan › Known issues](BotScan#known-issues-v12370)); for other states it is not
  verified at run time. Unreleased (v1.238.4, #1520 via #1526): the event is published
  only for a ban decision.
- **IPv6 grey/ban entries did not reach the IPv6 sets (v1.237.0 and earlier).** The
  daemon chose the table from the set name, so `http_bot_grey6` and `http_bot_ban6`
  were looked up in `table ip nftban`; when the set was missing there, the daemon
  created an IPv4-typed copy, the write failed ("is not IPv4"), and the `ip6` set used
  by the firewall rule did not receive the address. This applies to BotGuard decisions
  and to BotScan signals applied through BotGuard. Unreleased (v1.238.4, #1530): the
  table comes from the address family of each entry, and this write path never creates
  a set (`internal/opqueue/nftbackend_wrapper.go`). Hosts that ran an earlier version
  may still have stray IPv4-typed `http_bot_grey6` / `http_bot_ban6` sets in
  `table ip nftban`; no rule uses them and v1.238.4 does not write to them. Check:

  ```bash
  nft list set ip6 nftban http_bot_grey6     # IPv6 throttle entries
  nft list set ip6 nftban http_bot_ban6      # IPv6 ban entries
  nft list sets ip | grep -E 'http_bot_(grey|ban)6'   # stray copies in table ip, if any
  ```
- **No dedicated named counter.** BotGuard enforcement evidence comes from set
  population, not from a `botguard_drop` counter. The chain uses inline
  counters referencing `total_input_drop` which is a shared aggregate —
  it cannot attribute drops to BotGuard specifically.
- **Set population requires per-set query.** The validator runs `nft -j list set`
  per enforcement-critical set. This is one exec per set (up to 6 calls).
  The main `nft -j list ruleset` does not include set elements.
- **Daemon required for classification.** Without `nftband`, the kernel-side
  rate tracking continues, but adding IPs to classification sets requires
  the daemon. No scoring, verification, or promotion occurs.
- **Jump placement sensitivity.** The BotGuard jump (`tcp dport {80,443} jump
  http_bot_guard`) must be reachable in the input chain. If a broad accept
  rule for TCP 80/443 appears before the jump, BotGuard never sees HTTP
  traffic (shadowed). The validator checks jump presence but full shadowing
  analysis is best-effort.
- **Timeout-based set expiry.** All classification sets use kernel-managed
  timeouts. A banned IP is released when its timeout expires, regardless of
  whether the daemon believes it should remain banned. The daemon must
  re-evaluate and re-ban if the IP returns.
