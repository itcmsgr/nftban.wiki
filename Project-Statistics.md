# Project Statistics

> Type: Reference
> Scope: Codebase metrics, architecture scale, and project evolution
> As of main `ef50802e` (2026-11-26), the code of the v1.238.1 candidate. v1.238.1 was not
> published; its candidate commit differs from `ef50802e` only in `CHANGELOG.md`, `VERSION`, `VERSION_DATE`
> and four version lines in `nftban_fhs_spec.sh`. Previous snapshot: tag **v1.229.12** @
> `da53598e` (2026-08-31). Figures are measured, not estimated.

---

## Project Size: VERY LARGE

| Size Category | Lines of Code | NFTBan |
|---|---|---|
| Small | < 10,000 | |
| Medium | 10,000 - 50,000 | |
| Large | 50,000 - 250,000 | |
| **Very Large** | > 250,000 | **~266,400 (non-blank, non-comment)** |

---

## Code Summary (measured at main `ef50802e`)

| Category | Lines (non-blank, non-comment) |
|---|---|
| **Shell (Bash)** | ~191,400 |
| **Go** (non-test) | ~75,000 |
| **Total code** | **~266,400** |

| Category | Count |
|---|---|
| Shell files (.sh) | 882 |
| Go files (.go, non-test) | 441 |
| Go test files (*_test.go) | 416 |
| Go packages (top-level directories in `internal/`) | 58 |
| CI/CD workflows | 36 |
| Systemd services | 31 |
| Systemd timers | 21 |
| Total tracked files | 2,381 |

---

## Language Ratio

```
Shell (Bash)  █████████████████████████████░░░░░░░░░░░  72%
Go            ███████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  28%
```

The project is a **Go + Shell hybrid**:
- Go daemon (`nftband`) handles ban/unban execution, loginmon pipeline,
  BotGuard scoring, IPC, and the kernel truth validator
- Shell CLI handles schema generation, configuration management, and the
  operator interface

The v1.90.x migration direction moves shell logic into Go. The target binary
for install/repair operations is `nftban-installer`.

---

## Architecture Scale

### Kernel objects (per family)

| Object type | Count | Source |
|---|---|---|
| Named counters | 31 (IPv4), 31 (IPv6) | nftables.conf.tpl (install/nftables) |
| Named sets | 17 (IPv4) / 16 (IPv6) all-known; 6 base-required per family | schema_generated.go |
| Pipeline anchors | 7 | HYGIENE → TRUSTED → BAN → ESTABLISHED → DETECT → SERVICE → FINAL |
| Helper chains | up to 6 (module-dependent) | ddos (4), portscan (1), botguard (1) |
| Base chains | 3 per family (input, forward, output) | nftables schema |

### CLI surface

| Metric | Count |
|---|---|
| Registered commands (`commands.registry.yml`) | 74 |
| Dispatch entry points (`cli/sbin/nftban`) | 79 (v1.229.12; not re-measured) |
| Command handler files (`cli/lib/nftban/cli/cmd_*.sh`) | 78 |

### Protection modules

| Module | Layer | Evidence type | Daemon required |
|---|---|---|---|
| DDoS | L1 (L3/L4) | Dedicated counters (5) | NO |
| Portscan | L1 (L3/L4) | Structure only | NO |
| BotGuard | L2 (L7) | Dedicated sets (6) | YES |
| LoginMon | L2 | Journal + shared sets | YES |
| Blacklist (manual) | L1 | Dedicated set + shared counter | NO |
| Blacklist (feeds) | L1 | Shared set + shared counter | YES (sync) |
| GeoBan | L1 | Shared set + GeoIP DB | YES (sync) |
| Suricata IDS | L3 (L7 DPI) | EVE JSON events | YES |
| DNS Tunnel | Advisory | DNS query analysis | YES |

### Services and timers

| Type | Count |
|---|---|
| Systemd services | 31 |
| Systemd timers | 21 |
| Systemd sockets | 1 |
| Total systemd units | 53 |

---

## CI/CD Pipeline

| Category | Count | Tools |
|---|---|---|
| CI workflows | 36 | GitHub Actions |
| Security scanning workflows | 10 | `codeql`, `gitleaks`, `osv-scanner`, `scorecard`, `ossra-remediation`, `dependency-review`, `fuzz`, `secure-go`, `semgrep`, `socket-supplychain` |
| Build pipelines | 2 | DEB + RPM package build |
| Test suites | 416 Go test files + 483 shell tests | |

---

## Issue register

Method: the project's internal defect/finding register; each handle is counted once. As of
2026-11-26, register snapshot SHA-256 `6471c396` (last changed 2026-11-25).

| Category | Count |
|---|---|
| Total handles | 937 |
| OPEN — CRITICAL | 5 |
| OPEN — MAJOR | 194 |
| OPEN — MINOR | 190 |
| OPEN — untriaged | 1 |
| CLOSED | 147 |
| FIXED_ON_MAIN (fixed in code, not yet in a published release) | 123 |
| Other (validation, partial, candidate, superseded, …) | 277 |

These counts are taken again at the v1.238.3 tag, when this page's reference moves from
main `ef50802e` to the tag.

---

## Project History

| Metric | Value |
|---|---|
| First commit | 2025-09-01 |
| Current version | see [GitHub Releases](https://github.com/itcmsgr/nftban/releases) |
| Total commits | 5,026 (reachable from `ef50802e`) |
| Published releases | 514 (v1.0.0, 2025-12-19, through v1.237.0, 2026-11-18; drafts not counted) |
| Contributors | 6 git author e-mail identities, 3 of them CI/bot accounts (GitHub Actions ×2, Dependabot) |
| License | MPL-2.0 |

### Version milestones

| Version | Date | Milestone |
|---|---|---|
| v1.0.0 | 2025-09 | Initial release |
| v1.36.0 | 2025-12 | Go loginmon pipeline |
| v1.70.0 | 2026-03 | Rebuild failure = FATAL (no fallback) |
| v1.73.0 | 2026-03 | Go RPM installer |
| v1.78.0 | 2026-04 | Go kernel truth validator |
| v1.80.0 | 2026-04 | Structural truth-surface hardening |
| v1.81.0 | 2026-04 | Vocabulary freeze + metrics catalog |
| v1.82.0 | 2026-04 | Truth-path consolidation + 4-axis health model |
| v1.83.0 | 2026-04 | CLI performance + truth authority enforcement |
| v1.134.0 | 2026-05 | CLI text/code-debt ledger close (V129→V131) |
| v1.135.0 | 2026-05 | Install / update lifecycle correctness |
| v1.136.1 | 2026-05 | Exporter exit-2 surgical guards |
| v1.137.0 | 2026-05 | Log durability + escalation reader + panel-group retirement |
| v1.138.0 | 2026-05 | Firewall integrity: SEC-RULEFP + SEC-BYPASS-ALERT |
| v1.139.0 | 2026-05 | FHS authority hardening (tmpfiles zz + logrotate-create + ATG) |
| v1.139.1 | 2026-05 | Hostname-fallback hotfix (PRE-EXISTING distro-compat) |
| v1.139.2 | 2026-05 | CLI safety + truth-telling hotfix (rollback --help guard + exit-code contract + GUI retirement) |
| v1.140.0 | 2026-05 | **Ubuntu 26.04 LTS Tier-1 introduction** |
| v1.202.0 | 2026-06 | Whitelist durable-apply reconcile + range-aware verify |
| v1.203.0 | 2026-06 | Blacklist file-entry fail-open fix (topology cleanup) |
| v1.229.12 | 2026-08 | Recovery truth, package/runtime ownership, and release-safety hardening |

---

## Historical Size Evolution

All counts are non-blank, non-comment lines (verified from git tags). **Go LOC is non-test production Go** (`*.go` excluding `*_test.go`), counted consistently across every row; test files are tracked separately in the **Go tests** column. Earlier revisions of this table counted test files in the Go LOC and Go files columns for the pre-v1.140 rows, which made Go appear to drop ~40% at v1.140 — a methodology artifact. Corrected here: the real production-Go change v1.83→v1.140 is −22% (a genuine `pkg/`→`internal/` + dead-code consolidation), then roughly flat.

| Version | Date | Bash LOC | Go LOC | Total | Go files | Go tests | Milestone |
|---|---|---|---|---|---|---|---|
| v1.32.0 | 2025-12 | 100,869 | 64,258 | 165,127 | 267 | 55 | Large set management |
| v1.36.0 | 2025-12 | 101,131 | 64,978 | 166,109 | 270 | 55 | Go loginmon pipeline |
| v1.56.0 | 2026-02 | 106,670 | 66,142 | 172,812 | 275 | 55 | v1.56 baseline |
| v1.60.0 | 2026-03 | 105,469 | 61,318 | 166,787 | 259 | 54 | Go package consolidation (pkg/ → internal/) |
| v1.68.1 | 2026-03 | 107,387 | 61,318 | 168,705 | 259 | 54 | Pre-truth-model baseline |
| v1.73.0 | 2026-03 | 106,789 | 63,985 | 170,774 | 294 | 67 | Go RPM installer |
| v1.78.0 | 2026-04 | 107,775 | 65,422 | 173,197 | 302 | 69 | Go kernel truth validator |
| v1.80.0 | 2026-04 | 108,892 | 68,146 | 177,038 | 324 | 81 | Structural truth-surface hardening |
| v1.83.0 | 2026-04 | 109,017 | 68,758 | 177,775 | 328 | 84 | Truth authority consolidation |
| v1.140.0 | 2026-05 | 101,538 | 53,608 | 155,146 | 336 | 166 | **Ubuntu 26.04 LTS Tier-1 introduction** |
| v1.166.0 | 2026-06 | 110,204 | 54,610 | 164,814 | 340 | 182 | RPM packaging correctness + templates %files dedup |
| v1.203.0 | 2026-06 | 117,961 | 57,370 | 175,331 | 356 | 229 | Whitelist durable reconcile + blacklist file-entry fail-open fix (topology cleanup) |
| v1.220.3 | 2026-07 | 124,148 | 58,900 | 183,048 | 363 | 248 | BotScan operator-truth contract + documentation truth-alignment |
| v1.229.11 | 2026-08 | 157,619 | 65,071 | 222,690 | 395 | 310 | Meter-capacity containment, portscan cursor, release-authority hardening |
| v1.229.12 | 2026-08 | 159,260 | 65,071 | 224,331 | 395 | 310 | Recovery truth + package/runtime ownership + release-safety hardening |
| v1.238.1 candidate (main `ef50802e`, not published) | 2026-11 | 191,409 | 75,013 | 266,422 | 441 | 416 | AbuseIPDB feed, configuration and CLI truth, write-boundary and privacy fixes |

### Trends

- **Go (non-test) growth:** 64,258 → 68,758 (+7.0% from v1.32 to its v1.83 peak), then a real consolidation decline 68,758 → 53,608 (−22% v1.83 → v1.140) from dead-code removal, package-boundary simplification, and the v1.139/v1.140 work being intentionally byte-identical-daemon (no new production Go); v1.140 → v1.166 edges back up +1.9% (53,608 → 54,610). The old "−40%" figure was an artifact of comparing all-Go (incl. tests) against non-test Go.
- **Go test growth:** 55 → 84 → 166 → 182 files (v1.32 → v1.83 → v1.140 → v1.166; +98% v1.83 → v1.140 — test density nearly doubled even as production Go was consolidated, reflecting the "truth via tests" investment over v1.84+)
- **Go file (non-test) growth:** 267 → 340 (+27% v1.32 → v1.166)
- **Shell growth:** 100,869 → 110,204 (+9.3% — new CLI commands, sbin helpers, installer/build shell)
- **v1.60 dip:** non-test Go dropped 66,142 → 61,318 (v1.56 → v1.60, −7.3%) during the `pkg/` → `internal/`
  package consolidation (dead code removed) — real under consistent non-test counting
- **v1.73+ recovery:** after the v1.60 consolidation, non-test Go grew 61,318 → 68,758 (v1.68.1 → v1.83, +12%)
  as the Go RPM installer, kernel truth validator, and module-health code landed

---

## Verification

Run in a `git archive` export of the commit (no `.git` directory):

```bash
# Version of the tree
cat VERSION

# Code line counts (non-blank, non-comment), all tracked files
find . -name '*.sh' -type f -print0 | xargs -0 cat | grep -cv '^\s*$\|^\s*#'
find . -name '*.go' ! -name '*_test.go' -type f -print0 | xargs -0 cat | grep -cv '^\s*$\|^\s*//'

# File counts
find . -name '*.sh' -type f | wc -l
find . -name '*.go' ! -name '*_test.go' -type f | wc -l
find . -name '*_test.go' -type f | wc -l

# Commit count (in the repository)
git log --oneline <commit> | wc -l
```
