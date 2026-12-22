# Blacklist & Threat Intelligence

> Type: Module (composite)
> Domain: IP reputation and policy enforcement (manual, feeds, geographic policy)
> Since: v1.80.x
> Config: multiple (see per-source configuration below)
> Daemon dependency: Source-dependent — manual blacklist enforcement is
> kernel-self-contained; feed and geoban updates require the daemon
> Last verified: Threat Feeds sections and CLI list against v1.237.0 (2026-11-23);
> GeoBan section against v1.237.0 (2026-11-23); Manual Blacklist section v1.218.7

---

## Purpose

> See also: [Glossary](Glossary-and-Vocabulary) | [Health Model](Health-Model) | [Architecture](Architecture-Overview) | [Known Limitations](Known-Limitations-and-Validation-Scope)

Blacklist & Threat Intelligence is a composite module covering three distinct
IP enforcement sources that converge on shared kernel sets:

| Source | Origin | Enforcement path |
|---|---|---|
| **Manual** | Operator `nftban ban` commands + auto-detect (LoginMon, portscan) | Dedicated set + dedicated counter |
| **Feeds** | External threat intelligence (e.g., TOR exit nodes) | Shared set + shared counter |
| **GeoBan** | Country/region blocking policy via GeoIP database | Shared set + shared counter |

Each source has its own lifecycle, freshness model, and configuration. They
share kernel enforcement surfaces but have different evidence models.

---

## Kernel Objects

### Sets

| Set | Type | Shared by | Purpose |
|---|---|---|---|
| `blacklist_ipv4` / `blacklist_ipv6` | interval, timeout, auto-merge | Feeds + GeoBan | CIDR range enforcement |
| `blacklist_manual_ipv4` / `blacklist_manual_ipv6` | hash, timeout | Manual bans + LoginMon + Portscan | Per-IP ban enforcement |

**Critical distinction:** Feeds and GeoBan share `blacklist_ipv4/ipv6`.
Manual bans use a separate `blacklist_manual_ipv4/ipv6`. This means:

- Manual-blacklist-family enforcement is independently provable (separate counter).
  Attribution to operator bans, LoginMon, or portscan is not.
- Feed vs GeoBan enforcement is NOT independently provable (shared counter)

### Evidence hierarchy for this composite module

| Priority | Source | What it proves |
|---|---|---|
| 1 (strongest) | Manual blacklist set + manual counter | Manual-family enforcement (shared across sources) |
| 2 | Feed/GeoBan shared set presence | Data availability (ranges loaded) |
| 3 | Feed/GeoBan shared counter > 0 | Family-level enforcement (non-attributable) |
| 4 (weakest) | Sync logs / GeoIP file freshness | Pipeline provenance (data pipeline state) |

### Counters

| Counter | Shared by | What it proves |
|---|---|---|
| `input_blacklist_drop` | Feeds + GeoBan | Blacklist-family enforcement (not attributable to feeds OR geoban) |
| `input_blacklist_manual_drop` | Manual + LoginMon + Portscan | Manual-blacklist-family enforcement (not attributable to specific source) |

### Set types explained

| Set type | Characteristic | Used by |
|---|---|---|
| **Interval** (auto-merge) | Stores CIDR ranges, kernel merges overlapping ranges | `blacklist_ipv4/ipv6` (feeds + geoban) |
| **Hash** (timeout) | Stores individual IPs with per-entry expiry | `blacklist_manual_ipv4/ipv6` (manual bans) |

Interval sets are efficient for large IP range lists (thousands of CIDRs).
Hash sets are efficient for individual IP lookups with timeout-based expiry.

### File-backed bans and unified replace (as of v1.203.0)

`blacklist.d/*.conf` entries (operator hand-edited bans and persisted
permanent/persistent-offender bans) are routed by entry shape — symmetric for
IPv4 and IPv6:

| `blacklist.d` entry | Routes to | Set type |
|---|---|---|
| Single IP (e.g. `203.0.113.88`) | `blacklist_manual_ipv4` / `blacklist_manual_ipv6` | hash |
| CIDR / range (e.g. `203.0.113.0/24`) | `blacklist_ipv4` / `blacklist_ipv6` | interval |

**Why single IPs go to the hash set (fail-open fix).** Before v1.203.0,
`blacklist.d` single-IP entries were merged into the feed/geoban-owned interval
set, which is then atomically flushed-and-replaced on every feed/geoban load —
so a file-backed ban stopped being enforced once feeds loaded
(`BUG-BLACKLIST-FILE-ENTRY-FAIL-OPEN-ON-FEED-RELOAD`). As of v1.203.0 single IPs
are added to the manual hash sets, which the feed/geoban replace never touches,
so a `blacklist.d` single-IP ban **survives a feed reload**.

**Unified replace (no source clobber).** As of v1.203.0 the interval sets
`blacklist_ipv4/_ipv6` are populated by a single atomic flush-and-replace whose
input is the union of feed CIDRs + geoban CIDRs + `blacklist.d` CIDR/range
entries. Because all interval sources go through one replace, they coexist and
**no source overwrites another** (earlier, sequential per-source replaces could
let a later source wipe an earlier one's ranges). Enforcement counters are
unchanged — no new per-source counters were added (see Shared Counter
Attribution Rules).

> Removal: `nftban unban <ip>` remains the canonical removal path — it clears the
> entry from `blacklist.d/*.conf` and from the live kernel set(s). Deleting a
> single-IP line from `blacklist.d` by hand and re-syncing does not by itself
> remove a live hash-set entry; use `nftban unban`.

---

## Source: Manual Blacklist

### How it works

Operator issues `nftban ban <ip>` or an auto-detect module (LoginMon,
portscan) adds an IP. The daemon writes the IP to `blacklist_manual_ipv4/ipv6`
with a timeout. The kernel drops matching traffic at pipeline Phase 2 (BAN).

### Configuration

Manual blacklist infrastructure is always present in the base schema. There is
no config switch that removes the manual blacklist sets from the firewall design.

### State model

| Set exists | Elements > 0 | Drops > 0 | State |
|---|---|---|---|
| YES | YES | YES | ENFORCING |
| YES | YES | NO | PRIMED (entries loaded, awaiting matching traffic) |
| YES | NO | — | IDLE |
| NO | — | — | DEGRADED (base schema violation) |

### Evidence

`input_blacklist_manual_drop` is the enforcement counter. It proves
manual-blacklist-family enforcement but cannot attribute drops to a specific
source (operator ban vs LoginMon vs portscan).

---

## Source: Threat Feeds

As of v1.237.0.

### How it works

Feed sources are defined in `/etc/nftban/conf.d/feeds.conf` as `FEED_<NAME>_*`
variables. The package defines 14 sources in five categories (`protection`, `ssh`,
`web`, `anonymity`, `email`), for example `SPAMHAUS_DROP`, `TOR_EXITS` and
`BLOCKLISTDE_SSH`. Every source ships disabled. `nftban feeds list` shows the full list.

Two steps put feed data into the kernel:

1. **Download.** `nftban feeds update` runs `nftban-core feeds update`. It downloads
   every feed whose `FEED_<NAME>_ENABLED` is `"true"`, keeps the lines that parse as an
   IPv4/IPv6 address or CIDR, and writes them to `/var/lib/nftban/feeds/<name>.txt`
   (lower-case name). It then loads the files into `blacklist_ipv4/ipv6` through the
   daemon (`nftban-core feeds load`).
2. **Full sync.** The daemon's full sync decides which feed files are enforced: the
   master switch `NFTBAN_FEEDS_ENABLED` must be on and the feed must be enabled. It
   queues those files into the single replace of `blacklist_ipv4/ipv6` (see "File-backed
   bans and unified replace"). Feed entries are capped at 1,000,000 CIDRs per sync, and
   feeds are skipped when the daemon's memory check fails.

The scheduled run is `nftban-core-feeds.timer` → `nftban-core-feeds.service`, which
runs `nftban feeds update` as root:

| Timer setting | Value |
|---|---|
| `OnCalendar` | daily 03:20 |
| `RandomizedDelaySec` | 15 min (fixed per host, `FixedRandomDelay=true`) |
| `OnBootSec` | 15 min after boot |
| `Persistent` | yes (a missed run is made up) |

There is one timer for all feeds. `FEED_<NAME>_INTERVAL` does not change it (see
Configuration).

The full sync logs to the `nftband` journal:

```
[SYNC] Feeds IPv4: N input CIDRs queued for unified replace
[SYNC] Unified blacklist_ipv4 replace: N durable elements (feeds+geoban+blacklist.d), M timed kept
```

"Timed kept" counts timed CIDR elements already in the set (for example detector or
LoginMon CIDR bans). They are carried over with their remaining timeout.

The download step's own output goes to the journal (`SyslogIdentifier=nftban-feeds`)
and is appended to `/var/log/nftban/feeds.log`.

### Configuration

| Key | Read from | Meaning |
|---|---|---|
| `NFTBAN_FEEDS_ENABLED` | see "Where the master switch is read" | **Master switch. Ships `"false"` — feeds are opt-in.** |
| `FEED_<NAME>_URL` | `conf.d/feeds.conf` | Defines a feed source; sources are discovered by scanning for `FEED_*_URL` |
| `FEED_<NAME>_ENABLED` | `conf.d/feeds.conf`, overrides (see below) | Enables that feed. Only the exact value `"true"` enables it. |
| `FEED_<NAME>_CATEGORY`, `FEED_<NAME>_DESCRIPTION` | `conf.d/feeds.conf` | Grouping and text for `nftban feeds list` / `enable-category` |

These shipped keys are **not applied** in v1.237.0. Changing them has no effect on
downloads or enforcement:

| Key | What actually happens |
|---|---|
| `FEEDS_AUTO_UPDATE` | Displayed by `nftban feeds config` only. The timer runs regardless; to stop scheduled updates, disable the timer (`systemctl disable --now nftban-core-feeds.timer`). |
| `FEEDS_UPDATE_INTERVAL` | No reader. The schedule is the daily timer above. |
| `FEED_<NAME>_INTERVAL`, `FEED_<NAME>_SIZE` | Display only (`nftban feeds list`). Every enabled feed is refreshed by the same daily run. |
| `FEEDS_DOWNLOAD_TIMEOUT` | Used only by the shell fallback downloader, which runs when `nftban-core` is not executable. The packaged Go downloader uses a fixed 60-second HTTP timeout. |
| `FEEDS_STORAGE_DIR`, `FEEDS_CACHE_DIR`, `FEEDS_LOG_FILE`, `FEEDS_LOG_LEVEL`, `FEEDS_LOG_DOWNLOADS`, `FEEDS_LOG_PARSING` | No reader. Paths are fixed: `/var/lib/nftban/feeds/`, `/var/log/nftban/feeds.log`. |

All feed configuration lives in the **single file** `/etc/nftban/conf.d/feeds.conf`.
There is no `conf.d/feeds/` directory — nothing creates one and no package ships one.

**Enabling feeds.** A feed is enforced only when the master switch is on **and** the
feed is enabled. Run these as root: they write `/etc/nftban/nftban.conf.local`, and
`/etc/nftban` is `0750 root:nftban` (as of v1.240.0):

```bash
nftban feeds enable                 # master switch on (records the decision, runs a full sync)
nftban feeds enable SPAMHAUS_DROP   # one feed: sets FEED_SPAMHAUS_DROP_ENABLED="true" and downloads it
nftban feeds enable-category ssh    # every feed in a category
nftban feeds select                 # interactive picker
```

`nftban feeds disable` (no name) turns the master switch off. `nftban feeds disable <name>`
turns one feed off, removes its data file and runs a full sync.

**Overrides.** `nftban feeds enable/disable` write to `/etc/nftban/nftban.conf.local`.
Use that file for manual overrides too: it is the one override file every feed reader
honours. Do not use `conf.d/feeds.conf.local`: in v1.237.0 the Go readers (daemon
sync, `nftban-core feeds update`, validator) read it, but the shell listing and
downloader do not, so the two can disagree.

**Switch feeds with the commands, not by editing files.** Use `nftban feeds enable` /
`nftban feeds disable` (no feed name). They write `NFTBAN_FEEDS_ENABLED` to
`/etc/nftban/nftban.conf.local`, which both the CLI and the daemon honour. Do **not**
edit `NFTBAN_FEEDS_ENABLED` by hand in `conf.d/feeds.conf` or `nftban.conf`: in v1.237.0
the CLI reads the switch from `conf.d/feeds.conf` then `nftban.conf.local`, while the
daemon reads it from `nftban.conf` then `nftban.conf.local`, so a hand edit of either
base file is seen by one side only. The master switch accepts `true`, `yes`, `1`, `on`
or `enabled` (case-insensitive); anything else, including an empty value, is false.

### State model

The validator reports the feeds sub-state as `.modules.blacklist.feeds.state`:

| Condition | State |
|---|---|
| No feed has `FEED_<NAME>_ENABLED="true"` | `disabled` |
| At least one enabled feed has a data file modified in the last 7 days | `loaded` |
| Enabled feeds exist, but none has a data file newer than 7 days | `stale` |

These are data-pipeline states, not enforcement states. The validator does not read
the master switch for this sub-state, does not check whether the last download
succeeded, and does not check whether the data reached the kernel set.

**LOADED is NOT ENFORCING.** Whether loaded ranges match any traffic is determined
by the kernel. The shared `input_blacklist_drop` counter proves blacklist-family
enforcement but cannot attribute it to feeds specifically.

### Feed data freshness

Feed files are stored in `/var/lib/nftban/feeds/<name>.txt`. The file mtime is the time
of the last successful download of that feed. The daemon metrics endpoint
(`127.0.0.1:9580/metrics`) exposes, per feed file:

| Metric | Meaning |
|---|---|
| `nftban_feed_last_success_timestamp{feed}` | File mtime (Unix time) |
| `nftban_feed_stale{feed}` | `1` when the file is older than 48 hours, else `0` |

There is no per-feed expiry in v1.237.0: a stale feed file stays enforced until the
feed is disabled or replaced by a newer download.

---

## Source: GeoBan (Geographic Policy)

As of v1.237.0.

### How it works

`nftban geoban ban <CC>` downloads the country's IPv4 range list from `ipdeny.com`
and writes it to `/etc/nftban/geoban.d/50-ban-<CC>.conf`. The daemon's full sync
loads every `50-ban-*.conf` file into `blacklist_ipv4` as part of the single unified
interval replace (with feeds and `blacklist.d` CIDRs), so geoban and feed ranges
coexist. No IPv6 country ranges are loaded in v1.237.0, so IPv6 traffic from a banned
country is not blocked by GeoBan. GeoBan does **not** resolve
countries from the GeoIP `.mmdb` database; that database is used for lookups. See
[GeoIP Database Guide](GeoIP-Database-Guide).

The country lists are re-downloaded weekly by `nftban-geoban-refresh.timer`
(`nftban geoip refresh`, Monday 03:30 + up to 30 min).

### Configuration

| Key | File | Default | Meaning |
|---|---|---|---|
| `GEOBAN_ENABLED` | `conf.d/geoban/main.conf` (`.local` override) | `"true"` | Master enable/disable. With no country banned, GeoBan blocks nothing. |
| `GEOBAN_DEFAULT_POLICY` | `conf.d/geoban/main.conf` | `"allow"` | Displayed only; there is no allow-only-listed-countries mode. |

Countries are selected with `nftban geoban ban|unban <CC>`; the selection is the set of
files in `/etc/nftban/geoban.d/`. `nftban geoban whitelist <CC>` writes
`40-whitelist-<CC>.conf`, which the firewall sync does not load in v1.237.0 (see
[GeoIP Database Guide › Limitations](GeoIP-Database-Guide#limitations)). An
v1.238.4 change turns this into a GeoBan-only exception; see
[GeoIP Database Guide › As of v1.238.4](GeoIP-Database-Guide#as-of-v12384).

### State model

The validator reports `.modules.blacklist.geoban.state`:

| Config | GeoIP database file `dbip-country-lite.mmdb` | State |
|---|---|---|
| ENABLED | Present, non-empty, newer than 45 days | `loaded` |
| ENABLED | Missing or empty | `stale` (finding VAL-GEOBAN-001) |
| ENABLED | Older than 45 days | `stale` (finding VAL-GEOBAN-001) |
| DISABLED | — | `disabled` |

This state is derived from the DB-IP lookup database, not from the country lists GeoBan
actually loads. A host using MaxMind only, or one whose country lists failed to
download, is not reported correctly. Check the kernel set and the sync log instead
(Verification below).

---

## Shared Counter Attribution Rules

This is the most important evidence constraint for the blacklist module.

### What the validator CAN claim

| Claim | Counter | Valid? |
|---|---|---|
| "Blacklist-family enforcement is happening" | `input_blacklist_drop` > 0 | YES |
| "Manual-blacklist-family enforcement is happening" | `input_blacklist_manual_drop` > 0 | YES |

### What the validator MUST NOT claim

| Claim | Why invalid |
|---|---|
| "Feed enforcement is happening" | `input_blacklist_drop` is shared with GeoBan — cannot attribute |
| "GeoBan enforcement is happening" | Same shared counter — cannot attribute |
| "LoginMon enforcement is happening" (from counter alone) | `input_blacklist_manual_drop` is shared with operator bans + portscan |

Per-source attribution requires daemon-side provenance: ban log `CLASS` field
(BLC-1/BLC-2 from v1.80.x) or journal `source=` metadata.

---

## CLI Commands

```bash
nftban ban <ip> [--timeout SECONDS]   # Add manual ban (no --timeout = permanent)
nftban unban <ip>            # Remove manual ban
nftban blacklist list        # List manual blacklist entries
nftban feeds list            # All configured feeds, enabled state, entries in the local file
nftban feeds status          # Enabled feeds, entries and file time (--json available)
nftban feeds enable [<feed>] # No name: master switch on; with a name: one feed
nftban feeds disable [<feed>]   # No name: master switch off; with a name: one feed
nftban feeds enable-category <category>
nftban feeds select          # Interactive picker
nftban feeds update          # Download every enabled feed, then load (see Limitations)
nftban feeds config          # Show config file paths and display settings
nftban feeds stats           # Feed counts and total entries
nftban feeds test            # Test connectivity and parsing
nftban geoban status         # Show GeoBan state
nftban geoban refresh        # Re-download the lists of banned countries
nftban geoip status          # Show GeoIP database state
```

---

## Verification (MANDATORY)

```bash
# Check manual blacklist set (structural)
nft list set ip nftban blacklist_manual_ipv4
# Elements > 0 = PRIMED or ENFORCING (depends on counter)
# Elements = 0 = IDLE

# Check manual blacklist counter (enforcement)
nft list counter ip nftban input_blacklist_manual_drop
# Counter > 0 = manual-blacklist-family ENFORCING
# Counter = 0 = NEUTRAL

# Check feed/geoban shared set
nft list set ip nftban blacklist_ipv4
# Shows interval set with CIDR ranges from feeds + geoban
# Element count = combined feeds + geoban ranges (not separable)

# Check feed/geoban shared counter
nft list counter ip nftban input_blacklist_drop
# Counter > 0 = blacklist-family ENFORCING (not attributable)
# Counter = 0 = NEUTRAL

# Check feed sync status (log text as of v1.237.0)
journalctl -u nftband | grep -E "SYNC.*(Feeds|Geoban|Unified|feed authority)" | tail -5
# Expected: "[SYNC] Feeds IPv4: N input CIDRs queued for unified replace"
#           "[SYNC] Unified blacklist_ipv4 replace: N durable elements (feeds+geoban+blacklist.d), M timed kept"

# Check the last scheduled feed download
systemctl list-timers nftban-core-feeds.timer
journalctl -t nftban-feeds --since "2 days ago" | tail -20
ls -la /var/lib/nftban/feeds/

# Check GeoBan country lists and the lookup database
ls -la /etc/nftban/geoban.d/                       # 50-ban-<CC>.conf per banned country
journalctl -u nftband | grep -E "SYNC.*Geoban" | tail -2
ls -la /var/lib/nftban/geoip/dbip-country-lite.mmdb   # drives the validator geoban state

# Check module states via validator
nftban validate --json | jq '.modules.blacklist'
# Shows blacklist-related state as exposed by the current validator schema
# Confirm manual/feeds/geoban sub-state fields against live output
```

---

## Failure Modes

### DEGRADED: Manual blacklist set missing

**Symptom:** Validator reports blacklist manual state as degraded.
**Cause:** Base schema violation — the manual blacklist set should always exist.
**Fix:** `nftban firewall rebuild`

### Feed download failure

**Symptom:** `journalctl -t nftban-feeds` or `/var/log/nftban/feeds.log` shows
`❌ Error:` for a feed. After 7 days with no successful download of any enabled feed,
the validator reports the feeds sub-state as `stale`; `nftban_feed_stale{feed}` turns
`1` after 48 hours.
**Cause:** Network issue, upstream feed unavailable, or an upstream format the parser
does not accept (`no valid IPs found in feed`).
**Fix:** check connectivity to the feed URL, then run `nftban feeds update` as root. In
v1.237.0 the command exits 0 even when a download failed, so read its output.
The last good data file stays in place and stays enforced.

### Feeds enabled but nothing in the kernel set

**Symptom:** `nftban feeds list` shows enabled feeds with entries, but
`nft list set ip nftban blacklist_ipv4` has no feed ranges.
**Cause:** the master switch is off for the daemon (see "Where the master switch is
read"), or the daemon has not yet run a full sync with the new value.
**Fix:** as root, `nftban feeds enable` (no name), then check the set again. See
Limitations for the daemon's handling of the master switch.

### STALE: GeoIP database missing or outdated

**Symptom:** Finding VAL-GEOBAN-001. GeoBan state = `stale`.
**Cause:** `dbip-country-lite.mmdb` missing, empty, or older than 45 days.
**Fix:** as root, `nftban geoip update`. (The finding's remediation text names
`nftban geoban sync`, which is not a command in v1.237.0.) Country lists are
refreshed separately with `nftban geoban refresh`, also as root.

### Zero counter after feed load

**Symptom:** `input_blacklist_drop` = 0 although feed ranges are loaded in `blacklist_ipv4`.
**Meaning:** NEUTRAL — no inbound traffic matched any feed range. This is
valid on hosts that don't receive traffic from blacklisted sources. It does
NOT mean feeds are broken.

### Counter reset after rebuild

All counters reset to 0 after `nftban firewall rebuild`. Zero counters
immediately after rebuild = NEUTRAL (expected). Feed data is reloaded into
the set as part of the rebuild process.

---

## Limitations

- **Shared set for feeds + geoban (+ `blacklist.d` CIDRs).** `blacklist_ipv4/ipv6`
  contains ranges from all interval sources. As of v1.203.0 they are written by a
  single unified replace, so sources coexist (no clobber), but the kernel set alone
  cannot determine whether a given entry came from feeds, geoban, or `blacklist.d`.
  Daemon sync logs provide provenance.
- **Shared counter for feeds + geoban.** `input_blacklist_drop` cannot attribute
  enforcement to feeds or geoban individually.
- **Shared counter for manual sources.** `input_blacklist_manual_drop` cannot
  attribute enforcement to LoginMon, portscan, or operator bans individually.
- **Feed data is not versioned.** No mechanism to detect whether a feed upstream
  changed its content between syncs. Freshness is tracked by file mtime only.
- **Interval set auto-merge.** The kernel merges overlapping CIDR ranges for
  efficiency. This means the element count in `blacklist_ipv4` may differ from
  the number of input CIDRs reported by the sync log. This is correct kernel
  behavior, not a data loss issue.
- **GeoBan depends on an external download.** Country lists come from ipdeny.com
  (IPv4 only). If the refresh fails, the last downloaded lists stay in
  `/etc/nftban/geoban.d/` and stay enforced.
- **CLI feed counts are file counts.** `nftban feeds list`, `status` and `stats` count
  lines in `/var/lib/nftban/feeds/*.txt`. They do not read the kernel set. Use
  `nft list set ip nftban blacklist_ipv4` to see what is loaded.

### Known issues in v1.237.0 (feeds)

- **`nftban feeds update <feed>` refreshes every enabled feed.** The feed name is not
  passed to the downloader.
- **The download step does not check the master switch.** With
  `NFTBAN_FEEDS_ENABLED` off, enabled feeds are still downloaded, and the load step
  after the download adds every data file in `/var/lib/nftban/feeds/` to
  `blacklist_ipv4/ipv6`. The next daemon full sync applies the master switch and
  per-feed switches again.
- **`nftban feeds update` exits 0 when a download or the load failed.** Read the
  command output or `/var/log/nftban/feeds.log`.
- **The shell feed reader ignores `conf.d/feeds.conf.local`.** Use
  `nftban.conf.local` (see Overrides).
- **The daemon may keep the master-switch value it read at start.** The daemon
  loads `nftban.conf` once per process, and the full sync uses that value. After
  changing the master switch, verify the kernel set with
  `nft list set ip nftban blacklist_ipv4` rather than relying on CLI output; if the
  set does not follow, `systemctl restart nftband` (allowed for the `nftban` group by
  the packaged polkit rule, as of v1.240.0).
- **The CLI and the daemon read the master switch from different base files** (see
  "Switch feeds with the commands").

### As of v1.238.4

The following changes are in v1.238.4.

- NFTBan v1.238.4 adds the optional AbuseIPDB blacklist feed. Manual incident reporting and IP
  reputation lookup are planned for v1.239. Commands and setup: `nftban feeds abuseipdb`, see
  [AbuseIPDB Integration](AbuseIPDB-Integration).
- Opt-in per-feed expiry (`FEED_<NAME>_MAX_AGE`).
- `nftban feeds status` and `nftban feeds list` show the last and next update per feed.
- One downloader for every path; nothing is downloaded while the master switch is
  off; `nftban feeds update <feed>` refreshes only that feed; every update ends with
  the daemon full sync; the update exits non-zero when a download or the sync fails;
  the shell reader honours `conf.d/feeds.conf.local`.

Also merged for v1.238.4 (#1499):
- The daemon reads the master switch at each sync, so `nftban feeds enable/disable`
  takes effect without a daemon restart. An unreadable configuration refuses the sync
  and keeps the current protection.
- One effective-config contract: `NFTBAN_FEEDS_ENABLED` is read only from `nftban.conf`,
  then `nftban.conf.local`, by both the CLI and the daemon; the line in
  `conf.d/feeds.conf` is no longer a master-switch source.
- `/var/lib/nftban/feeds/` becomes setgid (`2750`) so the `full-sync.status` record is
  written.

Also merged for v1.238.4 (#1509, via #1524):
- `nftban feeds status`, `nftban feeds list`, `nftban feeds --help` and their JSON output
  show the master switch (with the file it comes from), the feed selection and kernel
  enforcement as separate facts.
- `nftban feeds enable|disable` reads the saved value back ("Selection saved") and
  reports "Applied" only after a full sync completed; otherwise it reports that the
  configuration was saved but enforcement has not converged.

---

**Validation:** the privilege of the feed, geoip and geoban commands was read in the v1.240.0 source; not run on a host for this page. Results on a host, IPv4 and IPv6: not yet verified for v1.240.0.
