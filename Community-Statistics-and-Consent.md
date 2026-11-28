# Community Statistics and Consent

> **Unreleased (v1.238.3).** Described from the v1.238.3 release commit `dcfe7b5f` (2026-11-28).
> Not part of any released version until v1.238.3 is published. In v1.237.0 and earlier, an RPM
> installation or upgrade attempts to send the one-time installation result report without asking for
> consent; see [What changes from v1.237.0](#what-changes-from-v12370) below.

NFTBan can send two kinds of anonymous usage reports. Both are **off unless you opt in**, and both are
controlled by the same consent setting.

| | Installation result report | Daily community statistics |
|---|---|---|
| When | once: by the first DEB or RPM installation or upgrade that runs with consent (a marker file prevents repeats) | once a day, by `nftban-community-stats.timer` (daily, up to 30 min random delay) |
| Sent only if | `COMMUNITY_STATS_ENABLED=yes` | `COMMUNITY_STATS_ENABLED=yes` |
| Identifier | none by default; `node_id` only if `COMMUNITY_STATS_ANONYMIZE=no` and a participant ID is configured | `anonymous_install_id` (random, created at opt-in), always, regardless of `COMMUNITY_STATS_ANONYMIZE` |
| Destination | `https://pro.nftban.com/api/v1/install-result` | `https://stats.nftban.com/api/v1/community` |

All settings live in `/etc/nftban/conf.d/community_stats.conf`.

---

## Consent

- `COMMUNITY_STATS_ENABLED=yes` is the consent. Any other value, an empty value, a missing file, an
  unreadable file or a symlinked file means **no consent**. When COMMUNITY_STATS_ENABLED is not set to
  yes, the installer neither writes nor sends an installation result report, and the daily submission
  sends nothing (`cli/lib/nftban/lib/nftban_pro.sh:1160-1162` installation report, `:1086` daily
  submission).
- Give or withdraw consent with `nftban pro community enable` / `nftban pro community disable`.
  `enable` creates the random participant id (`COMMUNITY_STATS_ID`, a UUID from the kernel's random
  source, not derived from the machine) and asks for confirmation.
- `nftban pro community status` shows the current setting; `nftban pro community show` prints exactly the
  daily payload that would be sent.
- For unattended installations, create `conf.d/community_stats.conf` with the setting before installing.

---

## Installation result report

Sent once, with consent only: the first installation or upgrade that runs with consent writes a marker file (`/var/lib/nftban/pro/install_result_sent`, even if the send failed), and later runs do not send again (`nftban_pro.sh:1147,1165,1218`). A failed send does not fail the installation.

**Fields:** `event` (`install_result`), `version`, `distro`, `arch`, `package_type` (`deb`, `rpm`, or
`unknown`; `nftban_pro.sh:1186-1190`), `health_state` (the firewall protection verdict) and `timestamp`.

**Identifier:** by default the report contains no installation identifier. If
`COMMUNITY_STATS_ANONYMIZE=no` and a community participant ID is configured, the report includes that
ID as `node_id` (`nftban_pro.sh:1173-1174,1204`).

See also [Installation Guide › Installation result report](Installation-Guide#installation-result-report-unreleased-v12383).

---

## Daily community statistics

Sent by `nftban-community-stats.timer` (`nftban pro community submit`), with consent only
(`nftban_pro.sh:1076-1100`).

**Fields (schema 3; `nftban_pro.sh:910-1075`):**
- NFTBan version and package type;
- platform: OS family, distribution and version, kernel major.minor, architecture, CPU-count bucket,
  RAM bucket, whether it runs in a container;
- per-module state classes (DDoS, PortScan, LoginMon, GeoBan, feeds, BotGuard, BotScan, Suricata, RBL,
  DNS tunnel, communication, watchdog, metrics, API);
- health summary from the validator: overall status and the number of OK / warning / degraded / fatal
  checks, whether the daemon is active and the nftban table present, the number of failed NFTBan units,
  and the age bucket of the last validation;
- whether alerting, the API, metrics, RBL monitoring and Suricata are configured (classes, not values).

**Identifier:** the daily submission uses the schema 3 field `anonymous_install_id`: the random
participant ID created at opt-in (`COMMUNITY_STATS_ID`), not derived from the machine
(`nftban_pro.sh:950,1043`). It is sent **regardless of `COMMUNITY_STATS_ANONYMIZE`**, which applies only
to the installation result report. Successive daily submissions with the same ID can therefore be linked
to each other.

**Not sent:** addresses, host names, bans, configuration values, credentials.

---

## Both reports

- Transport is HTTPS. The receiving server sees the source IP address of the connection; that address
  is not a field of either payload.
- Neither report is needed for NFTBan to work.

## What changes from v1.237.0

In NFTBan v1.237.0, an RPM installation or upgrade attempts to send a one-time installation result
report without asking for consent. The report includes an installation identifier, NFTBan version,
distribution, architecture, package type, firewall protection verdict and timestamp. Daily community
statistics are sent only after opt-in (`COMMUNITY_STATS_ENABLED=yes`).

As of v1.238.3, the installation result report is also sent only with consent
(`COMMUNITY_STATS_ENABLED=yes`), as described above.
