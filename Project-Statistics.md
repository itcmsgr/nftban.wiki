# Project Statistics

> Type: Reference
> Scope: Codebase metrics, architecture scale, and project evolution
> Current as of: v1.83.0 (2026-04-14)

---

## Project Size: LARGE

| Size Category | Lines of Code | NFTBan |
|---|---|---|
| Small | < 10,000 | |
| Medium | 10,000 - 50,000 | |
| **Large** | 50,000 - 250,000 | **~190,000 (code lines)** |
| Very Large | > 250,000 | |

---

## Code Summary (v1.83.0)

| Category | Lines (non-blank, non-comment) |
|---|---|
| **Shell (Bash)** | ~99,400 |
| **Go** | ~90,300 |
| **Total code** | **~189,700** |

| Category | Count |
|---|---|
| Shell files (.sh) | 251 |
| Go files (.go) | 411 |
| Go test files (*_test.go) | 82 |
| Go packages (internal/) | 81 |
| CI/CD workflows | 24 |
| Systemd services | 28 |
| Systemd timers | 19 |
| Total tracked files | 874 |

---

## Language Ratio

```
Shell (Bash)  ████████████████████████░░░░░░░░░░░░░░  52%
Go            ████████████████████████████████████░░  48%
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
| Named counters | 31 (IPv4), 32 (IPv6) | nftables schema |
| Named sets | ~19 (base required) | schema_generated.go |
| Pipeline anchors | 7 | HYGIENE → TRUSTED → BAN → ESTABLISHED → DETECT → SERVICE → FINAL |
| Helper chains | up to 6 (module-dependent) | ddos (4), portscan (1), botguard (1) |
| Base chains | 3 per family (input, forward, output) | nftables schema |

### CLI surface

| Metric | Count |
|---|---|
| CLI command handlers | 119 |
| CLI subcommands (total entry points) | 91+ |
| Top-level commands | 35 |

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
| Systemd services | 28 |
| Systemd timers | 19 |
| Total systemd units | 47 |

---

## CI/CD Pipeline

| Category | Count | Tools |
|---|---|---|
| CI workflows | 24 | GitHub Actions |
| Security scanning | 9 | CodeQL, Gitleaks, OSV-Scanner, Scorecard, OSSRA, dependency-review, fuzz, secure-go |
| Build pipelines | 2 | DEB + RPM package build |
| Test suites | 82 Go test files + shell test suite | |

---

## Project History

| Metric | Value |
|---|---|
| First commit | 2025-09-01 |
| Current version | v1.83.0 |
| Total commits | 3,120 |
| Contributors | 4 |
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

---

## Historical Size Evolution

| Version | Bash LOC | Go LOC | Total | Go test files |
|---|---|---|---|---|
| v1.32.0 (est.) | ~120,000 | ~40,000 | ~160,000 | ~20 |
| v1.68.1 | ~153,000 | ~115,000 | ~269,000 | ~50 |
| v1.83.0 | ~99,400 | ~90,300 | ~189,700 | 82 |

**Note:** Total LOC decreased from v1.68 to v1.83 due to:
- Shell validator deletion (v1.82, 659 lines)
- Dead code removal (v1.83)
- Measurement change: v1.83 counts non-blank, non-comment lines only
  (previous counts included blanks and comments)

The Go-to-Shell ratio shifted from 43%:57% to 48%:52%, reflecting the
ongoing shell-to-Go migration.

---

## Verification

```bash
# Current version
cat /VERSION

# Code line counts (non-blank, non-comment)
find cli/ install/ helpers/ scripts/ -name '*.sh' | xargs cat | grep -cv '^\s*$\|^\s*#'
find cmd/ internal/ pkg/ -name '*.go' | xargs cat | grep -cv '^\s*$\|^\s*//'

# File counts
find . -name '*.sh' | grep -v .git | wc -l
find . -name '*.go' | grep -v .git | wc -l

# Commit count
git log --oneline | wc -l
```
