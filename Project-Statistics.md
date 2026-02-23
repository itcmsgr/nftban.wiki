# Project Statistics

**Last Updated:** 2026-02-23 (v1.19.0)

---

## Codebase Summary

| Metric | Value |
|--------|-------|
| **Version** | 1.19.0 |
| **Total Files** | 796 |
| **Total Lines of Code** | 282,073 |
| **Total Commits** | 2,577 |
| **Contributors** | 5 |
| **Repository Size** | 49 MB |

## Language Breakdown

| Language | Files | Lines of Code | % of Total |
|----------|-------|---------------|------------|
| Shell (Bash) | 241 | 137,610 | 48.8% |
| Go | 241 | 87,524 | 31.0% |
| YAML | — | 7,108 | 2.5% |
| Other (MD, conf, HTML, JSON) | — | 49,831 | 17.7% |
| **Total** | **796** | **282,073** | **100%** |

## Architecture Components

| Component | Count |
|-----------|-------|
| Shell Functions | 2,563 |
| Go Packages | 64 |
| Systemd Units (service/timer/socket) | 41 |
| Configuration Files (.conf) | 81 |
| CI/CD Workflows | 17 |
| Test Files | 29 |
| Distro Configs | 17 |

## CI/CD Security Pipeline

| Tool | Purpose | Workflow |
|------|---------|----------|
| govulncheck | Go vulnerability scanning | secure-go.yml |
| gosec + SARIF | Static security analysis | secure-go.yml |
| Trivy | CVE scanning | secure-go.yml |
| CodeQL | Semantic code analysis | codeql.yml |
| gitleaks | Secret detection | gitleaks.yml |
| actionlint | GitHub Actions linting | health.yml |
| OpenSSF Scorecard | Supply chain scoring | scorecard.yml |
| SLSA Level 3 | Build provenance | slsa-go-releaser.yml |
| SBOM (Syft) | Software bill of materials | release.yml |
| ShellCheck | Shell script linting | shellcheck.yml |
| OSV Scanner | Open Source Vulnerability | osv-scanner.yml |
| Semgrep | Pattern-based scanning | semgrep.yml |

## Supported Distributions (17)

| Family | Distributions |
|--------|--------------|
| Debian | Debian 11, 12, 13 |
| Ubuntu | 22.04, 24.04 |
| RHEL | Rocky 8, 9, 10 |
| CentOS | CentOS 9, 10 |
| AlmaLinux | 9, 10 |
| Fedora | Latest |

## Version History (Recent)

| Version | Date | Highlights |
|---------|------|------------|
| 1.19.0 | 2026-02-23 | Security maintenance (47 risks, 65 files) |
| 1.18.10 | 2026-02-21 | LOGIN enhancements + CI/packaging fixes |
| 1.18.6 | 2026-02-20 | NFTables schema v2.1 (directional port sets) |
| 1.18.5 | 2026-02-19 | Consolidated preflight + drift detection |

## Security Audit Status (v1.19.0)

| Severity | v1.18.x | v1.19.0 | Status |
|----------|---------|---------|--------|
| Critical | 9 | 0 | All fixed |
| High | 23 | 0 | All fixed |
| Medium | 35 | 16 | 19 fixed, 16 tracked |
| Low | 13 | 13 | Tracked for v1.19.1 |

---

*Auto-generated from codebase analysis. See [Home](Home) for documentation index.*
