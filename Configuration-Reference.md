# Configuration Reference

> Type: Configuration
> Scope: All configuration files, load order, and relationship to runtime truth
> Files: `/etc/nftban/` (base) + `conf.d/` (per-module)
> Terminology: [Glossary & Vocabulary](Glossary-and-Vocabulary)
> Last verified: v1.218.7

---

## Purpose

This page defines NFTBan's configuration structure, load order, and the
relationship between configuration and runtime behavior.

**Critical principle: Configuration is operator intent, not runtime truth.**

A config file saying `DDOS_ENABLED="true"` means the operator intends DDoS
to be enabled. It does NOT mean DDoS chains exist in the kernel, enforcement
is happening, or the module is PRESENT. Only the kernel (via the Go validator)
proves what is actually enforcing.

For how config relates to health state, see [Health Model](Health-Model).
For system structure and truth authority, see [Architecture](Architecture-Overview).
For CLI behavior, see [CLI Commands Reference](CLI-Commands-Reference).
For term definitions, see [Glossary](Glossary-and-Vocabulary).

---

## Truth Boundary

Configuration may be:

- **Incorrect** — operator set a wrong value
- **Incomplete** — not all required keys are present
- **Stale** — config was changed but rebuild not performed
- **Inconsistent with kernel** — config says ENABLED but kernel objects are MISSING

These are real operational states. The health model handles each:

| Config state | Kernel state | Health interpretation |
|---|---|---|
| ENABLED | PRESENT | Normal — config intent realized |
| ENABLED | MISSING | DEGRADED — VAL-CONS-001 (config/kernel mismatch) |
| DISABLED | PRESENT | Valid residual — kernel objects persist from prior enable |
| DISABLED | MISSING | Expected — config and kernel agree |

**The only way to verify runtime state is kernel evidence:**

```bash
# Config says DDoS is enabled (intent):
grep DDOS_ENABLED /etc/nftban/conf.d/ddos/main.conf.local

# Kernel proves whether DDoS is actually present (truth):
nft list chain ip nftban ddos_protection

# Validator derives the health interpretation:
nftban validate --json | jq '.modules.ddos'
```

---

## Configuration Model

### File hierarchy

```
/etc/nftban/
├── main.conf                        # Master system config
├── conf.d/
│   ├── {module}/
│   │   ├── main.conf                # Module base config (package-provided)
│   │   ├── main.conf.local          # Module operator overrides (survives upgrades)
│   │   ├── classic.conf             # Mode-specific parameters
│   │   └── suricata.conf            # Suricata integration parameters
│   ├── feeds.conf                   # Threat feeds: one flat file (no feeds/ directory)
│   ├── panels/                      # Panel integration
│   └── {feature}.conf               # Feature-level configs
├── whitelist.d/                     # Whitelist IP files
└── blacklist.d/                     # Blacklist IP files
```

### Precedence rules

```
1. conf.d/{module}/main.conf         ← base (package-provided, overwritten on upgrade)
2. conf.d/{module}/main.conf.local   ← operator override (survives upgrades)
```

**`.local` wins.** If both files define the same key, `.local` takes precedence.
The base `main.conf` is overwritten on package upgrades. The `.local` file is
the safe place for operator customization.

### Load behavior

- Config files are read at: module enable, firewall rebuild, daemon restart
- Config is **not authoritative at runtime** — once rules are loaded into the
  kernel, the kernel state is truth regardless of subsequent config changes
- Config changes do NOT take effect until an explicit action (enable, rebuild,
  restart) applies them to the kernel

### Missing config behavior

| Scenario | Behavior |
|---|---|
| `.local` missing, base exists | Base config used |
| Both missing | Module defaults to DISABLED |
| Key missing from file | Default value used (defined per key below) |
| File unreadable (permissions) | Module defaults to DISABLED (silent) |
| Invalid value (e.g., `"maybe"`) | Treated as `"false"` (fail-safe to DISABLED) |
| Duplicate key in same file | Last occurrence wins (shell `source` behavior) |
| Syntax error in file | File fails to source; module defaults to DISABLED |

---

## Wizard and profiles

As of v1.237.0, `nftban wizard` writes
`/etc/nftban/nftban.conf.local` as a whole new file (no merge, no backup): settings already in that file, such as `SSH_PORT`,
`TCP_PORTS_IN` or the feeds master switch, are lost. Copy the file before you run the
wizard.

**Unreleased (v1.238.2, #1511 via #1524):** the wizard and `nftban profile` update only
their own keys in `nftban.conf.local`. Before it writes, the wizard keeps a copy of the
previous file next to it as `nftban.conf.local.wizard-backup-<YYYYmmdd-HHMMSS>`.

## Module Enable/Disable Keys

These master switches control the config axis for each module.

As of v1.237.0 the readers of these switches do not agree on every file and value: the
firewall rebuild gate ignores the central `nftban.conf.local` and accepts
`true|yes|1|on|enabled`, while the DDoS and PortScan daemon readers read the central file
last and accept only `true` (the BotGuard daemon reader looks for the central file in
`/etc/nftban/conf.d/` and so never finds it). Keep each switch in one place, as `"true"` or `"false"`, and use
`nftban <module> enable|disable` rather than editing files.

**Unreleased (v1.238.2, #1513 via #1525):** one rule for DDoS, PortScan and BotGuard in every reader:
`conf.d/<module>/main.conf` < `main.conf.local` < central `nftban.conf.local` (an
explicit central value wins); true values are `true|yes|1|on|enabled`, any other value
is off and reported as invalid with its file. `enable`/`disable` write only to an
operator file and print the effective value and its file. An upgrade from an earlier
release stops before any change when the new rule would change a module's decision on
the host, and names the module, key and files.

### `HTTP_BOTGUARD_ENABLED`

| Property | Value |
|---|---|
| **File** | `conf.d/botguard/main.conf` (`.local` override) |
| **Default** | `"false"` |
| **Values** | `"true"` / `"false"` |
| **Axis effect** | Config: ENABLED or DISABLED |
| **Kernel effect** | None until `nftban botguard enable` or `nftban firewall rebuild` |
| **If ENABLED + kernel MISSING** | DEGRADED (VAL-CONS-001) |
| **If DISABLED + kernel PRESENT** | Valid residual |

### `DDOS_ENABLED`

| Property | Value |
|---|---|
| **File** | `conf.d/ddos/main.conf` (`.local` override) |
| **Default** | `"false"` |
| **Values** | `"true"` / `"false"` |
| **Axis effect** | Config: ENABLED or DISABLED |
| **Kernel effect** | None until `nftban ddos enable` or `nftban firewall rebuild` |
| **If ENABLED + kernel MISSING** | DEGRADED (VAL-CONS-001) |
| **If DISABLED + kernel PRESENT** | Valid residual (kernel chains continue enforcing) |

### `DDOS_MODE`

| Property | Value |
|---|---|
| **File** | `conf.d/ddos/main.conf` (`.local` override) |
| **Default** | `"auto"` |
| **Values** | `"auto"` / `"classic"` / `"suricata"` (`"hybrid"` is legacy and refused since v1.229.7) |
| **`auto`** | v1.237.0: `suricata` when Suricata is available, else `classic`. Unreleased (v1.238.2, #1531): always `classic`; with Suricata available the basis is `auto_suricata_mode_not_admitted` |
| **`suricata`** | Honoured when set explicitly; nothing in NFTBan consumes DDoS alerts from Suricata, so no DDoS detection runs (known limitation). Unreleased (v1.238.2): `nftban ddos status`, `nftban ddos mode` and `nftban status` show a warning. See [DDoS Protection › Mode selection](DDoS-Protection#mode-selection-unreleased-v12382) |
| **Failure mode** | An unknown or legacy value (e.g. `hybrid`) resolves to `unknown`: no mode-specific config is loaded and the mode change is refused (as of v1.237.0) |

### `PORTSCAN_ENABLED`

| Property | Value |
|---|---|
| **File** | `conf.d/portscan/main.conf` (`.local` override) |
| **Default** | `"false"` |
| **Values** | `"true"` / `"false"` |
| **Axis effect** | Config: ENABLED or DISABLED |
| **Kernel effect** | None until `nftban portscan enable` or `nftban firewall rebuild` |
| **If ENABLED + kernel MISSING** | DEGRADED (VAL-CONS-001) |
| **If DISABLED + kernel PRESENT** | Valid residual (chain continues logging) |

### `PORTSCAN_MODE`

| Property | Value |
|---|---|
| **File** | `conf.d/portscan/main.conf` (`.local` override) |
| **Default** | `"auto"` |
| **Values** | `"auto"` / `"classic"` / `"suricata"` (`"hybrid"` is legacy and refused since v1.229.7) |
| **Axis effect** | None (mode selection) |

### `LOGIN_ENABLED`

| Property | Value |
|---|---|
| **File** | `conf.d/login/main.conf` (overrides: `conf.d/login/main.conf.local`, then `nftban.conf.local`) |
| **Default** | `"true"` — LoginMon runs by default |
| **Values** | `"true"` enables; any other value disables |
| **Runtime dependency** | Read by the `loginmon` module when `nftband` starts |
| **Effect** | When not `"true"` the module does not start and issues no bans (journal: `[LOGINMON] Module disabled in config`) |

As of v1.237.0. Detection thresholds are in `conf.d/login/scorer.conf`; many shipped
login keys are not applied by the daemon. See
[Login Monitoring › Configuration](Login-Monitoring#configuration) for the list.

### `NFTBAN_LOGIN_ALERT_ENABLED`

| Property | Value |
|---|---|
| **File** | `conf.d/login_alert.conf` (`.local` override) |
| **Default** | `"false"` |
| **Values** | `"true"` / `"false"` |
| **Effect** | Setting of the login-**alert** e-mail feature (`nftban login test` sends a test alert). Does not turn LoginMon detection or banning on or off. |
| **Validator** | As of v1.237.0 `nftban validate` reads this key for LoginMon's config axis, so it can report LoginMon disabled while `LOGIN_ENABLED="true"` |

`NFTBAN_LOGIN_ALERT_SSH`, `_SU`, `_SUDO`, `_CONSOLE` (all default `"false"`) are
login-alert settings. They do not affect LoginMon detection.

### `GEOBAN_ENABLED`

| Property | Value |
|---|---|
| **File** | `conf.d/geoban/main.conf` (`.local` override) |
| **Default** | `"true"` — GeoBan is enabled by default, but ships with `GEOBAN_DEFAULT_POLICY="allow"` (block only listed countries). With no countries configured it is enabled-but-IDLE and blocks nothing; add countries to activate blocking. |
| **Values** | `"true"` / `"false"` |
| **Axis effect** | Config: ENABLED or DISABLED |
| **Data dependency** | Requires GeoIP database at `/var/lib/nftban/geoip/dbip-country-lite.mmdb` |
| **If ENABLED + DB missing** | STALE (VAL-GEOBAN-001 finding emitted) |
| **Zero countries configured** | Valid IDLE — not a failure |

---

## Detection Threshold Keys

These control detection sensitivity. They affect behavior after the next
detection cycle — they do NOT affect kernel rules directly.

### Portscan classic thresholds

| Key | File | Default | Meaning |
|---|---|---|---|
| `PORTSCAN_CLASSIC_MIN_PORTS` | `portscan/classic.conf` | `5` | Unique ports to begin tracking an IP |
| `PORTSCAN_CLASSIC_TIME_WINDOW` | `portscan/classic.conf` | `60` (seconds) | Detection aggregation window |
| `PORTSCAN_CLASSIC_VERTICAL_PORTS` | `portscan/classic.conf` | `10` | Ports on one host → vertical scan |
| `PORTSCAN_CLASSIC_VERTICAL_WINDOW` | `portscan/classic.conf` | `60` (seconds) | Window for vertical detection |
| `PORTSCAN_CLASSIC_HORIZONTAL_TARGETS` | `portscan/classic.conf` | `5` | Hosts probed on one port → horizontal scan |
| `PORTSCAN_CLASSIC_HORIZONTAL_WINDOW` | `portscan/classic.conf` | `30` (seconds) | Window for horizontal detection |
| `PORTSCAN_CLASSIC_ACTION` | `portscan/classic.conf` | `"block"` | Action on detection: block/log |

### Portscan ban durations

| Key | File | Default | Meaning |
|---|---|---|---|
| `PORTSCAN_CLASSIC_BAN_VERTICAL` | `portscan/classic.conf` | `1800` (30 min) | Vertical scan ban |
| `PORTSCAN_CLASSIC_BAN_HORIZONTAL` | `portscan/classic.conf` | `3600` (1 hour) | Horizontal scan ban |
| `PORTSCAN_CLASSIC_BAN_BLOCK` | `portscan/classic.conf` | `7200` (2 hours) | Block range scan ban |
| `PORTSCAN_CLASSIC_BAN_STROBE` | `portscan/classic.conf` | `600` (10 min) | Strobe scan ban |
| `PORTSCAN_CLASSIC_BAN_DEFAULT` | `portscan/classic.conf` | `1800` (30 min) | Default ban duration |
| `PORTSCAN_CLASSIC_PROGRESSIVE_BAN` | `portscan/classic.conf` | `"true"` | Enable progressive escalation |
| `PORTSCAN_CLASSIC_PROGRESSIVE_MULTIPLIER` | `portscan/classic.conf` | `2` | Repeat offender multiplier |
| `PORTSCAN_CLASSIC_PROGRESSIVE_MAX` | `portscan/classic.conf` | `86400` (24 hours) | Maximum ban duration |

### BotGuard thresholds

| Key | File | Default | Meaning |
|---|---|---|---|
| `HTTP_BOT_TRIP_CONN` | `botguard/main.conf` | `200` | Connections to trigger scoring |
| `HTTP_BOT_CLEAR_CONN` | `botguard/main.conf` | `150` | Connections to clear suspect |
| `HTTP_BOT_EMERGENCY_CONN` | `botguard/main.conf` | `500` | Connections to trigger emergency |
| `HTTP_BOT_SUSPECT_RATE` | `botguard/main.conf` | `"30/second"` | Rate to mark as suspect |
| `HTTP_BOT_SUSPECT_BURST` | `botguard/main.conf` | `60` | Burst allowance for suspect marking |
| `HTTP_BOT_SUSPECT_TIMEOUT` | `botguard/main.conf` | `"5m"` | Suspect set entry timeout |
| `HTTP_BOT_FAST_LOOP_INTERVAL` | `botguard/main.conf` | `60` (seconds) | Scoring loop interval |

### GeoBan settings

| Key | File | Default | Meaning |
|---|---|---|---|
| `GEOBAN_ATOMIC` | `geoban/main.conf` | `"true"` | Atomic set replacement on sync |
| `GEOBAN_DEFAULT_POLICY` | `geoban/main.conf` | `"allow"` | Default: allow all, block configured |
| `GEOBAN_LOGGING` | `geoban/main.conf` | `"true"` | Log geoban operations |

---

## Feed Configuration

Feeds are configured in **one file**, and there **is** a master switch — it ships
**off**.

| Property | Value |
|---|---|
| **Location** | `/etc/nftban/conf.d/feeds.conf` — a single flat file |
| **Master switch** | `NFTBAN_FEEDS_ENABLED` — ships `"false"`, opt-in |
| **Feed sources** | variables in that same file, pattern `FEED_<NAME>_<PROPERTY>`; sources are auto-discovered by scanning for `FEED_*_URL` |
| **Per-feed enable** | `FEED_<NAME>_ENABLED` — only the exact value `"true"` enables a feed |
| **Managed by** | `nftban feeds enable` (master switch) · `nftban feeds enable <name>` · `nftban feeds select` (interactive) |
| **Override** | `/etc/nftban/nftban.conf.local` (global). As of v1.237.0, `conf.d/feeds.conf.local` is read by the Go readers but not by the shell CLI, so do not use it |
| **Master switch readers** | CLI: `conf.d/feeds.conf` → `nftban.conf.local`. Daemon: `nftban.conf` → `nftban.conf.local` (v1.237.0). Switch it only with `nftban feeds enable`/`disable` (writes `nftban.conf.local`); do not edit it by hand in `conf.d/feeds.conf` or `nftban.conf` |
| **AbuseIPDB feed (Unreleased, v1.238.2)** | `FEED_ABUSEIPDB_*` keys in `conf.d/feeds.conf`; API key in `/etc/nftban/abuseipdb.key` (root:root 0600, never in a config file). See [AbuseIPDB Integration](AbuseIPDB-Integration) |
| **Schedule** | `nftban-core-feeds.timer`, daily 03:20 + up to 15 min. `FEEDS_UPDATE_INTERVAL`, `FEEDS_AUTO_UPDATE` and `FEED_<NAME>_INTERVAL` do not change it (v1.237.0) |
| **Shared set** | Feeds load into `blacklist_ipv4/ipv6` (shared with GeoBan) |
| **Shared counter** | `input_blacklist_drop` (shared with GeoBan — non-attributable) |

> ⛔ **There is no `conf.d/feeds/` directory.** Nothing creates one and no shipped
> package contains one. Feed configuration is the single file above. All feeds are
> disabled by default for safety — adding feed configuration is not sufficient to make
> feeds active; `NFTBAN_FEEDS_ENABLED` must also be true.

---

## Connection Limit Configuration

As of v1.237.0 the per-IP connection limits of the base schema are read from
`conf.d/ddos/classic.conf` (and its `.local`) when the firewall is rendered, whether or
not DDoS is enabled. The service-port SYN meter is fixed in the ruleset template.

| Limit | Default | Key / location |
|---|---|---|
| SSH concurrent per IP | 15 | `DDOS_CLASSIC_SSH_CONN_LIMIT` |
| HTTP/HTTPS (80, 443) concurrent per IP | 200 | `DDOS_CLASSIC_HTTP_CONN_LIMIT` |
| Mail (25, 465, 587) concurrent per IP | 30 | `DDOS_CLASSIC_SMTP_CONN_LIMIT` |
| SYN rate (service ports) | 25/second burst 50 | ruleset template (not configurable) |

Apply changes with `nftban firewall rebuild`. See
[DDoS Protection](DDoS-Protection#connection-limits-and-syn-rate-base-schema).

---

## Configuration file map

Every shipped configuration area, where it lives, and the key that turns it on. The
files themselves carry a commented description above each key — this map exists so an
area can be **found**, not to restate every key.

Paths are relative to `/etc/nftban/`. "Keys" is the number of settable keys shipped in
that file.

| Area | File | Master key | Default | Keys |
|---|---|---|---|---|
| Threat feeds | `conf.d/feeds.conf` | `NFTBAN_FEEDS_ENABLED` | `false` | — |
| Metrics / export | `conf.d/metrics.conf` | `NFTBAN_METRICS_ENABLED` | `false` | 49 |
| Watchdog / pressure | `conf.d/watchdog.conf` | `NFTBAN_WATCHDOG_ENABLED` | `true` | 75 |
| Mail notifications | `conf.d/mail.conf` | `NFTBAN_MAIL_ENABLED` | `NO` | 24 |
| Log retention | `conf.d/logs.conf` | `LOG_RETENTION_MODE` | `auto` | 6 |
| Reports / statistics | `conf.d/stats.conf` | `STATS_ENABLED` | `true` | 24 |
| Trust providers (CDN/cloud allowlists) | `conf.d/trust.conf` | `TRUST_ENABLED` | `true` | 28 |
| Automatic updates | `conf.d/update.conf` | `NFTBAN_UPDATE_AUTO_ENABLED` | `false` | 12 |
| Zabbix export | `conf.d/zabbix.conf` | `NFTBAN_ZABBIX_ENABLED` | `false` | 32 (5 applied as of v1.237.0; TLS/PSK not applied — see [Exports & Integrations › Zabbix](Exports-and-Integrations-v190#zabbix)) |
| RBL monitoring | `conf.d/rbl/main.conf` | `NFTBAN_RBL_ENABLED` | `NO` | 18 |
| GeoIP database | `conf.d/geoip/main.conf` | `GEOIP_PROVIDER` | `dbip` | 13 |
| BotScan | `conf.d/botscan/main.conf` | `BOTSCAN_ENABLED` | `true` | 29 |
| Suricata interfaces | `conf.d/suricata/interfaces.conf` | `SURICATA_IFACE_MODE` | `auto` | 7 |
| DNS tunnel detection | `conf.d/tunnel/main.conf` | `NFTBAN_TUNNEL_ENABLED` | `NO` | 28 |

Also shipped: `conf.d/ddos/`, `conf.d/portscan/`, `conf.d/login/`, `conf.d/botguard/`,
`conf.d/geoban/`, `conf.d/panels/` (per-panel), plus loose files for banner, connectors,
persistent state, login alerts, recovery, services and community stats.

**Boolean spelling is not uniform across areas.** Some files use `true`/`false`, others
`YES`/`NO`. Use the spelling already present in the file you are editing rather than
assuming.

Module enablement is parsed by a single canonical reader (`nftban_bool_is_true`), which
accepts, case-insensitively:

```
true · yes · 1 · on · enabled
```

Anything else — including a malformed or empty value — is **false**. Enablement never
fails open. Before this parser existed, `NFTBAN_FEEDS_ENABLED` was read three
incompatible ways and no single value satisfied every reader; `YES` and `true` each left
one consumer believing feeds were off.

### Overrides

Operator changes belong in `.local` files, which survive package upgrades:

```
conf.d/<area>/main.conf         shipped defaults — may be replaced on upgrade
conf.d/<area>/main.conf.local   your overrides — takes precedence
/etc/nftban/nftban.conf.local   global operator overrides
```

`conf.d/rbl/main.conf.local` ships intentionally empty as an example of this pattern.

### Keys that are shipped but not read

These appear in shipped configuration and in the config schema, but **no code reads
them** — setting one has no effect. Verified against `origin/main`: their only
occurrence in the tree is a declaration in `config-schema.json`.

| Key | File |
|---|---|
| `BOTSCAN_PROMETHEUS_ENABLED` | `conf.d/botscan/main.conf` |
| `BOTSCAN_GEOIP_ENABLED` | `conf.d/botscan/main.conf` |
| `BOTSCAN_ALERT_ENABLED` | `conf.d/botscan/main.conf` |
| `BOTSCAN_PATTERN_FILES` | `conf.d/botscan/main.conf` — the loader globs every `*.patterns` file instead |
| `NFTBAN_MAIL_DAILY_REPORT_TIME` | `conf.d/mail.conf` |
| `NFTBAN_MAIL_ALERT_SEVERITY` | `conf.d/mail.conf` |

For BotScan, alert-versus-ban behaviour is controlled by `BOTSCAN_ACTION_MODE`
(`alert` | `ban` | `both`), not by `BOTSCAN_ALERT_ENABLED`.

Two keys under `conf.d/suricata/interfaces.conf` — `SURICATA_LAST_DETECTION` and
`SURICATA_LAST_CANDIDATES` — were populated by the `nftban suricata iface` command,
which was retired in v1.228.2. As of v1.237.0 nothing writes or reads them.

---

## Effect on Health Axes

Configuration affects the **config axis** of the health model. It does NOT
directly affect structural, runtime, or effective axes.

| Config change | Config axis effect | Other axes effect |
|---|---|---|
| Set `ENABLED="true"` | Config = ENABLED | None until enable command or rebuild |
| Set `ENABLED="false"` | Config = DISABLED | None (kernel objects may persist as residual) |
| Change threshold | No axis change | Takes effect after next detection cycle |
| Enable a feed (`FEED_<NAME>_ENABLED="true"`) | Feeds = enabled | Downloaded on the next `nftban feeds update`; enforced after the next daemon full sync if the master switch is on |
| Disable a feed (`nftban feeds disable <name>`) | Feed not enabled | Data file removed and a full sync is run |

The config axis is read-only from the health model's perspective. The validator
compares config intent with kernel reality on the consistency axis.

---

## Verification (MANDATORY)

```bash
# Check config intent
grep DDOS_ENABLED /etc/nftban/conf.d/ddos/main.conf.local

# Check kernel truth
nft list chain ip nftban ddos_protection

# Check validator interpretation
nftban validate --json | jq '.modules.ddos'

# Check consistency (config vs kernel agreement)
nftban validate --json | jq '.findings[] | select(.code == "VAL-CONS-001")'
# Findings = config says enabled but kernel objects missing

# Verify .local override precedence
cat /etc/nftban/conf.d/ddos/main.conf        # base: DDOS_ENABLED="false"
cat /etc/nftban/conf.d/ddos/main.conf.local   # override: DDOS_ENABLED="true"
nftban validate --json | jq '.modules.ddos.config'
# Expected: "enabled" (.local wins)
```

---

## Limitations

- **Config does not control enforcement.** Setting `ENABLED="true"` does not
  create kernel objects. The operator must run the module enable command or
  rebuild the firewall.
- **Config changes require action to take effect.** Most changes need a module
  reload, firewall rebuild, or daemon restart.
- **DDoS connection limits apply at render time.** They come from
  `conf.d/ddos/classic.conf[.local]` and take effect at the next `nftban firewall rebuild`.
- **Feeds have a master switch and it is off by default.** `NFTBAN_FEEDS_ENABLED`
  ships `"false"` in both `/etc/nftban/conf.d/feeds.conf` and `/etc/nftban/nftban.conf`.
  Feed sources are variables in `conf.d/feeds.conf`, not files in a directory. See
  [Blacklist & Threat Intelligence](Blacklist-and-Threat-Intelligence#configuration)
  for the keys that are shipped but not applied.
- **Config file permissions matter.** If the validator or CLI cannot read a
  config file, the module defaults to DISABLED silently. No error is reported.
- **BotGuard thresholds are in kernel rules and config.** The suspect rate/burst
  values in `main.conf` are applied to kernel meter rules at rebuild time.
  Changing them in config without rebuilding has no kernel effect.

> See also: [Communications & Notifications](Communications-and-Notifications) (mail keys), [Logging, Rotation & Retention](Logging-Rotation-and-Retention), [Audit Reports & Compliance](Audit-Reports-and-Compliance), [Maintenance & Scheduled Operations](Maintenance-and-Scheduled-Operations).
