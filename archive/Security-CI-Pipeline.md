# Security CI/CD Pipeline

> **Archived.** This page describes an earlier NFTBan design and is kept for reference only; it is not maintained and may not match the current release. There is no current wiki guide for this topic; developer material lives in the repository (`docs/`, `CONTRIBUTING.md`).

NFTBan employs a **defense-in-depth security strategy** with **20 automated workflows** and **16 dedicated security tools** that scan every commit, pull request, and release.

---

## Security Certifications

| Certification | Status | Description |
|--------------|--------|-------------|
| **OpenSSF Scorecard** | 7+ / 10 | [View Live Score](https://securityscorecards.dev/viewer/?uri=github.com/itcmsgr/nftban) |
| **OpenSSF Best Practices** | Passing | [CII Badge](https://www.bestpractices.dev/projects/11959) |
| **SLSA Level 3** | Active | Hermetic builds with cryptographic provenance |
| **SBOM** | Every Release | SPDX-JSON format Software Bill of Materials |

---

## Complete Security Tool Matrix

### Static Application Security Testing (SAST)

| Tool | Workflow | Language | Trigger | SARIF |
|------|----------|----------|---------|-------|
| **CodeQL** | `codeql.yml` | Go | Push, PR, Schedule | Yes |
| **Semgrep** | `semgrep.yml` | Go, Shell, YAML | Push, PR | Yes |
| **gosec** | `secure-go.yml` | Go | Push, PR | Yes |
| **ShellCheck** | `shellcheck.yml` | Bash | Push, PR | Yes |

#### CodeQL
- **Purpose:** Semantic code analysis using GitHub's CodeQL engine
- **Queries:** Extended security-and-quality suite
- **Coverage:** Go control flow, data flow, taint tracking
- **Schedule:** Every push + weekly deep scan

#### Semgrep
- **Purpose:** Pattern-based security rules
- **Rulesets:** p/golang, p/security-audit, p/owasp-top-ten
- **Coverage:** Go source, shell scripts, YAML configs
- **Speed:** Fast incremental scans on PRs

#### gosec
- **Purpose:** Go-specific security linting
- **Rules:** 25+ security patterns (G101-G601)
- **Coverage:** Hardcoded credentials, SQL injection, command injection
- **Integration:** SARIF output for GitHub Security tab

#### ShellCheck
- **Purpose:** Shell script static analysis
- **Rules:** SC1000-SC9999 (400+ checks)
- **Coverage:** All .sh files in repository
- **Severity:** Errors and warnings reported

---

### Software Composition Analysis (SCA)

| Tool | Workflow | Database | Trigger | SARIF |
|------|----------|----------|---------|-------|
| **govulncheck** | `secure-go.yml` | Go Vuln DB | Push, PR | Yes |
| **OSV-Scanner** | `osv-scanner.yml` | Google OSV | Push, PR, Weekly | Yes |
| **Trivy** | `secure-go.yml` | NVD, GHSA | Push, PR | Yes |
| **Dependency Review** | `dependency-review.yml` | GHSA | PR only | No |

#### govulncheck
- **Purpose:** Official Go vulnerability scanner
- **Database:** [Go Vulnerability Database](https://vuln.go.dev)
- **Analysis:** Call graph analysis for reachability
- **Output:** Only reports vulnerabilities in actually-used code paths

#### OSV-Scanner
- **Purpose:** Multi-ecosystem vulnerability scanner
- **Database:** [Google OSV](https://osv.dev) - aggregates all major sources
- **Coverage:** Go modules, Docker images, OS packages
- **Schedule:** Every PR + weekly comprehensive scan

#### Trivy
- **Purpose:** Comprehensive vulnerability scanner
- **Databases:** NVD, GitHub Advisories, Alpine, RedHat, Debian
- **Coverage:** Application dependencies + OS packages + container layers
- **Severity:** Critical/High blocks PR merge

#### Dependency Review
- **Purpose:** PR-level dependency diff analysis
- **Trigger:** Only on pull requests
- **Action:** Warns about new vulnerable dependencies introduced

---

### Secret Detection

| Tool | Workflow | Pattern DB | Trigger |
|------|----------|------------|---------|
| **gitleaks** | `gitleaks.yml` | 150+ patterns | Push, PR |
| **GitHub Secret Scanning** | Native | GitHub's DB | Continuous |

#### gitleaks
- **Purpose:** Detect secrets in git history and commits
- **Patterns:** API keys, tokens, passwords, private keys
- **Coverage:** All commits in PRs, full history scans
- **Action:** Blocks merge if secrets detected

---

### Supply Chain Security

| Tool | Workflow | Attestation | Output |
|------|----------|-------------|--------|
| **SLSA Provenance** | `slsa-go-releaser.yml` | Level 3 | sigstore attestation |
| **Syft SBOM** | `release.yml` | N/A | SPDX-JSON |
| **Scorecard** | `scorecard.yml` | N/A | SARIF |
| **Socket.dev** | GitHub App | N/A | PR comments |

---

### 2026 OSSRA Compliance

| Tool | Workflow | Purpose |
|------|----------|---------|
| **go-licenses** | `ossra-remediation.yml` | License compliance (blocks copyleft) |
| **SPDX Validation** | `ossra-remediation.yml` | License header enforcement |
| **Libyear** | `ossra-remediation.yml` | Dependency freshness tracking |
| **Lychee** | `ossra-remediation.yml` | URL validation (anti-hallucination) |

#### go-licenses
- **Purpose:** Prevent copyleft license contamination
- **Blocks:** GPL, AGPL, LGPL, CC-BY-SA
- **Coverage:** All Go dependencies

#### Lychee
- **Purpose:** Validate URLs in documentation and code
- **Detects:** Hallucinated URLs from AI-generated code
- **Coverage:** All `.md` and `.go` files

#### SLSA Level 3 Provenance
- **Purpose:** Cryptographic build attestation
- **Guarantees:**
  - Hermetic builds (no network access)
  - Non-forgeable provenance metadata
  - Build isolation
- **Verification:** `slsa-verifier verify-artifact`

#### SBOM Generation (Syft)
- **Purpose:** Software Bill of Materials
- **Format:** SPDX-JSON 2.3
- **Contents:** All Go dependencies with versions, licenses, checksums
- **Attachment:** Every GitHub release

#### OpenSSF Scorecard
- **Purpose:** Automated security health assessment
- **Checks:** 17 security criteria
- **Score:** 0-10 (NFTBan: 7+)
- **Dashboard:** [securityscorecards.dev](https://securityscorecards.dev/viewer/?uri=github.com/itcmsgr/nftban)

---

### Fuzzing & Dynamic Analysis

| Tool | Workflow | Targets | Schedule |
|------|----------|---------|----------|
| **go-fuzz** | `fuzz.yml` | Parser, validators | Nightly |

#### Fuzz Testing
- **Purpose:** Discover edge cases and crashes
- **Targets:** Input parsers, configuration validators
- **Runtime:** OSS-Fuzz compatible harnesses
- **Coverage:** Corpus-based mutation testing

---

## Workflow Triggers

| Workflow | Push main | PR | Schedule | Release |
|----------|-----------|-----|----------|---------|
| CodeQL | Yes | Yes | Weekly | - |
| Semgrep | Yes | Yes | - | - |
| secure-go | Yes | Yes | - | - |
| ShellCheck | Yes | Yes | - | - |
| OSV-Scanner | Yes | Yes | Weekly | - |
| gitleaks | Yes | Yes | - | - |
| Scorecard | Yes | - | Weekly | - |
| Dependency Review | - | Yes | - | - |
| SLSA | - | - | - | Yes |
| SBOM | - | - | - | Yes |
| Fuzz | - | - | Nightly | - |
| Smoke Test | Yes | Yes | - | - |

---

## Vulnerability Response SLA

| Severity | Detection → Triage | Triage → Fix | Total SLA |
|----------|-------------------|--------------|-----------|
| **Critical** | 4 hours | 24 hours | **48 hours** |
| **High** | 24 hours | 6 days | **7 days** |
| **Medium** | 72 hours | 27 days | **30 days** |
| **Low** | 1 week | Next release | **~90 days** |

---

## GitHub Security Tab Integration

All SAST and SCA tools output SARIF (Static Analysis Results Interchange Format) which integrates with GitHub's Security tab:

1. **Security Overview:** Unified view of all vulnerabilities
2. **Code Scanning Alerts:** Per-file annotations
3. **Dependabot Alerts:** Dependency vulnerabilities
4. **Secret Scanning Alerts:** Detected credentials
5. **Advisories:** Published CVEs for the project

---

## Adding New Security Tools

When adding a new security tool:

1. Create dedicated workflow file in `.github/workflows/`
2. Pin action version to SHA hash
3. Add `permissions: read-all` at top level
4. Output SARIF format if supported
5. Upload to GitHub Security tab
6. Add to this documentation

Example workflow structure:
```yaml
name: Security Tool Name

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 6 * * 1'  # Weekly
  workflow_dispatch:

permissions: read-all

jobs:
  scan:
    runs-on: ubuntu-latest
    permissions:
      security-events: write
      contents: read
    steps:
      - uses: actions/checkout@SHA
      - name: Run Security Tool
        uses: vendor/tool@SHA
      - uses: github/codeql-action/upload-sarif@SHA
        with:
          sarif_file: results.sarif
```

---

## See Also

- [Security Architecture](Security-Architecture.md) - NFTBan's security model
- [Security Operations Guide](Security-Operations-Guide.md) - Operational security
- [Binary Verification (SLSA)](Binary-Verification-SLSA.md) - Verifying releases
- [SECURITY.md](https://github.com/itcmsgr/nftban/blob/main/SECURITY.md) - Vulnerability reporting
