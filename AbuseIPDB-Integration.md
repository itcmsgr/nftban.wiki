# AbuseIPDB Integration

> **As of v1.238.4.**

The blacklist feed is available since v1.238.4. On-demand IP lookup and administrator-confirmed
reporting are planned for a later release.

The AbuseIPDB feed downloads the AbuseIPDB **blacklist** (addresses reported as abusive)
with your own AbuseIPDB API key and adds it to NFTBan's threat-feed blocking, like any
other feed. It is **off by default** and needs a key. NFTBan protects your server without it;
this feed is optional.

**Run these commands as root** (as of v1.240.0). `nftban-core` refuses to store or remove the
key for any other user (`storing the API key needs root`); the key file is `root:root 0600`,
so testing the key also needs root; and enabling or disabling the feed writes under
`/etc/nftban` (`0750 root:nftban`), which members of the `nftban` group can read but not write.

**Before you start**
- **Your own key:** create a free or paid account at abuseipdb.com and create an API key in its
  API section. NFTBan does not provide a key.
- **What enabling does:** NFTBan downloads AbuseIPDB's list of reported abusive addresses
  (up to 10,000 on the free plan) and blocks them in this server's firewall, like the other
  feeds. Nothing is sent to AbuseIPDB except the download request with your key.

**Did it work? Two separate checks**
1. *The key works:* `nftban feeds abuseipdb test` shows `key accepted (HTTP 200)`.
2. *The feed is active:* `nftban feeds abuseipdb status` shows a successful download and
   `Enforcement: included in the last successful full sync`.

---

## Quick start: enable the feed

As of v1.238.4. The output below is from real runs (Rocky Linux 9 acceptance and an Ubuntu 24.04
server); your numbers and quotas depend on your AbuseIPDB plan and the list on the day.

**1. Create an API key.** Sign in at abuseipdb.com, open the API section of your account
and create a key. Copy it; you paste it once in step 3.

**2. Turn on the feeds master switch** (skip if `nftban feeds status` already shows
`Master switch ON`):

```
nftban feeds enable
```

**3. Run the setup.** When it asks for the key, paste it and press Enter. **Nothing appears
on screen while you paste: that is normal** (hidden input). The key is never shown or written
to a config file.

```
nftban feeds abuseipdb setup
```

```
API key file: /etc/nftban/abuseipdb.key: absent
Step 1: store the API key
AbuseIPDB API key (input hidden):
API key stored in /etc/nftban/abuseipdb.key (root:root 0600; not shown). Check it with: nftban feeds abuseipdb test
Step 2: test the key
AbuseIPDB key test
  Request: GET https://api.abuseipdb.com/api/v2/check?ipAddress=127.0.0.1&maxAgeInDays=1
  Cost:    one request against the check endpoint's daily limit; the separate blacklist download limit is not used
  Result:  key accepted (HTTP 200)
  Check-endpoint quota: 2999 of 3000 left, resets 2026-11-30 00:00 UTC
  The test downloads nothing: the feed snapshot and its last successful refresh are unchanged.
Step 3: enable
Enable the AbuseIPDB feed now (downloads the list, then a full sync)? [y/N] y
```

Answer `y` to enable. Enabling downloads the list and runs the daemon's full sync.

**4. Check the result.**

```
nftban feeds abuseipdb status
```

```
Last successful refresh: 2026-11-29 09:18 UTC (0s ago)
Last attempt: 2026-11-29 09:18 UTC (0s ago), succeeded
API key: ok
Last download: requested confidence >= 100, limit 10000; received 10000, accepted 10000, rejected 0; score 100-100
Download quota: 9 of 10 left
```

In that run the firewall's IPv4 feed set went from 0 to 9,163 addresses within 20 seconds.
`nftban feeds status` shows the feed as selected and enforced.

**5. Leave the refresh to the timer.** The daily feeds timer refreshes the list.
`nftban feeds abuseipdb update` right after setup prints
`ABUSEIPDB not refreshed: request deferred`: no new request is sent before
`FEED_ABUSEIPDB_MIN_INTERVAL` (6 h) has passed, so your download quota is kept. The list
you already downloaded stays in force.

**To turn it off:** `nftban feeds abuseipdb disable` removes only AbuseIPDB's
addresses; addresses banned for another reason stay. `nftban feeds abuseipdb key remove`
deletes the key file.

**Without a terminal** (automation): the key comes on standard input from a root-only
file, never as an argument:
`nftban feeds abuseipdb key set < /root/abuseipdb.key`, then
`nftban feeds abuseipdb enable`. Commands that ask for confirmation (`setup`, `disable`)
need `--yes` when there is no terminal.


---

## Manage your AbuseIPDB key

As of v1.238.4.

| I want to… | Command | How I know it worked |
|---|---|---|
| Set up AbuseIPDB for the first time | `nftban feeds abuseipdb setup` | The wizard tests the key and asks before enabling the feed. |
| See whether this server has a saved key | `nftban feeds abuseipdb key status` | Shows `ok` when the local key file is present (`absent` when not). The key itself is never shown. |
| Check whether AbuseIPDB accepts my key | `nftban feeds abuseipdb test` | Look for `key accepted (HTTP 200)`. Uses one check request from a separate quota, not a blacklist download. |
| Replace an old key | `nftban feeds abuseipdb key set`, then `nftban feeds abuseipdb test` | Enter the new key at the hidden prompt and confirm the test passes. `key set` replaces the saved key without asking. |
| Pause the feed and keep the key | `nftban feeds abuseipdb disable` | The feed is disabled and its addresses leave the firewall. The key stays saved for later. |
| Stop using the feed and delete its local key | `nftban feeds abuseipdb disable`, then `nftban feeds abuseipdb key remove`, then `nftban feeds abuseipdb key status` | The local key reports `absent`. Revoking the key everywhere is a separate action in your AbuseIPDB account. |

Disable the feed **before** you remove the key. If the key is removed while the feed stays
enabled, the list already downloaded stays in the firewall until it expires
(`FEED_ABUSEIPDB_MAX_AGE`, 72 h), and each refresh until then fails.
---

## What it does

- One request to the AbuseIPDB v2 `blacklist` endpoint per refresh
  (`FEED_ABUSEIPDB_URL="https://api.abuseipdb.com/api/v2/blacklist"`). The daily feeds
  timer refreshes it once a day; `MIN_INTERVAL` stops earlier repeats.
- The request sends your `CONFIDENCE_MINIMUM` and `LIMIT` exactly as configured. What came
  back is reported (received, accepted, rejected, observed score range, provider time);
  NFTBan does not infer your plan from it (`internal/feeds/abuseipdb.go:13-21`).
- The downloaded list is stored as the feed snapshot, and the daemon's next full sync adds
  it to the `blacklist_ipv4` / `blacklist_ipv6` sets, the same as the other feeds.
- Both address families in the answer are accepted. IPv4-mapped IPv6 addresses are
  unmapped; private, non-global and duplicate addresses are rejected and counted
  (`abuseipdb.go:248-257`).

---

## Opt-in

Three things must all be true before anything is blocked:
1. the feeds master switch is on (`NFTBAN_FEEDS_ENABLED`, see
   [Blacklist & Threat Feeds](Blacklist-and-Threat-Intelligence));
2. `FEED_ABUSEIPDB_ENABLED="true"` (ships `"false"`, `install/config/feeds.conf:176`);
3. a valid key is stored.

`nftban feeds abuseipdb setup` walks through all three steps: store the key, test
it, then enable the feed with confirmation (`cli/lib/nftban/cli/cmd_feeds.sh:1165-1184`).

---

## API key handling

| Property | Value | Evidence |
|---|---|---|
| File | `/etc/nftban/abuseipdb.key`, one line | `cmd/nftban-core/cmd_feeds_abuseipdb.go:32-34`; `build/fhs-spec.yaml:1588-1599` |
| Owner and mode | `root:root 0600`; the nftban group cannot read it | `fhs-spec.yaml:1594-1597` |
| How it is stored | `nftban feeds abuseipdb key set` reads the key from standard input, never from the command line | `cmd_feeds_abuseipdb.go:10,42-56` |
| When it is read | only by `nftban-core` (root), which refuses a file that is not a regular root-owned file without group/other access, or that is a symlink | `internal/feeds/credential.go:35-60` |
| How it is sent | only in the `Key` request header; never in the URL, the process arguments, logs or error messages; redirects are not followed | `abuseipdb.go:13-19,304-330` |
| Never in a config file | the key does not belong in `feeds.conf` or any `.local` file | `install/config/feeds.conf:164-165` |

The same "no credential in errors" rule applies to the MaxMind licence key (#1504); see
[Known Limitations › Credential exposure in earlier releases](Known-Limitations-and-Validation-Scope#as-of-v12384-credential-exposure-in-earlier-releases).

---

## Configuration

All keys are in `/etc/nftban/conf.d/feeds.conf`; overrides go to
`/etc/nftban/nftban.conf.local` (`nftban feeds abuseipdb config set` writes there,
`cmd_feeds.sh:1087-1121`).

| Key | Shipped | Reader | Meaning |
|---|---|---|---|
| `FEED_ABUSEIPDB_ENABLED` | `"false"` | feed authority (`internal/feeds/authority.go`) | selection: `"true"` only |
| `FEED_ABUSEIPDB_URL` | blacklist endpoint | `cmd/nftban-core/cmd_feeds.go` (feed definition) | request URL |
| `FEED_ABUSEIPDB_FORMAT` | `"abuseipdb"` | `cmd_feeds.go:1038` | selects the AbuseIPDB parser |
| `FEED_ABUSEIPDB_CONFIDENCE_MINIMUM` | `"100"` | `cmd_feeds.go:1087`; checked 25-100 (`abuseipdb.go:58-63`) | sent as `confidenceMinimum` |
| `FEED_ABUSEIPDB_LIMIT` | `"10000"` | `cmd_feeds.go:1087`; checked 1-500000 | sent as `limit` |
| `FEED_ABUSEIPDB_MIN_INTERVAL` | `"6h"` | `cmd_feeds.go:1080-1083` | no new request sooner than this after the last successful refresh |
| `FEED_ABUSEIPDB_MAX_AGE` | `"72h"` | `internal/feeds/expiry.go`, `authority.go:264` | a snapshot older than this is no longer selected (see Limits); `0` or empty = no expiry |
| `FEED_ABUSEIPDB_CATEGORY`, `_DESCRIPTION` | text | `cmd_feeds.go:1031-1035` | display only |
| `FEED_ABUSEIPDB_INTERVAL`, `_SIZE` | text | shown by `nftban feeds list` | display only; they do not schedule or limit anything |

Whether a lower confidence or a higher limit is allowed depends on your AbuseIPDB plan;
the provider decides, and NFTBan reports what came back.

---

## Commands

All are `nftban feeds abuseipdb <subcommand>` (`cmd_feeds.sh:1154` onwards). Changing
commands need root.

| Command | Effect |
|---|---|
| `setup` | store the key, test it, enable the feed (asks before replacing a key and before enabling) |
| `key set` / `key status` / `key remove` | store from stdin / show `absent`, `ok` or `unsafe: <reason>` (never the key) / delete the key file |
| `test` | one request to the AbuseIPDB **check** endpoint (`ipAddress=127.0.0.1`); uses the check endpoint's daily limit, not the blacklist download limit; downloads nothing (`cmd_feeds_abuseipdb.go:84-131`) |
| `enable` / `disable` | select or deselect the feed; `disable` removes only AbuseIPDB's contribution |
| `update` | refresh this feed now (subject to `MIN_INTERVAL` and the provider's limits) |
| `status` (or no subcommand) | the feed's status block (below) |
| `stats` | JSON summary of the status fields |
| `list` | the stored addresses |
| `logs [--lines N]` | AbuseIPDB lines from `/var/log/nftban/feeds.log` |
| `config` / `config set <KEY> <value>` | effective settings / change `CONFIDENCE_MINIMUM`, `LIMIT`, `MAX_AGE` or `MIN_INTERVAL` |

---

## What the operator can see

`nftban feeds abuseipdb status` (text) and `nftban feeds abuseipdb stats` or
`nftban feeds status --feed abuseipdb --json` (JSON). Code:
`cmd/nftban-core/cmd_feeds_status.go`.

| Question | Text line | JSON field | Code |
|---|---|---|---|
| (a) Is the feed **selected**? | `Enforcement:` "selected by the feed authority; …" or "included in …"; "disabled: not enforced" when not selected | `enabled`, `enforcement` (`enforced` / `not_enforced`), `enforcement_text` | `:91-112`, `:253-308`, `:510` |
| (b) When did the last refresh **succeed**? | `Last successful refresh:` | `last_success_at`, `last_success_age_seconds` | `:96-98`, `:470` |
| (c) Did the last attempt **fail**? | header `ABUSEIPDB — refresh failed: <reason>`; `Last attempt: <time>, FAILED (<n> in a row)` | `last_attempt.ok`, `last_attempt.reason`, `consecutive_failures`, `failing_since` | `:101-103`, `:465-483` |
| (d) Was its contribution **included in the last successful sync**? | `Enforcement: included in the last successful full sync (<time>)`; `Last full sync:` line | `enforcement_text`, `last_full_sync.ok`, `last_full_sync.last_ok_at` | `:275-308`, `:535-537` |

Also shown: `API key:` (`absent` / `ok` / `unsafe: …`), `Provider generated at:`, `Last
download:` (requested confidence and limit; received, accepted, rejected; score range),
`Next permitted request:` and `Next update:`.

As of v1.238.4 all four items are shown.

---

## Limits and quotas

NFTBan does not assume fixed numbers. It shows the limit the provider states for **your
key**, read from the `X-RateLimit-Limit`, `X-RateLimit-Remaining` and `X-RateLimit-Reset`
response headers (`abuseipdb.go:273-287`):
- `Download quota: <remaining> of <limit> left, resets <time> (as of <time>)` in
  `nftban feeds abuseipdb status` (blacklist endpoint, `cmd_feeds_status.go:495-504`);
- `Check-endpoint quota:` in `nftban feeds abuseipdb test` (check endpoint);
- `unknown (the provider did not state it)` when the headers are absent.

When the provider answers HTTP 429, NFTBan does not retry before the later of
`Retry-After` and `X-RateLimit-Reset` (`abuseipdb.go:289-302`); status shows
`Next permitted request`. The answer body is capped at 64 MiB; a larger answer is refused,
not truncated (`abuseipdb.go:47-48`).

**Expiry (`MAX_AGE`).** Past `MAX_AGE` the snapshot is no longer selected. Its addresses
leave the kernel sets at the next **successful full sync**, not at the exact expiry time;
an address also listed by another feed or banned for another reason stays banned. The
snapshot stays on disk (`install/config/feeds.conf:168-171`).

**Plan terms (AbuseIPDB).** The API key is yours, and so is the choice of plan. NFTBan does
not check which plan a key belongs to or how it is used. AbuseIPDB's Terms of Use
([abuseipdb.com/legal](https://www.abuseipdb.com/legal), "last updated 3/15/2023", read
2026-11-16 and again 2026-11-28) say in §7:

> "You may not use Free plans for commercial purposes."

The same section describes Free plans as intended "for non-commercial personal projects".
It requires paid plans for "commercial use or use by multiple user accounts related to a
single user or organization". The terms do not define "commercial purposes". If the servers
you protect belong to a business, confirm with AbuseIPDB which plan applies before you use
a Free key. The terms can change; read the current version.

---

## What it does not do

- **No incident reporting and no IP reputation lookup in v1.238.4.** On-demand IP lookup
  and administrator-confirmed reporting are planned for a later release. No such command exists in
  v1.238.4 (`nftban feeds abuseipdb` prints "Remote lookup and reporting: not available",
  `cmd_feeds.sh:1150,1162`).
- No per-address confidence score in the firewall: the configured minimum filters the
  download; the kernel sets hold addresses only.
- No refresh more often than `MIN_INTERVAL` or the provider allows.

---

## See also

- [Blacklist & Threat Feeds](Blacklist-and-Threat-Intelligence): master switch, feed
  authority, full sync, the other feeds.
- [Configuration Reference](Configuration-Reference): `.conf` and `.local` rules.

---

**Validation:** the privilege of each command was read in the v1.240.0 source; not run on a host for this page. The commands need a real provider key and are not yet verified for v1.240.0.
