# Wiki reconciliation ledger (v1.238 docs alignment, batch 1)

Internal working record for the owner and the lead. Not a wiki page; remove it before
the wiki branch is published.

- Source version for every public statement: **v1.237.0** (tag `v1.237.0`, commit
  `eee9a2e9a29c7fed0572908102434e9295adaad6`; `VERSION` 1.237.0, `VERSION_DATE` 2026-11-16).
- Code was read with `git show v1.237.0:<path>` / `git grep ... v1.237.0` in
  `/home/gituser/github/nftban-v1238`. Line numbers below are at the tag unless marked
  `main`.
- Wiki base: `origin/master` `b9698b8` (2026-09-01). Branch `v1238-docs-reconcile`.
- Inputs: `NFTBAN_ROADMAP/v1238_release/docs_alignment/` (INVENTORY.md, PROPOSED_REPO_WIKI_CHANGES.md,
  CANONICAL_LOCATIONS.md, STATUS.md, GITHUB_ISSUES.md) and
  `CONFIG_DEAD_KEYS_AUDIT_2026_11_21.md` (subject main `35d2ac46`; re-checked at the tag
  where used).
- v1.238 content appears only in sections titled "Unreleased (v1.238, not yet published)".

---

## Module 1: Feeds / threat feeds

### Blacklist-and-Threat-Intelligence.md

| # | Before | After | Evidence at v1.237.0 |
|---|---|---|---|
| F1 | Stamp "Last verified: v1.218.7" | Feeds sections + CLI list verified v1.237.0; Manual/GeoBan sections still v1.218.7 | this pass |
| F2 | "The daemon periodically syncs feed data" | Two steps: timer runs `nftban feeds update` → `nftban-core feeds update` (download + additive load); daemon full sync applies the feed authority and the unified replace | `install/systemd/nftban-core-feeds.service` ExecStart; `cmd/nftban-core/cmd_feeds.go:710-800` (update), `:360-529` (load via `LoadCIDRs`); `cmd/nftband/daemon_handlers_sync.go:344-367` (`feeds.Evaluate`, `LoadEnforcedFeeds`) |
| F3 | Sync log `Unified blacklist_ipv4 replace: N input CIDRs (feeds+geoban+blacklist.d)` | `Unified blacklist_ipv4 replace: N durable elements (feeds+geoban+blacklist.d), M timed kept` + "timed kept" explained | `daemon_handlers_sync.go:584`, comment `:560-561` |
| F4 | (missing) timer schedule | Daily 03:20, RandomizedDelaySec 15m FixedRandomDelay, OnBootSec 15min, Persistent | `install/systemd/nftban-core-feeds.timer` |
| F5 | (missing) 1M cap, memory skip | added | `daemon_handlers_sync.go:340-342` (`ShouldSkipFeeds`), `:392` (`maxFeedEntries = 1_000_000`), `:411-418` (`CanAllocate`) |
| F6 | "Enablement accepts true/yes/1/on/enabled" (stated for all feed enablement) | Master switch: that list (case-insensitive). Per-feed `FEED_<NAME>_ENABLED`: only exact `"true"` | master: `internal/util/parse.go:26-35`, `cli/lib/nftban/lib/module_authority.sh:40-45`; per-feed: `internal/feeds/authority.go:73-80` (`configValue(...) == "true"`), `cmd_feeds.go:850` (`value == "true"`), `cmd_feeds.sh` `[[ "$enabled" == "true" ]]` |
| F7 | "feeds uses the global override file, not a feeds.conf.local" | `nftban.conf.local` is the one file every reader honours; `feeds.conf.local` is read by Go readers but not by the shell, so do not use it | Go: `authority.go:62-66`, `cmd_feeds.go:801-807`, `internal/validator/module_health.go:937`; shell: `cli/lib/nftban/core/nftban_feeds.sh:176-196` (only `nftban.conf.local` + `feeds.conf`) |
| F8 | (missing) master switch read from different files | "Where the master switch is read": CLI `conf.d/feeds.conf`→`nftban.conf.local`; daemon `nftban.conf`→`nftban.conf.local` | `module_authority.sh:67-77`; `internal/nftbanconf/loader.go:204-219, 426-427`; `install/config/nftban.conf:160` |
| F9 | (missing) shipped-but-inert keys | Table: `FEEDS_AUTO_UPDATE` (display only), `FEEDS_UPDATE_INTERVAL` (no reader), `FEED_<NAME>_INTERVAL/_SIZE` (display), `FEEDS_DOWNLOAD_TIMEOUT` (shell fallback only; Go fixed 60 s), `FEEDS_STORAGE_DIR/CACHE_DIR/LOG_*` (no reader) | dead-keys audit rows 97-100; at tag: `cmd_feeds.sh:913,945` (display), `nftban_feeds.sh:480` (fallback timeout), `cmd_feeds.go:887` (`Timeout: 60 * time.Second`) |
| F10 | State model LOADED/DEGRADED/STALE ("mtime > feed's configured TTL") | Validator states `disabled`/`loaded`/`stale` (7 days, any enabled feed); no per-feed TTL; validator ignores master switch and download result | `internal/validator/module_health.go:708-727, 889-905, 931-958` |
| F11 | (missing) freshness metrics | `nftban_feed_last_success_timestamp{feed}`, `nftban_feed_stale{feed}` (48 h) | `internal/metrics/nftban.go:139-150, 955`; `internal/metrics/sampler.go:656-676`; served by `cmd/nftband/daemon_http.go:128` |
| F12 | CLI block `nftban ban <ip> [duration]`; feeds list/update only | `--timeout SECONDS`; full feeds subcommand list from the registry | `cli/lib/nftban/cli/cmd_ban.sh:55,419`; `commands.registry.yml:1059-1144`; `cmd_feeds.sh:745-889` |
| F13 | Failure mode "DEGRADED: Feed sync failure" | "Feed download failure" (journal tag `nftban-feeds`, feeds.log, stale after 7 d / metric after 48 h) + "Feeds enabled but nothing in the kernel set" | service `SyslogIdentifier=nftban-feeds`; `cmd_feeds.go:762-766` |
| F14 | Example "847 ranges" | removed (no source) | n/a |
| F15 | (missing) v1.237.0 known issues | 5 bullets: named update refreshes all; download ignores master + additive load of all files; exit 0 on failure; shell ignores feeds.conf.local; daemon caches master switch | `cmd_feeds.sh:854-866` (name not passed); `cmd_feeds.go:719-731` (no master check), `:784-797` (load, unconditional `return nil` at :797), `:372` (`LoadAllFeeds`); `nftban_feeds.sh:176-196`; `loader.go:204-206` (`loadOnce`) + `daemon_handlers_sync.go:344` (`MustLoad`) |
| F16 | (missing) | "Unreleased (v1.238, not yet published)" note | main commits 0c3ce1f6, f1fe8b65, 99c8d158, 791216b5, fa3be721, 6fe16569 |

Left as is, and why:
- Manual Blacklist and GeoBan sections: not part of the feeds module; not re-verified (stamp says so).
- The 14 feed sources are not listed by name/URL on the page (they change with feeds.conf; `nftban feeds list` is the authority).
- AbuseIPDB is named only in the v1.238 note. STATUS.md decision **D6** (announce before release or not) is still open: if the owner chooses "say nothing", drop that one bullet.
- IPC 1 MiB ceiling for `feeds load` (P12-F03) not described: the load path at the tag was not re-traced end to end.

### Configuration-Reference.md

| # | Before | After | Evidence |
|---|---|---|---|
| F17 | File tree `conf.d/feeds/  # one .conf per feed` (contradicted the same page) | `conf.d/feeds.conf  # one flat file` | packaging installs the file `conf.d/feeds.conf` (`module_health.go:913-916` comment; `install/config/feeds.conf`) |
| F18 | Override "not a feeds.conf.local" | per F7; added master-switch readers row and schedule row | as F7, F8, F4 |
| F19 | "Add/Remove feed config file" rows | enable/disable a feed rows | `nftban_feeds.sh:327-386, 388-452` |
| F20 | "NFTBAN_FEEDS_ENABLED in conf.d/feeds.conf ships false" | ships false in both `conf.d/feeds.conf` and `nftban.conf`; link to inert-key table | `install/config/feeds.conf`, `install/config/nftban.conf:160` |

Left: page stamp stays "Last verified: v1.218.7" (only the feeds rows were re-verified); `main.conf` naming in the file tree and precedence section not re-verified in this batch.

### CLI-Commands-Reference.md

| # | Before | After | Evidence |
|---|---|---|---|
| F21 | `feeds list` fields "Sync status: daemon journal", "Loaded ranges: sync log" | enabled state (config), entry count (local file line count), interval (display) + kernel-truth line | `cmd_feeds.sh` `nftban_feeds_list` (wc -l on feed file; no journal read) |

### Systemd-Units-Overview.md

| # | Before | After | Evidence |
|---|---|---|---|
| F22 | feeds timer "Daily ~03:34" | Daily 03:20 + up to 15 min (fixed per host); 15 min after boot | `nftban-core-feeds.timer` |

Left: the rest of the page (counts, retired units; inventory W18-W20) is not in batch 1.

### Known-Limitations-and-Validation-Scope.md

| # | Before | After | Evidence |
|---|---|---|---|
| F23 | Validator "checks feed config file presence (`feedsExist()`)" | enablement + 7-day data-file age; no master, download or kernel check | `module_health.go:708-727, 931-958` (feedsExist replaced in v1.229.11) |
| F24 | evidence row "Config files only" | "Per-feed enablement + data file age" | same |

Left: "Manual blacklist ENFORCING is not observable … validator does not read the `input_blacklist_manual_drop` counter" looks stale (`module_health.go:700-701` sets `enforcing` from `manualDrops`), but the manual blacklist is outside batch 1. Flagged for batch 2.

### New defects found (feeds)

- **NEW-1 (candidate): the feeds master switch has two readers on different base files.**
  CLI/shell `_nftban_module_feeds_enabled` reads `conf.d/feeds.conf` then `nftban.conf.local`
  (`cli/lib/nftban/lib/module_authority.sh:67-77`); the daemon reads `nftban.conf` then
  `nftban.conf.local` (`internal/nftbanconf/loader.go:204-219, 426-427`) and passes it to
  `feeds.Evaluate` (`daemon_handlers_sync.go:344-351`). An operator who sets
  `NFTBAN_FEEDS_ENABLED="true"` in `conf.d/feeds.conf` gets "enabled" from the CLI and
  nothing from the daemon. The shipped `feeds.conf` comment (`install/config/feeds.conf`,
  "set to \"true\" in feeds.conf.local") names a file that neither master reader reads.
  Related but not the same as P12-F01 (value parsing) and
  BUG-FEEDS-DAEMON-FULL-SYNC-USES-MASTER-SWITCH-CACHED-AT-START (caching). Not run on a lab.
- Already registered, documented as v1.237.0 known issues (no new handle needed):
  BUG-FEEDS-UPDATE-SINGLE-FEED-REFRESHES-ALL, BUG-FEEDS-GO-UPDATE-IGNORES-MASTER-SWITCH,
  BUG-FEEDS-TIMER-ADDITIVE-LOAD-BYPASSES-FEED-AUTHORITY, OPEN_FEEDS_UPDATE_RC0_FALSE_SUCCESS,
  BUG-FEEDS-SHELL-PROPERTY-IGNORES-FEEDS-CONF-LOCAL, BUG-FEEDS-DAEMON-FULL-SYNC-USES-MASTER-SWITCH-CACHED-AT-START.

---

## Module 2: LoginMon / login monitoring

### Login-Monitoring.md (rewritten against v1.237.0)

| # | Before | After | Evidence at v1.237.0 |
|---|---|---|---|
| L1 | Config header `conf.d/login_alert.conf`; master key `NFTBAN_LOGIN_ALERT_ENABLED` default false; `NFTBAN_LOGIN_ALERT_SSH` "enable SSH detection" | Daemon config = `conf.d/login/main.conf` + `scorer.conf` (+ `.local`, then `nftban.conf.local`); module switch `LOGIN_ENABLED` default `"true"` (exact `"true"`); login_alert keys = alert e-mail settings only | `internal/loginmon/module.go:89-95` (paths), `:695-733` (load order), `:753-754` (`LOGIN_ENABLED`, `value == "true"`), `:436-452` (Start gate), `:1730-1743` (ban gate); `etc/nftban/conf.d/login/main.conf` (`LOGIN_ENABLED="true"`); `internal/loginmon/types.go:246-248` (`Enabled: true`) |
| L2 | Pipeline "SSH from /var/log/secure or auth.log" file watchers | SSH/auth/FTP via `journalctl -f` facilities 4/10/11 (classic/hybrid only); mail/panel/web/Roundcube/FTP files via watchers; table of inputs | `module.go:1055` (`journalAuthFacilities = {"4","10","11"}`), `:1130-1150`, `:1408-1540`, `:1189-1193` (panel paths) |
| L3 | (missing) modes | `LOGIN_MODE` auto/classic/suricata/hybrid; Suricata detection 2-of-3; in suricata/auto-with-Suricata the journal watcher does not run | `module.go:1003-1052`, `:461-469`, constants `:79-81` |
| L4 | "Scorer aggregates per-IP failure counts" | thresholds 45/65/100, temp 15m, escalation ladder 2h/4h/12h/24h (fixed), permanent; decay 5 points every 5 min; retention only for score 0 | `internal/loginmon/detector/scorer.go:300-377, 480-495`; `types.go:246-262`; `constants/timeouts.go:192-198`; `module.go:1887-1900` (ticker uses the constant) |
| L5 | (missing) whitelist check | daemon refuses to ban a whitelisted IP (`[BAN] BLOCKED`) | `cmd/nftband/daemon_init.go:172-180` |
| L6 | Journal patterns `[EVENT] banned` / `EVENT.*banned` | `[EVENT] ban: loginmon` / `[EVENT] login_failed: loginmon` (old grep matched nothing) | `daemon_init.go:167-169` (format), `internal/eventbus/bus.go:37,42`; `internal/metrics/evidence_journal.go:77-80` |
| L7 | Path log `[LOGINMON] <source>: <path> resolved_by=distroconf`, fallback `resolved_by=fallback` / `warning=hardcoded_probe` | exact formats incl. `state=OK/WARN_NO_LOGS/NO_LOGS` and the 5-min heartbeat | `module.go:1251, 1279, 1291, 1476-1535, 404-407` |
| L8 | (missing) applied vs not-applied keys | two tables; not applied: 14 `*_SCORE`/bonus keys, `SCORE_DECAY_INTERVAL`, `LOGIN_DEFAULT_BAN_DURATION`, `LOGIN_ACTION_MODE`, `LOGIN_WHITELIST_*`, other shell-only `LOGIN_*`, all of classic.conf/suricata.conf/services.conf | dead-keys audit KNOWN rows + rows 38-46; at tag `module.go:753-890` (switch has no case for these), `webauth.go:46`, `roundcube.go:40` (hard-coded scores) |
| L9 | CLI: status/enable/disable/restart; "restart the loginmon pipeline" | full registry list; restart = `systemctl restart nftband`; status = alert config + daemon running; stats = daemon IPC counters; enable/disable write files and do not signal the daemon | `commands.registry.yml` `login:`; `cmd_login.sh:115-213` (status), `:321-511` (enable/disable), `:623-700` (stats via IPC `modules`), `:1004-1028` (restart) |
| L10 | (missing) | enable/disable refuse when `nftban.conf.local` sets `LOGIN_ENABLED`; `disable` writes `LOGIN_ENABLED` only if `login/main.conf.local` exists; manual procedure keeps root:nftban 0640 | `cli/lib/nftban/lib/nftban_config_split_authority.sh:111-185`; `cmd_login.sh:478-499`; packaging has no `login/main.conf.local` (`git grep` empty in packaging/ install/) |
| L11 | Validator "does not evaluate journal"; effective idle | effective always idle; validator does check module/heartbeat + `resolved_by=` (15 min) and per-source input states; config axis reads `NFTBAN_LOGIN_ALERT_ENABLED` | `internal/validator/module_health.go:415-505` (config :419, journal :441-462, effective :474) |
| L12 | (missing) | Failure mode "No SSH events on a host with Suricata" | L3 evidence |
| L13 | (missing) | "Unreleased (v1.238)" note: wp-login credential-only + success clearing (#1491); planned help/schema (#1497) labelled planned | main `f1a03f4b` |

Left as is, and why:
- 4-axis state model and truth table: kept (design model; not contradicted by code).
- Suricata EVE parsing details (which alerts count as login failures) not described; out of scope for batch 1 (Suricata module, v1.239/v1.240 work).
- `RecentBanWindow` is not passed by `buildScorerConfig` (`module.go:897-922`), so the repeat-ban suppression in `scorer.go:300-313` appears inactive in the daemon. Not documented publicly (effect not proven); see New defects.

### Configuration-Reference.md

| # | Before | After | Evidence |
|---|---|---|---|
| L14 | `NFTBAN_LOGIN_ALERT_ENABLED` as LoginMon master (axis effect, daemon dependency); `NFTBAN_LOGIN_ALERT_SSH` "enables SSH auth failure detection within LoginMon" | New `LOGIN_ENABLED` block; alert keys described as alert settings only; validator note | as L1, L11 |

### CLI-Commands-Reference.md

| # | Before | After | Evidence |
|---|---|---|---|
| L15 | `login status` fields: source bindings / event counts / ban count from daemon journal | alert config, daemon running, shell-side mode, alert log; pointer to `login stats` | `cmd_login.sh:115-213` |
| L16 | Limitations: "CLI shows event counts from journal queries" | `nftban login stats` shows daemon counters | `cmd_login.sh:645-770` |

### Known-Limitations-and-Validation-Scope.md

| # | Before | After | Evidence |
|---|---|---|---|
| L17 | "Source binding not verified … validator does not check the journal for resolved_by" | aggregate binding check (15 min), per-source states; config axis reads alert key | `module_health.go:419-505` |
| L18 | `[EVENT] banned` / `login status` as evidence | `[EVENT] ban: loginmon`; `nftban login stats` | as L6, L15 |

### Unverified (not stated publicly)

- Whether login-alert e-mails are produced at all on v1.237.0: `nftban_login_alert.sh` names `nftban-login-monitor.service` as its unit, no login unit ships in `install/systemd/`, and `nftban login disable` stops that unit as "legacy". Public text now calls the keys "login-alert e-mail settings" without claiming delivery. Needs a lab check.

### New defects found (LoginMon)

- **NEW-2: validator LoginMon config axis reads the alert switch, not the module switch.**
  `internal/validator/module_health.go:419` reads `NFTBAN_LOGIN_ALERT_ENABLED`
  (`conf.d/login_alert.conf`, ships `"false"`); the daemon gates LoginMon on `LOGIN_ENABLED`
  (`conf.d/login/main.conf`, ships `"true"`; `module.go:436-452`). Default install: LoginMon
  runs and bans, `nftban validate` reports it disabled (and skips its runtime checks, `:420-422`).
  Same key in `internal/smoke/prereqs.go:191-197`. Previously noted as "R-06 validator reads
  legacy NFTBAN_LOGIN_ALERT_ENABLED" in an August 2026 register backup
  (`NFTBAN_PENDINGS_AND_BUGS_CURRENT.md.bak-csfclosed-20260812T184445Z:2847`); no row in the
  current HANDLES.tsv. Code-read only.
- **NEW-3: `nftban login disable` can report success without disabling LoginMon.**
  `cmd_login.sh:488-499` (no target / `service`, check at :495) and `:477-487` (`all`, check at :483) write
  `LOGIN_ENABLED="false"` only `if [[ -f "$login_main_local" ]]`; packaging does not ship
  `conf.d/login/main.conf.local`. On a host where `nftban login enable` was never run, the
  command prints "✅ Login monitoring disabled" while the daemon keeps `LOGIN_ENABLED="true"`.
  Distinct from BUG-CLI-ENABLE-DISABLE-LOGIN-IS-NOOP (top-level `nftban enable login`). Code-read only.
- **NEW-4 (candidate, effect not proven): LoginMon repeat-ban suppression appears inactive.**
  `buildScorerConfig` (`module.go:897-922`) does not copy `RecentBanWindow`/`RecentBanMaxWindow`
  (set only in `DefaultScorerConfig`, `scorer.go:117-118`), and `loadConfig` rebuilds the
  scorer from it (`module.go:730`), so `scorer.go:301` (`if s.config.RecentBanWindow > 0`)
  is skipped. Needs a test to confirm the impact (duplicate ban events for the same IP).
- **NEW-5 (candidate): login-alert pipeline has no runner** (see Unverified above). Register only if a lab check confirms no alert is sent.
