# Known Limitations & Validation Scope

> Type: Verification & Trust
> Scope: What the validator can and cannot observe, per module
> Since: v1.82.x (4-axis model), updated for v1.83.0
> Terminology: [Glossary & Vocabulary](Glossary-and-Vocabulary)

---

## Purpose

This page documents what the Go validator (`nftban validate`) can observe
and what it cannot. Every limitation listed here is a known boundary of the
current validation model — not a bug, not a planned fix, not a promise.

Operators must understand these boundaries to correctly interpret health
output. When the validator reports IDLE for a module, it may mean "no evidence
available to the validator" rather than "module is inactive."

For the health derivation logic, see [Health Model](Health-Model).
For term definitions, see [Glossary](Glossary-and-Vocabulary).
For per-module behavioral details, see: [DDoS](DDoS-Protection) | [Portscan](Portscan-Detection) | [BotGuard](BotGuard) | [LoginMon](Login-Monitoring) | [Blacklist](Blacklist-and-Threat-Intelligence).

---

## Validation Model Boundaries

The Go validator operates as a **point-in-time kernel snapshot tool**:

| What it reads | What it does NOT read |
|---|---|
| `nft -j list ruleset` (full kernel state) | Journal/log events |
| `nft -j list set` (per-set element counts) | Historical event patterns |
| `systemctl is-active` (daemon state) | Daemon internal module state |
| Config files (operator intent) | Runtime daemon memory |
| Named counter values | Meter contents (dynamic sets) |

**Consequence:** Any evidence that requires journal queries, log parsing,
or daemon IPC is outside the **core validator binary's** scope, so modules that
depend on those sources have limited *validator-axis* reporting.

> **This is a boundary of `nftban validate`, not of NFTBan health overall.**
> The broader health model incorporates **bounded runtime and source-visibility
> evidence** through separate surfaces where implemented — for example module
> health checks, BotScan consumer-status and durable ban-evidence, and
> LoginMon source-visibility / heartbeat signals. "Outside the validator's
> scope" therefore does **not** mean "invisible to NFTBan." Keep three things
> distinct: kernel enforcement truth (validator), bounded detector/runtime
> evidence (module surfaces), and configuration intent.

---

## Per-Module Validation Scope

### DDoS

| What validator CAN see | What validator CANNOT see |
|---|---|
| 4 helper chains exist (structural) | Per-chain packet traversal count |
| 5 named counters with values (enforcement) | Meter contents (per-IP rate state) |
| Config ENABLED/DISABLED | Which specific IPs are rate-limited |
| Counter > 0 = ENFORCING | Whether enforcement was correct/proportional |

**Known limitations:**
- IPv6 DDoS chain validation is incomplete — validator checks IPv4 chains
  only. IPv6 chains are structurally identical but not independently verified
  by the module evaluator. (Per-family structural validation catches missing
  chains at a broader level.)
- Jump rule verification is not performed per module — the validator confirms
  chain existence but does not verify that the input chain contains the
  corresponding jump rule for each DDoS helper chain.
- No per-chain packet counter exists — individual chain traversal
  (ddos_sanity vs ddos_protection) is not measurable.

**Impact on health reporting:** DDoS enforcement evidence is strong (dedicated
counters). The IPv6 gap is low-risk because per-family validation provides
a broader structural safety net.

---

### Portscan

| What validator CAN see | What validator CANNOT see |
|---|---|
| Chain exists (structural) | Whether the chain is logging traffic |
| Config ENABLED/DISABLED | Detection events in kernel log |
| Jump rule exists (structural) | Classic detector ban decisions |

**Known limitations:**
- **No dedicated kernel counter.** This is the primary evidence gap. The
  validator cannot prove portscan enforcement from kernel alone. Effective
  state is reported as IDLE due to lack of observable evidence — this
  represents "no measurable activity," not confirmed inactivity.
- IPv6 chain validation incomplete (same as DDoS).
- Jump rule verification not performed per module.
- Bans issued by the portscan detector land in the shared manual blacklist
  set and are counted by `input_blacklist_manual_drop` (shared with operator
  bans and LoginMon). The validator cannot attribute drops to portscan.

**Impact on health reporting:** Portscan can only contribute structural
evidence. The module's contribution to overall system health depends entirely
on other modules' evidence.

---

### BotGuard

| What validator CAN see | What validator CANNOT see |
|---|---|
| 6 classification sets exist (structural) | Scoring algorithm decisions |
| Set element counts (enforcement/observation) | Whether classification is correct |
| Chain exists + jump exists (structural) | Whether jump is reachable (shadowing) |
| Daemon is RUNNING (runtime) | Whether BotGuard module is registered in daemon |
| Config ENABLED/DISABLED | HTTP traffic volume reaching the chain |

**Known limitations:**
- **No dedicated named counter.** BotGuard enforcement evidence comes from
  set population (ban/grey/emergency sets > 0 elements), not from a
  `botguard_drop` counter. The chain uses inline counters referencing
  `total_input_drop` which is a shared aggregate.
- **Jump shadowing detection is best-effort.** The validator checks jump
  presence but does not perform full rule-order analysis to determine if an
  earlier accept rule shadows the BotGuard jump. Shadowing would make
  BotGuard structurally present but functionally unreachable.
- **Module registration not checked.** The validator verifies that `nftband`
  is RUNNING but does not check the daemon journal for `[EVENT] module_start:
  botguard`. If the daemon starts but BotGuard module fails to register,
  the validator reports RUNNING (runtime axis passes) but no new
  classifications occur.
- **Residual state not surfaced as informational.** When BotGuard is DISABLED
  but sets/chain persist in kernel, the validator reports `config: "disabled"`
  only. It does not note that kernel objects still exist (valid residual).

**Impact on health reporting:** BotGuard evidence is strong when the daemon
is running and sets are populated. The module registration gap means a
daemon-running-but-module-failed scenario is not detected by the validator.

---

### LoginMon

| What validator CAN see | What validator CANNOT see |
|---|---|
| Daemon is RUNNING (runtime) | Auth failure detection events |
| Config ENABLED/DISABLED — from `NFTBAN_LOGIN_ALERT_ENABLED`, not the daemon's `LOGIN_ENABLED` (as of v1.237.0) | `[EVENT] login_failed: loginmon` journal entries |
| Base manual blacklist set exists (inherited) | `[EVENT] ban: loginmon` journal entries |
| Module start / heartbeat and `resolved_by=` lines in the last 15 min (VAL-LOGINMON-001 if missing) | Whether every source you run is bound |
| Per-source input state from `[LOGINMON] <src>: state=...` lines | — |

**Known limitations:**
- **Validator effective state defaults to IDLE.** The validator does not count
  ENFORCING (`[EVENT] ban: loginmon`) or OBSERVING (`[EVENT] login_failed: loginmon`)
  events. This is a limitation of the validator, not a statement about actual
  module activity.
- **Config axis reads the alert switch.** As of v1.237.0 the validator reads
  `NFTBAN_LOGIN_ALERT_ENABLED` (`conf.d/login_alert.conf`, default `"false"`). The
  daemon runs LoginMon from `LOGIN_ENABLED` (`conf.d/login/main.conf`, default
  `"true"`). A default install can therefore show LoginMon as disabled while it bans.
- **Source binding checked only in aggregate.** The validator looks for any
  `resolved_by=` line and a module start or heartbeat line in the last 15 minutes,
  and reads per-source `state=` lines. It does not check that each service you run
  has a bound watcher.
- **Shared enforcement counter.** `input_blacklist_manual_drop` is shared
  with operator manual bans and portscan detector bans. The validator
  correctly avoids reading this counter for LoginMon attribution, but this
  means LoginMon enforcement is provable only through journal evidence
  (which the validator does not read).
- **CLI shows richer data than validator.** `nftban login stats` displays the
  daemon's detection and ban counters. `nftban health truth`
  shows IDLE for LoginMon effective state. Both are correct in their respective
  scopes, but the difference can be confusing.

**Impact on health reporting:** LoginMon is the module with the largest gap
between actual enforcement activity and validator-reported state. On a host
with active brute-force detection and banning, the validator still reports
LoginMon as IDLE. Operators should use `nftban login stats` for LoginMon-
specific evidence and treat the validator's IDLE as "no validator-observable
evidence," not "module inactive."

---

### Blacklist & Threat Intelligence

| What validator CAN see | What validator CANNOT see |
|---|---|
| Manual set exists + element count | Which source added each entry |
| Manual set PRIMED (elements > 0) | Whether drops are LoginMon vs operator vs portscan |
| Enabled feeds + data file age (7 days) | Feed download success/failure, kernel load |
| GeoIP database file exists + size | GeoIP database content freshness (45-day check partial) |
| GeoBan ENABLED/DISABLED | Whether geoban ranges are actually in the shared set |

**Known limitations:**
- **Manual blacklist ENFORCING is not observable.** The validator reads element
  count via `countSetElements()` but does not read the
  `input_blacklist_manual_drop` counter. When elements > 0 and drops > 0,
  the spec says ENFORCING — but the validator reports PRIMED because it only
  checks elements, not drops. This is the highest-priority evidence gap across
  all modules.
- **Feed sync success not validated.** As of v1.237.0 the validator reports the feeds
  sub-state from per-feed enablement (`FEED_<NAME>_ENABLED`) and the age of the
  enabled feeds' data files: `loaded` when at least one is newer than 7 days,
  otherwise `stale`. It does not read the master switch, does not check the last
  download result, and does not verify that feed data reached the kernel set. A
  failed download is visible only after 7 days (as `stale`).
- **GeoIP freshness only partially validated.** The validator checks database
  file existence and non-zero size, but does not check mtime against the
  45-day freshness threshold defined in the spec. A database older than 45
  days is reported as LOADED instead of STALE.
- **Shared counter attribution impossible.** `input_blacklist_drop` is shared
  between feeds and geoban. `input_blacklist_manual_drop` is shared between
  operator bans, LoginMon, and portscan. Per-source attribution requires
  daemon journal evidence (ban log CLASS field).

**Impact on health reporting:** The manual blacklist ENFORCING gap (GAP-BL1)
affects every host with active bans. Operators see PRIMED when kernel is
actively dropping traffic. Feed sync failure goes undetected. These are the
most impactful limitations in the current validation model.

---

## Summary: Evidence Strength by Module

| Module | Evidence type | Validator coverage | Gap severity |
|---|---|---|---|
| DDoS | Dedicated counters | Strong (5 counters read) | LOW (IPv6 gap) |
| BotGuard | Dedicated sets | Strong (6 sets queried) | LOW-MEDIUM (registration gap) |
| Portscan | Structure only | Weak (no counter) | LOW (documented, advisory module) |
| LoginMon | Journal + shared sets | Minimal (IDLE always) | MEDIUM (journal outside scope) |
| Blacklist (manual) | Dedicated set + counter | Partial (counter not read) | HIGH (ENFORCING unreachable) |
| Blacklist (feeds) | Per-feed enablement + data file age | Weak (download and kernel load not verified) | MEDIUM |
| Blacklist (geoban) | Config + DB file | Partial (freshness incomplete) | MEDIUM |

---

## Operator Guidance

### When health says IDLE but you expect enforcement

1. Check `nftban login stats` for LoginMon — daemon counters show real activity
2. Check `nft list counter ip nftban input_blacklist_manual_drop` — counter > 0 proves enforcement even when validator reports PRIMED
3. Check `nft list counter ip nftban input_syn_rate_exceeded` — DDoS counters are the most reliable evidence

### When health says PRIMED but traffic is being dropped

Manual blacklist PRIMED means entries exist but the validator did not read the
drop counter. Check the counter directly:
```bash
nft list counter ip nftban input_blacklist_manual_drop
# packets > 0 = enforcement is happening (validator gap, not system gap)
```

### When health says PROTECTED but a module is IDLE

IDLE means the validator found no evidence for that specific module. The system
is PROTECTED because other modules provide enforcement evidence. IDLE is not
an error — it is neutral.

---

## Suricata alert input (as of v1.237.0)

On hosts where PortScan or LoginMon run in Suricata mode, NFTBan reads Suricata
alerts from `/var/log/nftban/suricata/eve-alerts.json`. Suricata is an external IDS;
NFTBan does not install or configure it.

**DDoS suricata mode does not detect.** Nothing in NFTBan consumes DDoS alerts from
Suricata: `DDOS_MODE=suricata` places the block rule, but no DDoS detection runs on
that path (v1.237.0 and v1.238.4). Use `classic` or `auto`. In v1.237.0,
`auto` switched DDoS to suricata mode once Suricata became available and removed the
classic DDoS rules. As of v1.238.4 (#1531): `auto` keeps classic, and an explicit
`DDOS_MODE=suricata` shows a warning in `nftban ddos status`, `nftban ddos mode` and
`nftban status`. See [DDoS Protection › Mode selection](DDoS-Protection#mode-selection-v12384).

- Bans already in the kernel sets stay enforced until their timeout.
- If the alert file is missing or stops being written, new Suricata-driven
  detections stop.
- The package does not create or rotate this file. A logrotate template ships at
  `/etc/nftban/templates/nftban-suricata.logrotate` but is not installed into
  `/etc/logrotate.d/`.
- Do not assume that rotating the file by hand with `copytruncate` keeps detection
  working; this has not been verified.

A repair of the alert reader, writer and rotation is planned for a later release
(planned, not released).

---

## As of v1.238.4: fixes and open items

v1.238.0, v1.238.1, v1.238.2 and v1.238.3 were not published; v1.238.4 contains their changes. The
v1.238.1 items below were found in the acceptance of the v1.238.1 candidate.

**Fixed:**
- **Boot content on EL9/EL10 Enforcing (#1533).** The nft probes read nft's output
  through a pipe and write no capture file, so `nftban-boot-content.service` can read
  the ruleset and load the durable bans and whitelist at boot. See
  [BotGuard › DEGRADED after a reboot](BotGuard#degraded-after-a-reboot-on-el9el10-with-selinux-enforcing).
- **PortScan classic on EL9/EL10 Enforcing (#1534).** The event log is best-effort: a
  failed event record gives one warning per cycle and detection continues. See
  [Portscan Detection › Classic cycle stopped by the event log](Portscan-Detection#classic-cycle-stopped-by-the-event-log-el9el10-enforcing).
- **`nftban firewall rebuild` (#1536).** A failed DDoS or PortScan re-apply is named in
  the final status line ("module re-apply FAILED: …") and an operator rebuild exits
  with status 1 (`REBUILD INCOMPLETE`); installer and `update apply` rebuilds keep exit
  status 0 and their record. See
  [CLI Commands › firewall rebuild](CLI-Commands-Reference#nftban-firewall-rebuild).

- **Final drop log (#1537).** In v1.237.0 the final input drop rule logged every
  dropped packet before `limit rate 10/minute` was evaluated, so the limit did not cap
  the log. The limit now comes before the log statement in every shipped ruleset; the
  counter still counts every dropped packet, and the drop itself is unchanged.
- **Suricata PortScan repeated bans for one alert (#1538).** In v1.237.0 the reader saved
  its EVE read position only on disable, so each cycle acted on the same alerts again.
  It now acts on each alert once and keeps the read position across cycles and restarts.
  On the first cycle after the upgrade it starts at the end of the EVE file.
- **PortScan with Suricata installed at `/usr/sbin/suricata`, and the mode switch (#1535).**
  The Suricata binary is found at the configured path, the default path or through
  `PATH`. When `PORTSCAN_MODE=suricata` is set while Suricata is not ready, PortScan keeps
  `classic`: `nftban portscan mode show` reports `Configured: suricata / Effective:
  classic`, and a warning says the mode transition is incomplete. DDoS is unchanged.
- **PortScan stealth aggregate re-banned from old evidence (#1540).** The aggregate, run
  every 15 minutes, now uses a 24-hour window on both event sources and counts only
  events newer than the address's last PortScan ban. An operator unban holds until new
  scan activity appears.
- **LoginMon with a persistent journal under SELinux Enforcing (#1539).** The
  journal follower was denied the inotify watch on `/var/log/journal` and saw no new
  lines. Policy module 1.2.5 adds `logging_watch_generic_log_dirs(nftband_t)`.
- **Host addresses accepted as trusted incoming sources (#1542).** Addresses
  NFTBan records because the host owns them (`whitelist.d/00-system.conf`,
  `00-system-ip.conf`) still cannot be banned, but they are no longer added to
  `whitelist_ipv4`/`whitelist_ipv6`, which INPUT accepts before other checks. Localhost,
  admin session, SSH client, `whitelistme` and operator entries are unchanged. See
  [Whitelist and host addresses](#host-addresses-and-the-whitelist-v12383).

- **SELinux policy module on EL10 (v1.238.4).** v1.238.2 was built as a draft and not published:
  its release acceptance found that the policy module did not load on an EL10 host (Rocky Linux 10.1,
  selinux-policy 42.1.18). The module was built against a newer EL10 policy, in which
  `corecmd_exec_bin()` adds an attribute that older policies do not have. The package hid the error.
  The upgrade then ended in `FAILED_REBUILD` and the firewall was not activated. v1.237.0 behaves the
  same on such a host. As of v1.238.4 the module loads on all EL10 policies, and a failed load
  prints a warning. Check with `semodule -l | grep nftban`.

- **`nftban firewall rebuild` reported DEGRADED (v1.238.4).** v1.238.3 was built as a draft and not
  published: on every host that records its own addresses, an operator rebuild ended with exit status 1
  and "whitelist did not converge", although the kernel sets were correct. As of v1.238.4 the check
  expects only the entries that are loaded into the whitelist sets.

- **`nftban flush whitelist` can leave the whitelist sets empty (open, v1.239).** Run without an SSH
  session variable (through `sudo`, from the console or from automation), the command stops after
  emptying the sets. It also restores only part of the system whitelist: localhost is not restored.
  The whitelist files are not changed. After `nftban flush whitelist`, run `nftban firewall rebuild`,
  which loads the whitelist from `/etc/nftban/whitelist.d/` again. The same behaviour is in v1.237.0.

*v1.238.4 release acceptance (2026-11-29): package upgrade on Rocky Linux 9 and 10 (SELinux enforcing) and
Ubuntu 24.04; rebuild, reboot persistence, host-address protection and a fresh admin SSH connection pass.*

### Host addresses and the whitelist (v1.238.4)

As of v1.238.4, a whitelist entry has one of two meanings, decided by where it came from:

| Origin | Cannot be banned | INPUT whitelist accept |
|---|---|---|
| Recorded by NFTBan because the host owns the address (interface, public IPv4/IPv6, default-route source) | yes | no |
| Localhost, admin session, SSH client, `nftban whitelist whitelistme`, any operator file such as `99-manual.conf` | yes | yes |
| Both | yes | yes, for as long as the explicit entry lasts |

Traffic that arrives with one of the host's own addresses as source is handled by the
normal rules. To accept such traffic (for example hairpin NAT that keeps the public
address as source), add the address to `whitelist.d/99-manual.conf`.

## As of v1.238.4: credential exposure in earlier releases

In the releases listed below, a credential could become readable by other local users of the
host, or by anyone who reads its logs, when the related feature is in use. v1.238.4 removes
these paths.

| Credential | Where it was exposed | Releases affected (from the code) | Exposure observed at run time | Condition |
|---|---|---|---|---|
| MaxMind licence key | In the error message of a failed GeoIP database download: the full download address, including `license_key=…`, was printed to the terminal and, for the weekly update, to the journal of `nftban-core-geoip.service`. | v1.0.27 through v1.237.0 | v1.237.0: written to the journal (the released binary, with a test key) | MaxMind is the GeoIP source and a download fails |
| Portal API key | On the command line of the `curl` process that sends each portal export (`Authorization: Bearer …`): local users with permission to inspect that process's arguments could read the credential while the request was running. | v1.15.0 through v1.237.0 | v1.237.0: the `curl` arguments, recorded in a test of the scripts with test credentials | Portal export is enabled (off by default) |
| Pro token | On the command line of the `curl` processes for Pro enrolment, licence checks and inventory submission: local users with permission to inspect that process's arguments could read the credential while the request was running. | v1.0.28 through v1.237.0 | v1.237.0: the `curl` arguments of the licence check, recorded in a test of the scripts with test credentials; enrolment and inventory submission were not tested end to end | The host is enrolled in NFTBan Pro |

"Releases affected (from the code)" starts at the first release whose code puts the
credential in that place. Run-time exposure was observed for v1.237.0 only, with test
credentials; for earlier releases it is not confirmed at run time.

v1.238.4: the MaxMind key is removed from download error messages; the portal API key and the
Pro token are passed to `curl` in a temporary file readable only by its owner, never on the
command line; the portal export refuses non-`https` addresses (#1504).

**Recommended after upgrading.** Rotate a credential if the host ran an affected release
with that feature in use, and either untrusted local users had access or the journal or
logs were shared (support bundles, central logging). Upgrade first, then rotate;
otherwise the new key can be exposed the same way.

1. **MaxMind:** check for exposure with
   `journalctl -u nftban-core-geoip.service | grep -c license_key=` (prints a count, not
   the key). If the count is above 0, or you are unsure: create a new licence key in the
   MaxMind account, set it as root with `nftban geoip config set-key <new key>`, revoke the
   old key, then rotate or vacuum the journal if it is retained or shipped.
2. **Portal API key:** if the portal was enabled on a host with other local users, issue
   a new key on the receiving portal, update `NFTBAN_PORTAL_API_KEY`, and revoke the old
   key.
3. **Pro token:** if the host is enrolled in Pro and has other local users, re-issue the
   token at pro.nftban.com, run `nftban pro enroll` again, and revoke the old token.

---

## Lifecycle and Installer Boundaries

These are boundaries of the install/update/rebuild lifecycle rather than of the
validator. Each is labelled with the releases it applies to: **v1.229.11 and earlier**,
or **as of v1.229.12** (which includes v1.237.0).

### A rebuild that never returns is not bounded

The firewall rebuild subprocess runs on `context.Background()`, so the installer's
global deadline cannot terminate it, and no scriptlet or systemd unit wraps the
installer itself.

**NFTBan has no progress-aware supervision and cannot currently distinguish a long
rebuild from a hung one.** A support bundle can show you a rebuild that started and
never ended (reported as `DANGLING`); it cannot tell you whether that rebuild is still
making progress. This is a known GA backlog item, deliberately not "solved" by raising a
wall-clock timeout — that would only convert a long incident into a longer one.

### Deadline attribution names the phase that ran, not the phase that failed

The installer tests deadline expiry when **entering** a phase, so a phase named in a
timeout context may be one that never started. `NOT_STARTED` is not `FAILED`.

- **As of v1.229.12** the error names the phase that actually ran —
  `deadline expired after phase Switch; phase Configure was not entered`. The underlying
  entering-phase property is unchanged; only the attribution improved.
- **On v1.229.11 and earlier** the error names the phase being entered, which can
  attribute a timeout to a phase that never executed.

### A terminal verdict is not a statement about protection

An installer run can report a terminal failure while the firewall is healthy and
enforcing. The run verdict and the live protection state are independent observations.
Check protection directly (`nft list tables`, `systemctl is-active nftables nftband`,
`nftban health`) rather than inferring it from the verdict.

### Chain count is weak evidence

The base topology is `input`, `forward`, `output` **per family**. Rely on that structural
statement rather than on the resulting count of six, which is a consequence of it and is
not pinned by a regression test. Protection-module chains are contributed separately
during module re-apply, by invocations that run **outside** the atomic ruleset
transaction. A count alone cannot say which protections are absent — use the chain
**identities** in `incident/chain_inventory.txt` from a support bundle.

### Rollback contains, it does not diagnose

A successful rollback means the failed candidate state was rejected and the prior
protection state was restored. It does **not** mean the initiating cause has been
identified.

See [Support Bundle & Incident Diagnostics](Support-Bundle-and-Incident-Diagnostics).

---

## Verification (MANDATORY)

```bash
# Check what validator sees vs what kernel proves
nftban validate --json | jq '.modules'
# Compare with direct kernel queries:
nft list counter ip nftban input_blacklist_manual_drop
nft list counter ip nftban input_syn_rate_exceeded
nft list set ip nftban http_bot_ban

# Check for validator blind spots
nftban login stats           # Daemon detection and ban counters the validator cannot see
nftban portscan history      # Shows detection events validator cannot see
```

---

**Validation:** the command names `whitelist whitelistme` and `geoip config set-key` were compared with the v1.240.0 source, 2026-12-22. Both commands on a host: not yet verified for v1.240.0.
