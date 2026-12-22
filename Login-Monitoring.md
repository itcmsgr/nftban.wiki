# Login Monitoring (LoginMon)

> Type: Module
> Domain: Authentication and access-event monitoring
> Since: v1.36.0 (Go pipeline since v1.80.x)
> Config: `conf.d/login/main.conf` + `conf.d/login/scorer.conf` (`.local` overrides, then `nftban.conf.local`)
> Runtime: the `loginmon` module inside the Go daemon `nftband`. A shell engine (`nftban login run`) exists in-tree, runs only in the foreground, and is not started by any systemd unit.
> Last verified: v1.239.2 (2026-12-05): login status, alert-mode and the mode lines verified on the v1.239.2 packages (EL9 and EL10, SELinux Enforcing). Other sections: v1.237.0 (2026-11-23).

---

## Is LoginMon protecting this server?

As of v1.239.2, start with `nftban login status`. Check that LoginMon is running, then read the sources shown for the mail services installed on your host. **Configured Mode** is the setting on disk. **Active Mode** is the daemon's answer. If it says `Unavailable`, check the daemon with `systemctl status nftband`.

**When does an IP get banned?** The **Configured ban rule** in status shows the configured score threshold, first ban duration and score decay. With package defaults, five ordinary wrong SSH passwords from one IP before decay give 50 points, reaching the 45-point threshold for a 15-minute ban. Other event types can carry different scores. The email threshold and window belong to the legacy foreground monitor (`nftban login run`).

**How do I change email delivery?** Run `nftban login alert-mode` to see the current setting. For a daily summary, run `nftban login alert-mode digest`, then repeat the command without an argument to check the saved mode. Choose `realtime` for immediate alerts or `both` for both forms. The existing `nftban login mode` command remains an alias with the same arguments.

## Purpose

> See also: [Glossary](Glossary-and-Vocabulary) | [Health Model](Health-Model) | [Architecture](Architecture-Overview) | [Known Limitations](Known-Limitations-and-Validation-Scope)

LoginMon reads authentication failures from the journal and from service log files,
scores each source IP, and asks the daemon to ban an IP whose score crosses a
threshold. Detection, scoring and ban issuance all run in `nftband`. If the daemon
stops, LoginMon stops detecting and banning; bans already in the kernel stay until
their timeout.

LoginMon is **enabled by default** (`LOGIN_ENABLED="true"` in `conf.d/login/main.conf`).

Login **alerts** (`conf.d/login_alert.conf`, e-mail settings) are a separate
notification feature. Their keys do not turn detection or banning on or off.

---

## How It Works


```
journal + log files → loginmon watchers → detectors → scorer → ban event → daemon ban path → kernel set
```

### Inputs

| Source | How it is read | Notes |
|---|---|---|
| SSH and supported FTP journal events | systemd journal | all modes |
| Exim | its dedicated mainlog (`exim_mainlog` / `exim/mainlog` / `exim4/mainlog`), otherwise the systemd journal | `nftban login status` shows the source read on this host |
| Postfix | the systemd journal, or a dedicated file set with Postfix `maillog_file` | a shared file such as `/var/log/maillog` or `/var/log/mail.log` is not read |
| Dovecot | the systemd journal | if this server writes Dovecot failures only to its own `log_path` file, that installation has a coverage gap in v1.239.2 |
| Sendmail | not monitored | no SMTP AUTH detector yet |
| DirectAdmin | `login.log` and `security.log` via `distroconf` | |
| cPanel | `/usr/local/cpanel/logs/access_log` | fixed path |
| Plesk | `/var/log/plesk/panel.log` | fixed path |
| Web logins | discovered web access logs: HTTP basic-auth 401/403 and failed `wp-login.php` credential posts | WordPress XML-RPC abuse is handled by BotScan/BotGuard, not LoginMon |
| Roundcube | discovered Roundcube `userlogins` logs | |
| FTP daemons that log to files | discovered FTP log files | in addition to the journal ftp facility |

Each watcher logs how its path was resolved, for example:

```
[LOGINMON] <service>: <key>=<path> resolved_by=distroconf distro=<id>
[LOGINMON] <service>: <key>=<path> resolved_by=fallback warning=hardcoded_probe
[LOGINMON] webauth: state=OK resolved_by=discovery files=N
[LOGINMON] webauth: state=WARN_NO_LOGS resolved_by=discovery files=0 reason=web_stack_present_no_access_logs
```

While running, the module also logs a heartbeat every 5 minutes:
`loginmon_source_binding_heartbeat resolved_by=heartbeat sources=N state=running`.

### Modes

All four values use the same authentication inputs, including the SSH journal. LoginMon does not consume Suricata EVE events. With the default `auto`, nftband reports `hybrid` when it detects Suricata and `classic` otherwise. An explicit `suricata` can also fall back to `classic`.

To change the configured value, for example, use `nftban config set login LOGIN_MODE=hybrid`. The daemon reads this setting at startup. After a planned `systemctl restart nftband`, compare Configured Mode and Active Mode in `nftban login status`. No mode change is needed for SSH monitoring.

### Scoring and ban decision

Each detected failure adds points to the source IP's score. The point values are set
in the detectors (for example 20 for a failed `wp-login.php` credential post). The
scorer then applies three thresholds (`conf.d/login/scorer.conf`):

| Score | Action | Ban length |
|---|---|---|
| ≥ `THRESHOLD_TEMP_BAN` (45) | temporary ban | `TEMP_BAN_DURATION` (15m) |
| ≥ `THRESHOLD_ESCALATE` (65) | escalated ban | 2h, 4h, 12h, then 24h by the IP's ban count (fixed ladder) |
| ≥ `THRESHOLD_PERMANENT` (100) | permanent ban | no timeout |

Every 5 minutes the score of each tracked IP drops by `SCORE_DECAY_AMOUNT` (5).
An IP whose score is back to 0 and that has not been seen for `IP_RETENTION_DURATION`
(24h) is removed from tracking.

The ban is published on the daemon's event bus. The daemon checks the whitelist first
and refuses to ban a whitelisted IP (`[BAN] BLOCKED: <ip> is whitelisted ...`). It then
adds the IP to `blacklist_manual_ipv4/ipv6`.

Optional subnet aggregation for Exim authentication failures
(`LOGINMON_EXIM_SUBNET_*`) ships disabled.

---

## Kernel Objects

### No dedicated kernel objects

LoginMon does not have its own chains, sets, or counters. It produces bans
that land in the **shared manual blacklist infrastructure**:

| Object | Owner | Purpose |
|---|---|---|
| `blacklist_manual_ipv4/ipv6` | Base schema (always present) | Ban enforcement set |
| `input_blacklist_manual_drop` | Base schema (always present) | Drop counter for manual blacklist matches |

These objects are part of the base nftables schema — they exist regardless of
whether LoginMon is enabled. LoginMon writes to them; it does not create them.

### Shared counter attribution problem

`input_blacklist_manual_drop` counts drops from ALL sources that write to the
manual blacklist:

- LoginMon auto-bans (auth brute-force detection)
- Operator manual bans (`nftban ban <ip>`)
- Portscan detector bans

Kernel counters confirm enforcement at the blacklist family level. Attribution
to LoginMon requires journal evidence (`[EVENT] ban: loginmon ...`).
The kernel counter alone **cannot attribute drops to LoginMon specifically**.

### Evidence hierarchy for this module

| Priority | Source | What it proves |
|---|---|---|
| 1 (primary) | Journal events (`[EVENT] ban: loginmon`, `[EVENT] login_failed: loginmon`) | LoginMon-specific detection and ban requests |
| 2 (secondary) | Kernel set presence (`blacklist_manual_ipv4` elements) | Bans exist (shared, not attributable) |
| 3 (tertiary) | Kernel counter (`input_blacklist_manual_drop` > 0) | Family enforcement occurring (non-attributable) |

---

## Configuration

As of v1.237.0. The daemon reads, in order (last value wins):
`conf.d/login/main.conf` → `conf.d/login/scorer.conf` → `conf.d/login/main.conf.local`
→ `conf.d/login/scorer.conf.local` → `/etc/nftban/nftban.conf.local`.
Put changes in a `.local` file. The daemon reads these files when it starts; apply
changes with `systemctl restart nftband` (a reload does not reconfigure LoginMon). As of
v1.240.0 the packaged polkit rule allows this restart for members of the `nftban` group;
editing the files under `/etc/nftban` needs root.

### Keys the daemon applies

| Key | File | Default | Meaning |
|---|---|---|---|
| `LOGIN_ENABLED` | `login/main.conf` | `"true"` | Module on/off. Only the exact value `"true"` enables it. When off, the module does not start and does not ban. |
| `LOGIN_MODE` | `login/main.conf` | `"auto"` | `auto` / `classic` / `suricata` / `hybrid` (see Modes) |
| `THRESHOLD_TEMP_BAN` | `login/scorer.conf` | `"45"` | Score for a temporary ban |
| `THRESHOLD_ESCALATE` | `login/scorer.conf` | `"65"` | Score for an escalated ban |
| `THRESHOLD_PERMANENT` | `login/scorer.conf` | `"100"` | Score for a permanent ban |
| `TEMP_BAN_DURATION` | `login/scorer.conf` | `"15m"` | Length of a temporary ban (Go duration) |
| `SCORE_DECAY_AMOUNT` | `login/scorer.conf` | `"5"` | Points removed from each score every 5 minutes |
| `IP_RETENTION_DURATION` | `login/scorer.conf` | `"24h"` | How long an IP with score 0 stays tracked after its last event |
| `LOGINMON_EXIM_SUBNET_*` | not shipped | aggregation off | Exim subnet aggregation (opt-in) |

### Shipped keys that the daemon does not apply

Changing these has no effect on the daemon's detection or bans in v1.237.0:

| Key(s) | File | What actually happens |
|---|---|---|
| `SSH_FAILED_PASSWORD_SCORE`, `SSH_INVALID_USER_SCORE`, `SSH_PREAUTH_SCORE`, `SSH_TOO_MANY_SCORE`, `SSH_ROOT_ATTEMPT_BONUS`, `DOVECOT_AUTH_FAIL_SCORE`, `POSTFIX_SASL_SCORE`, `EXIM_AUTH_FAIL_SCORE`, `FTP_AUTH_FAIL_SCORE`, `DIRECTADMIN_LOGIN_SCORE`, `CPANEL_LOGIN_SCORE`, `PLESK_LOGIN_SCORE`, `WORDPRESS_XMLRPC_SCORE`, `WORDPRESS_WPLOGIN_SCORE` | `login/scorer.conf` | Parsed, but the detectors use their own built-in point values. |
| `SCORE_DECAY_INTERVAL` | `login/scorer.conf` | Parsed, not applied. Decay runs every 5 minutes. |
| `LOGIN_DEFAULT_BAN_DURATION` | `login/main.conf` | Parsed, not applied. Ban lengths come from the scorer table above. |
| `LOGIN_ACTION_MODE` | `login/main.conf` | Read only by the shell engine (`nftban login run`). Setting `alert` does not stop daemon bans. |
| `LOGIN_WHITELIST_LOCALHOST`, `LOGIN_WHITELIST_PRIVATE` | `login/main.conf` | Read only by the shell engine. Use the NFTBan whitelist (`nftban whitelist add --static <IP>`) to exempt addresses; the daemon checks it before every ban. Without `--static` the entry is lost at the next firewall rebuild, reload or sync. |
| Other `LOGIN_*` keys in `login/main.conf` (`LOGIN_AUTO_*`, `LOGIN_SURICATA_*`, `LOGIN_EVE_FRESHNESS_THRESHOLD`, `LOGIN_BAN_COMMAND`, `LOGIN_BAN_REASON_PREFIX`, `LOGIN_LOG_FILE`) | `login/main.conf` | Read only by the shell engine. |
| All keys in `login/classic.conf`, `login/suricata.conf`, `login/services.conf` (including `LOGIN_SERVICE_*_FAIL_THRESHOLD`, `_FAIL_WINDOW`, `_BAN_SHORT`, `_BAN_LONG`) | `conf.d/login/` | Not read by the daemon. Per-service thresholds and windows do not apply to daemon bans. |

### Login alerts (`conf.d/login_alert.conf`)

`NFTBAN_LOGIN_ALERT_ENABLED` (default `"false"`), `NFTBAN_LOGIN_ALERT_SSH/_SU/_SUDO/_CONSOLE`
and the related keys are login-alert e-mail settings. See
[Communications & Notifications](Communications-and-Notifications). They do not
enable or disable LoginMon detection. Note: `nftban validate` currently reads
`NFTBAN_LOGIN_ALERT_ENABLED` for the LoginMon config axis (see Limitations).

---

## State Model (v1.81)

This module follows the 4-axis model:

- **Config:** ENABLED / DISABLED
- **Structural:** PRESENT (inherited from base manual blacklist infrastructure;
  LoginMon has no dedicated kernel objects)
- **Runtime:** RUNNING / STOPPED / ERROR (daemon required for all module operation)
- **Effective:** ENFORCING / OBSERVING / IDLE (from journal evidence)

### Effective state derivation

| Evidence | Effective state |
|---|---|
| `[EVENT] ban: loginmon` entries in daemon journal | ENFORCING (ban issued) |
| `[EVENT] login_failed: loginmon` entries in journal | OBSERVING (detecting failures, no ban yet) |
| No journal events in observation window | IDLE (NEUTRAL — no auth attacks, valid state) |

**Validator limitation:** the validator always reports LoginMon effective state as
`idle`; it does not count ban or failure events. It does check the journal for module
and source-binding evidence (last 15 minutes) and reports per-source input states.
Real activity is observable via `nftban login stats` (daemon counters) and journal queries.

### Truth table

| Config | Structural | Runtime | Effective | System Contribution |
|---|---|---|---|---|
| DISABLED | — | — | — | skip |
| ENABLED | PRESENT | RUNNING | ENFORCING | PROTECTED |
| ENABLED | PRESENT | RUNNING | OBSERVING | PROTECTED |
| ENABLED | PRESENT | RUNNING | IDLE | IDLE |
| ENABLED | PRESENT | STOPPED | — | DEGRADED (daemon required) |
| ENABLED | PRESENT | RUNNING + binding failure | — | DEGRADED (consistency: source path missing) |

**Note on binding failure:** Source binding status is a consistency/integrity
check, not a runtime axis value. The daemon is RUNNING but one or more log
sources could not be resolved. This is a separate finding from daemon state.

### Daemon stopped behavior

When `nftband` stops:
- **Existing bans persist** — entries in `blacklist_manual_ipv4/ipv6` have
  kernel-managed timeouts and continue enforcing
- **No new bans possible** — detection, scoring, and ban issuance halt entirely
- **System is DEGRADED**, not DOWN — kernel enforcement of existing bans continues

### Source binding failure

If a watcher cannot use its preferred log path:
- `resolved_by=fallback warning=hardcoded_probe` → path taken from a built-in list
- `state=WARN_NO_LOGS` → the service is present but no readable log was found
  (starved source; `nftban health` shows a warning)
- `state=NO_LOGS ... reason=no_<stack>` → the service is not installed (informational)

---

## CLI Commands

Changing commands need administrator privileges.

```bash
nftban login status [--json]   # nftband/LoginMon state, mail sources, Configured/Active mode, configured ban rule, alert settings
nftban login stats [--json]    # From the daemon (IPC): active mode, Suricata detected, tracked IPs,
                               #   detections, bans, escalations, permanent bans, top services
nftban login config [--json]   # Show login monitoring configuration
nftban login logs [N]          # Login alert log, then the last N nftband journal lines
nftban login enable            # LOGIN_ENABLED="true" + SSH login alerts on
nftban login disable           # LOGIN_ENABLED="false" + login alerts off
nftban login restart           # systemctl restart nftband (all daemon modules restart)
nftban login test              # Send a test alert e-mail
nftban login alert-mode        # Show email delivery mode
nftban login alert-mode digest # Select a daily summary
nftban login mode              # Old name of alert-mode (email delivery only)
nftban login digest            # Manage digest reports
```

`nftban login enable` and `disable` write `LOGIN_ENABLED` to
`conf.d/login/main.conf.local` and the alert keys to `conf.d/login_alert.conf.local`.
They do not signal the daemon. Apply the change with a **restart** (allowed for the
`nftban` group by the packaged polkit rule, as of v1.240.0):

```bash
systemctl restart nftband
```

A restart is required: as of v1.237.0 a reload (SIGHUP) refreshes the daemon's
configuration view only and does not reconfigure LoginMon. The hint the commands print
(`systemctl reload nftband 2>/dev/null || systemctl restart nftband`) therefore does not
apply the change, because the reload succeeds and the restart in that line never runs.

`nftban login enable ssh|su|sudo|console|all` (and the same for `disable`) change only
the matching alert keys, except `all`, which also sets `LOGIN_ENABLED`.

Two cases to check after `enable`/`disable`:

- If `/etc/nftban/nftban.conf.local` sets `LOGIN_ENABLED`, both commands refuse and
  change nothing (the shell and the daemon resolve that file in opposite order). Set
  the key in one place by hand.
- **Known issue (v1.237.0, reproduced):** `nftban login disable` writes
  `LOGIN_ENABLED="false"` only when `conf.d/login/main.conf.local` already exists. The
  package does not ship that file, so on a fresh install the command prints
  `✅ Login monitoring disabled`, exits 0, and `LOGIN_ENABLED` stays `"true"`. To
  disable LoginMon, create the file yourself and restart the daemon. Run as root
  (`/etc/nftban/conf.d` is `0750 root:nftban`):

```bash
f=/etc/nftban/conf.d/login/main.conf.local
grep LOGIN_ENABLED "$f"
# if absent: create it with the ownership the CLI uses, then append (last value wins)
test -f "$f" || install -m 0640 -o root -g nftban /dev/null "$f"
echo 'LOGIN_ENABLED="false"' >> "$f"
systemctl restart nftband
journalctl -u nftband --since "2 min ago" | grep "LOGINMON.*disabled in config"
```

---

## Verification (MANDATORY)

```bash
# Check if daemon is running (runtime axis — required)
systemctl is-active nftband
# Expected: "active". If not → LoginMon is non-functional.

# Check that the module started and which sources it bound
journalctl -u nftband | grep -E "LOGINMON.*(resolved_by|disabled in config)" | tail -10
# "resolved_by=distroconf" / "resolved_by=discovery state=OK" = bound
# "warning=hardcoded_probe" = path from the built-in list
# "Module disabled in config" = LOGIN_ENABLED is not "true"

# Check for recent detection events
journalctl -u nftband --since "1 hour ago" | grep "\[EVENT\] login_failed: loginmon" | tail -5
# Events present = OBSERVING. No events = NEUTRAL (not failure).

# Check for recent bans issued by LoginMon
journalctl -u nftband --since "1 hour ago" | grep "\[EVENT\] ban: loginmon" | tail -5
# Events present = ban requested. Refused bans of whitelisted IPs log "[BAN] BLOCKED".

# Check shared manual blacklist set
nft list set ip nftban blacklist_manual_ipv4
# Elements > 0 may include LoginMon bans + operator bans + portscan bans
# Attribution requires journal evidence, not kernel alone

# Check shared counter
nft list counter ip nftban input_blacklist_manual_drop
# Counter > 0 = manual-blacklist-family enforcement (not LoginMon-specific)
# Counter = 0 = NEUTRAL

# Daemon's own view: mode, Suricata detected, detections and bans since start
nftban login stats

# Check module state via validator
nftban validate --json | jq '.modules.loginmon'
# effective is always "idle" — the validator does not count events.
# config comes from NFTBAN_LOGIN_ALERT_ENABLED (see Limitations), not LOGIN_ENABLED.
```

---

## Failure Modes

### DEGRADED: Daemon STOPPED

**Symptom:** Validator reports `runtime: "STOPPED"`.
**Impact:** No new auth failure detection or banning. Existing bans persist.
**Fix:** `systemctl start nftband`

### DEGRADED: Source binding failure

**Symptom:** Journal shows `warning=hardcoded_probe`, `state=WARN_NO_LOGS`, or no
`resolved_by=` line for a service you run.
**Impact:** Some auth sources not monitored. Attackers targeting unmonitored
services (e.g., Dovecot) will not be detected.
**Fix:** Check that the service writes its log where the journal line says, and that
the distro config under `/etc/nftban/distros/` matches the host.

### No SSH events on a host with Suricata

**Symptom:** SSH failures appear in `journalctl -u sshd` but LoginMon logs no
`login_failed` events for them.
Check `nftban login status` for daemon and module status. SSH uses the journal in every mode. Check the SSH service journal and the nftband journal for the same time period.

### Low event volume (not a failure)

1 `login_failed` event per hour on a low-traffic host is normal. This
represents OBSERVING (activity detected), not IDLE. IDLE means zero events
in the observation window.

### Pipeline source reset after daemon restart

After daemon restart, pipeline source counters reset to 0. This is a transient
IDLE state, not DEGRADED. Events begin accumulating as new auth failures occur.

---

## Limitations

- **No dedicated kernel objects.** LoginMon structural presence is inferred
  from base schema sets (always present) + daemon runtime + source bindings.
  The validator cannot verify LoginMon-specific kernel structure independently.
- **Shared enforcement counter.** `input_blacklist_manual_drop` is shared with
  operator manual bans and portscan bans. LoginMon-specific enforcement proof
  requires daemon journal evidence (`[EVENT] ban: loginmon`).
- **Validator effective state is always IDLE.** Real activity is visible via
  `nftban login stats` and journal queries.
- **`nftban login status` also shows alert settings.** Its "Configuration" and
  "Monitoring" lines and the "Email alert threshold" come from `login_alert.conf`
  (email alerts and the legacy `nftban login run` monitor), not from the daemon. As of
  v1.239.2, "Active Mode" is nftband's answer and the "Configured ban rule" comes from
  the files LoginMon reads.
- **Validator config axis reads the alert switch.** As of v1.237.0 `nftban validate`
  takes LoginMon's config state from `NFTBAN_LOGIN_ALERT_ENABLED`
  (`conf.d/login_alert.conf`, default `"false"`), while the daemon runs LoginMon from
  `LOGIN_ENABLED` (default `"true"`). On a default install the validator can report
  LoginMon as disabled while the daemon is detecting and banning. Use the journal
  checks above.
- **Daemon required for everything.** LoginMon cannot function at all without
  `nftband`. Watchers, parsing, scoring, and ban issuance all require the daemon.
- **Log path dependency.** If an authentication log is moved or its format changes,
  LoginMon loses visibility of that source. Custom log locations need a matching
  distro config.
- **Many shipped keys are not applied** by the daemon (see Configuration).

### As of v1.238.4

The following changes are merged on main for v1.238.4 and are **not** part of any released
version:

- `wp-login.php`: only credential posts score; password-reset, registration, logout and
  similar actions do not. A confirmed successful login (WordPress, SSH, DirectAdmin,
  Roundcube, Dovecot) clears the IP's score; it does not lift or shorten an existing ban.

Also merged for v1.238.4 (#1497): help text, config schema and shipped config comments that
state which login keys the daemon applies.

Also as of v1.238.4 (#1500):
- `nftban login enable` / `disable` write `LOGIN_ENABLED`, creating
  `conf.d/login/main.conf.local` when it does not exist.
- They restart `nftband` (a reload does not apply module changes) and report success only
  when `nftband` confirms the module state.
- With `nftband` stopped, `disable` saves the setting and `enable` fails.
- Existing bans are not changed by either command.

---

**Validation (v1.240.0 statements):** the restart permission and the file modes were read in the v1.240.0 source; not run on a host for this page. Whitelist lifetimes: NFTBan v1.240.0, Debian 13, root console, IPv4 and IPv6, 2026-12-22: an entry added without `--static` was gone from the kernel set after `nftban sync`, `nftban firewall reload`, `nftban firewall rebuild` and a reboot; an entry added with `--static` stayed. Other distributions: not yet verified.
