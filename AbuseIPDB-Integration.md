# AbuseIPDB Integration

> **Unreleased (v1.238.3).** Not part of any released version. Described from main
> `235af0fe` (2026-11-25); the AbuseIPDB status code it describes is unchanged on main
> `ef50802e` (2026-11-26).

NFTBan v1.238.3 adds the optional AbuseIPDB blacklist feed. IP reputation lookup and manual
reporting are follow-up work under design review for v1.239.

The AbuseIPDB feed downloads the AbuseIPDB **blacklist** (addresses reported as abusive)
with your own AbuseIPDB API key and adds it to NFTBan's threat-feed blocking, like any
other feed. It is **off by default** and needs a key.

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

`sudo nftban feeds abuseipdb setup` walks through all three steps: store the key, test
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
[Known Limitations › Credential exposure in earlier releases](Known-Limitations-and-Validation-Scope#unreleased-v12383-credential-exposure-in-earlier-releases).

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

All four items are visible at main `235af0fe`. The pending #1509 change (G1) rewords these
outputs; the table is re-checked on the final release commit.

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

- **No incident reporting and no IP reputation lookup in v1.238.3.** IP reputation
  lookup and manual reporting are follow-up work under design review for v1.239. No such command exists in
  v1.238.3 (`nftban feeds abuseipdb` prints "Remote lookup and reporting: not available",
  `cmd_feeds.sh:1150,1162`).
- No per-address confidence score in the firewall: the configured minimum filters the
  download; the kernel sets hold addresses only.
- No refresh more often than `MIN_INTERVAL` or the provider allows.

---

## See also

- [Blacklist & Threat Feeds](Blacklist-and-Threat-Intelligence): master switch, feed
  authority, full sync, the other feeds.
- [Configuration Reference](Configuration-Reference): `.conf` and `.local` rules.
