# Community Statistics and Consent

> **Unreleased (v1.238).** Described from main `f98c7852` (2026-11-25). Not part of any released
> version.

NFTBan can send two kinds of anonymous usage reports. Both are **off unless you opt in**, and both are
controlled by the same consent setting.

| | Installation result report | Daily community statistics |
|---|---|---|
| When | once: by the first DEB or RPM installation or upgrade that runs with consent (a marker file prevents repeats) | once a day, by `nftban-community-stats.timer` (daily, up to 30 min random delay) |
| Sent only if | `COMMUNITY_STATS_ENABLED=yes` | `COMMUNITY_STATS_ENABLED=yes` |
| Identifier | none by default; `node_id` only if `COMMUNITY_STATS_ANONYMIZE=no` | `anonymous_install_id` (random, created at opt-in) |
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

**Fields:** `event` (`install_result`), `version`, `distro`, `arch`, `package_type` (`deb` or `rpm`),
`health_state` (the firewall protection verdict) and `timestamp`.

**Identifier:** `COMMUNITY_STATS_ANONYMIZE` decides whether the payload carries one. With the default
(`yes`) there is no identifier field. With `no` the payload adds `node_id`, the random participant id
from opt-in (`nftban_pro.sh:1160-1231`).

See also [Installation Guide › Installation result report](Installation-Guide#installation-result-report-unreleased-v1238).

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

**Identifier:** `anonymous_install_id`, the random participant id created at opt-in. It is not derived
from the machine. Successive reports remain linkable while the same id is reused.
`COMMUNITY_STATS_ANONYMIZE` does not change the daily report.

**Not sent:** addresses, host names, bans, configuration values, credentials.

---

## Both reports

- Transport is HTTPS. The receiving server sees the source IP address of the connection; that address
  is not a field of either payload.
- Neither report is needed for NFTBan to work.
