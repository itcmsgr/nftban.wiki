# Audit Reports and Compliance

> Type: Operator / Auditor Reference · Last reviewed for terminology: v1.220.1
> Terminology: [Glossary & Vocabulary](Glossary-and-Vocabulary) · Access model: [Security Architecture](Security-Architecture)

NFTBan produces operator- and auditor-facing reports. This page inventories them,
documents the **auditor access model** (the `nftban-auditor` group and its Polkit rule)
and what it allows today, and states what each report does and does **not** prove.

## Report inventory

| Report | Supported command | Output | Location | Privilege | Audience |
|--------|-------------------|--------|----------|-----------|----------|
| Four-axis health | `nftban health` / `nftban health --json` | text / JSON | stdout + `health_status.cache` | read | operator/auditor |
| Kernel/schema validation | `nftban validate` / `nftban validate --json` (impl: `/usr/lib/nftban/bin/nftban-validate`) | text / JSON | stdout | read | operator/auditor |
| FHS compliance | `nftban fhs` (text), `nftban fhs json`, `nftban fhs html-report` | text / JSON / HTML | stdout; HTML report file path is printed by the command | read | auditor |
| Permissions/ownership audit | (permissions subsystem) | text | `/var/log/nftban/permissions_audit.log` | read (root-owned) | auditor |
| Module / stats report | `nftban report` | HTML / text | `/var/log/nftban/reports/` (`NFTBAN_REPORTS_DIR`, since v1.228.5) | read | operator/auditor |
| Feed / GeoIP freshness | `nftban feeds …` / `nftban status` | text | stdout | read | operator |
| RBL report | `nftban rbl status` / `nftban rbl server check` | text | stdout | read (observe-only) | operator |
| Watchdog / resource | `nftban health` + `/var/lib/nftban/reports/watchdog/` | json | reports/watchdog | read | operator |
| Metrics / export | `nftban stats` / Prometheus textfile | text / prom | `/var/lib/nftban/metrics/` | read | operator |
| Support bundle | `nftban support …` | archive | operator-chosen path | root (collects system state) | maintainer |

> Command/path rule: the supported `nftban …` command is primary; the internal
> binary (`/usr/lib/nftban/bin/nftban-validate`) is shown only as the
> implementation, never as the normal command.

## Auditor workflow (as of v1.240.0)

**An account that is only in `nftban-auditor` cannot run the `nftban` CLI.**
`/usr/sbin/nftban` is `0750 root:nftban`, so the shell refuses to execute it
(`Permission denied`) before any NFTBan or Polkit check runs. A read-only CLI path for
auditors is not provided yet.

What the `nftban-auditor` group gives today:
- `systemctl` queries on NFTBan units (`status`, `show`, `is-active`, `is-enabled`,
  `is-failed`, `list-units`, `list-unit-files`), allowed by `20-nftban-auditor.rules`;
- read access to `/etc/nftban`, `/var/log/nftban` and `/var/lib/nftban` through ACLs,
  **only after** root has run `nftban health fix permissions`, which sets them. Without
  them, `nftban health` warns `missing auditor ACL`.

Until a read-only CLI path exists, an operator (`nftban` group) or root runs the reports
in the table above and hands the output to the auditor.

**Role model:**
- `nftban` → operator role (runs the CLI; Polkit allows start/stop/restart/reload of
  allowlisted NFTBan units)
- `nftban-auditor` → read-only role (the access listed above)

## Negative tests (validate the boundary)

Run these as the auditor identity (login session, or `runuser -u <auditor-user> --` from
root). Do not test as root and infer that the auditor role works.

```bash
nftban version                    # expected as of v1.240.0: Permission denied (no CLI access)
systemctl is-active nftband       # expected: active (query allowed)
systemctl start nftband.service   # expected: Access denied (explicit NO in 20-nftban-auditor.rules)
```

## Report evidence boundaries (what each proves / does not prove)

- **FHS report** proves path/owner/mode consistency vs the FHS spec — **not** absence of compromise.
- **Validator report** proves observed kernel structure + health interpretation — **not** historical attack effectiveness.
- **RBL report** proves queried DNSBL results — **not** mail deliverability.
- **Communication report** (delivery log) proves attempted delivery / accepted transport handoff — **not** inbox placement.
- **Permissions/audit log** proves recorded actions/state — **not** complete host integrity.

## Retention & integrity

Generated reports live under `/var/log/nftban/reports/` (since v1.228.5). The
`/var/lib/nftban/reports/` tree (`nftban:nftban`, `0750`) keeps `watchdog/` and
`auditors/` (writable by the auditor role). Retention: reports in
`/var/log/nftban/reports/` rotate **monthly ×3** via logrotate; the permissions audit log **weekly ×12**.
Records carry host identity, timestamp, and (for update/forensic paths) a run ID.
Support bundles apply redaction (`nftban_redact.sh`).

> **No tamper-evidence claim.** NFTBan does not currently ship checksums,
> signatures, or immutable attributes on report files, so integrity/tamper
> evidence is **not** asserted — reports are operator-modifiable. Auditors have
> read access; root-owned forensic records stay root-only.

See [Logging, Rotation & Retention](Logging-Rotation-and-Retention) and
[Security Architecture](Security-Architecture) (auditor access + report integrity).
