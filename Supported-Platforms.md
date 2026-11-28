# Supported Platforms

Authoritative platform correlation and engineering contract for NFTBan. This document is binding for build strategy, CI/CD, packaging, and architectural decisions.

If a platform or behavior is not described here, it is not a design input.

---

## Table of Contents

- [Platform Tiers](#platform-tiers)
- [Platform Support Policy](#platform-support-policy)
- [Technical Requirements](#technical-requirements)
- [CI Matrix](#ci-matrix)
- [Distro Configuration](#distro-configuration)
- [CI Failure Classification](#ci-failure-classification)
- [See Also](#see-also)

---

## Platform Tiers

| Generation | Red Hat Family (RPM) | Kernel | Debian/Ubuntu Family (DEB) | Kernel | Networking (NFT) |
|------------|----------------------|--------|---------------------------|--------|------------------|
| **Tier 0 -- Primary** | RHEL 9 / Rocky 9 / AlmaLinux 9 | 5.14* | Ubuntu 24.04 / Debian 12 | 6.8 / 6.1 | nftables 1.0 (native) |
| **Tier 1 -- Newer Supported** | RHEL 10 / Rocky 10 / AlmaLinux 10 | 6.12 LTS | Ubuntu 26.04 / Debian 13 | 6.12 / 6.15+ | nftables 1.1 (legacy removed) |
| **Tier 2 -- Older Supported / Best-Effort** | — | — | Ubuntu 22.04 | 5.15 | nftables 1.0 |

> **Architecture:** x86_64 (amd64) only. No ARM64 packages are published (as of v1.237.0,
> release assets `nftban-<distro>-amd64.deb` / `nftban-el<N>-x86_64.rpm`).
>
> **Package release targets:** Tier 0 + Tier 1 + Ubuntu 22.04 (Tier 2). RHEL/Rocky/AlmaLinux 8 and Debian 11 are **historical compatibility references only** — they are **not** current release-package targets and receive no design decisions. See the [Installation Guide](Installation-Guide) for the exact released `.deb`/`.rpm` set.

NFTBan publishes separate x86-64 RPMs for Enterprise Linux 9 and 10. The EL9 RPM is built on Rocky Linux 9,
and the EL10 RPM is built on AlmaLinux 10. For v1.239, qualification on Red Hat Enterprise Linux 9 and 10 is
planned using these same RPMs. The tested RHEL minor versions will be listed here after package acceptance.

A native x86-64 RPM for openSUSE Leap 16.1 is planned for v1.239, subject to package and firewall qualification.

### Legend

- **Tier 0 (Primary):** primary/recommended; must build, test, and pass receipt-based audit
- **Tier 1 (Newer Supported):** released and packaged; architecture must accommodate; periodic CI validation
- **Tier 2 (Older Supported / Best-Effort):** best-effort compatibility for an older packaged LTS; no new design decisions

---

## Platform Support Policy

### Tier 0 -- Current Focus

NFTBan must build, package, and validate correctly on:

- **Ubuntu 24.04 LTS**
- **Debian 12**
- **Rocky Linux 9.x**

Passing receipt-based validation on these platforms defines correctness.

### Tier 1 -- Newer Supported Targets

These platforms are released, packaged, and installable:

- **Rocky Linux / AlmaLinux / RHEL 10** (EL10, released 2025)
- **Debian 13** (released 2025)
- **Ubuntu 26.04 LTS** (Resolute Raccoon, released 2026)

Rules:
- Released `.deb`/`.rpm` assets via CI build for each target
- Supported via architecture and central distro configs
- Periodic CI validation (nightly/weekly)
- No hardcoded kernel, nftables, or systemd assumptions

### Tier 2 -- Older Supported / Best-Effort

- **Ubuntu 22.04 LTS** (released `.deb` package target)

Historical compatibility references only (not current release-package targets, no design decisions): **Rocky / AlmaLinux / RHEL 8.x**, **Debian 11**.

Rules:
- Must not break catastrophically
- No new features or architectural concessions
- Fixes accepted only if low-risk

---

## Technical Requirements

### Build Host Strategy -- Build Old, Run New

| Package | Build Host | Result |
|---------|------------|--------|
| **RPM (EL9)** | Rocky Linux 9 (`rockylinux:9`) | `nftban-el9-x86_64.rpm`, for Enterprise Linux 9 hosts |
| **RPM (EL10)** | AlmaLinux 10 (`almalinux:10`) | `nftban-el10-x86_64.rpm`, for Enterprise Linux 10 hosts |
| **DEB** | Debian 12 or Ubuntu 22.04 | Building against the older glibc keeps binaries loadable on newer releases such as Ubuntu 26.04 (avoids `GLIBC_x.y not found`) |

This rule is mandatory for CI and release pipelines.

### nftables / Networking Standard

Legacy iptables kernel modules are removed in Tier 1 platforms. Only nftables is supported.

Requirements:
- Use `nft` CLI or libnftables (>= 1.1)

> **NFTBan schema note:** NFTBan does **not** use a combined `inet` table. It uses
> **separate `ip nftban` and `ip6 nftban` tables** with per-family typed sets and
> independent IPv4/IPv6 validation (parity required across both). The generic
> `inet` example below is illustrative nftables syntax only — it is **not** NFTBan's
> schema. See [NFT Schema & Validator Model](NFT-Schema-Validation).

Generic nftables rule syntax (illustrative, not NFTBan's schema):
```bash
nft add rule inet filter input tcp dport 22 accept
```

iptables compatibility layers must not be relied upon.

### System Paths and Polkit (Receipt-Driven)

NFTBan uses a receipt-based architecture. All distro-specific paths must be resolved centrally and recorded in the installation receipt.

Required distro config keys (`/etc/nftban/distros/*.conf`):
```ini
[paths]
nft = /usr/sbin/nft
systemctl = /bin/systemctl
polkit_rules_dir = ...
journalctl = /usr/bin/journalctl
```

Polkit rules directory:

| Family | Path |
|--------|------|
| Debian / Ubuntu | `/usr/share/polkit-1/rules.d` |
| RHEL / Rocky | `/etc/polkit-1/rules.d` |

Validation must check against the receipt, not OS detection or hardcoded paths.

### Kernel Baseline Policy

- **Tier 0 / Tier 1 target:** Linux 6.12 LTS features
- **Fallback support:** RHEL 9's 5.14 backports
- No assumptions may require newer kernel features without graceful fallback

---

## CI Matrix

### Mandatory CI (per PR / release)

| Platform | Container | Tier |
|----------|-----------|------|
| Ubuntu 24.04 | `ubuntu:24.04` | 0 |
| Debian 12 | `debian:12` | 0 |
| Rocky Linux 9 | `rockylinux:9` | 0 |

### Scheduled CI (future readiness)

| Platform | Container | Tier |
|----------|-----------|------|
| Rocky Linux 10 | `rockylinux:10` | 1 |
| Debian 13 | `debian:13` | 1 |
| Ubuntu 26.04 | `ubuntu:26.04` | 1 |

### Manual / Best-Effort

| Platform | Tier |
|----------|------|
| Ubuntu 22.04 | 2 |

Rocky/RHEL 8 and Debian 11 are historical references only; no packages are built for them.

---

## Distro Configuration

Distro configs ship under `/etc/nftban/distros/` (file names as of v1.237.0).

### Tier 0 Configs
- `ubuntu-24.conf`
- `debian-12.conf`
- `rocky-9.conf` (also `almalinux-9.conf`, `centos-9.conf`, `centos-stream-9.conf`)

### Tier 1 Configs
- `ubuntu-26.conf`
- `debian-13.conf`
- `rocky-10.conf` (also `almalinux-10.conf`, `centos-10.conf`, `centos-stream-10.conf`)

### Tier 2 Configs
- `ubuntu-22.conf`

### Other shipped configs (no release package)
- `debian-11.conf`, `rocky-8.conf` (historical), `debian-14.conf`, `fedora-43.conf`, and
  the family fallbacks `debian.conf`, `ubuntu.conf`, `centos.conf`, `fedora.conf`

Each must define at minimum:
```ini
[paths]
nft = /usr/sbin/nft
systemctl = /bin/systemctl
polkit_rules_dir = ...
journalctl = /usr/bin/journalctl

[tier]
level = 0|1|2
description = Focus|Future|Legacy
ci_build = true|false
ci_test = true|false
```

Resolved values are written to the installation receipt. Validation must check against receipt, not distro detection.

---

## CI Failure Classification

How CI failures are diagnosed, triaged, and resolved. Severity maps directly to the [Platform Tiers](#platform-tiers) above.

### Severity Levels

| Level | Name | Scope | Action |
|-------|------|-------|--------|
| P0 | Release Blocker | Tier 0 failure (Ubuntu 24.04, Debian 12, Rocky 9) | Must fix before any release |
| P1 | Future Readiness | Tier 1 failure (Rocky 10, Debian 13, Ubuntu 26.04) | Track in issue, fix in next sprint |
| P2 | Legacy Compat | Tier 2 failure (Ubuntu 22.04) | Fix if low-risk, otherwise document limitation |

### Failure Classes

**Class A -- Build Toolchain / ABI**

Symptoms: GLIBC version errors, missing symbols, Go build failures due to toolchain mismatch.

Actions:
1. Verify build host strategy: the EL9 RPM builds on Rocky Linux 9 and the EL10 RPM on AlmaLinux 10; DEB builds on Debian 12 or Ubuntu 22.04
2. Confirm the binary is not linked against too-new glibc
3. Reject "fixes" that raise minimum glibc without explicit contract change

Severity: P0 on Tier 0, P1 on Tier 1.

**Class B -- Packaging / Filesystem Contract**

Symptoms: Wrong file paths, permissions incorrect, ownership drift, missing generated outputs, hardcoded mkdir/chmod/chown in postinst/spec.

Actions:
1. Confirm `build/fhs-spec.yaml` is canonical
2. Re-run generator and ensure generated artifacts are staged
3. Ensure install.sh and maint scripts do not create canonical dirs directly
4. Validate with receipt-based audit in strict mode

Severity: Typically P0 on Tier 0.

**Class C -- Systemd Units / Timers / Sockets**

Symptoms: Units fail to start, socket missing, timer not enabled, cron usage detected, missing flock causing overlap.

Actions:
1. Confirm scheduling is systemd timers only
2. Ensure unit names and timer behavior match the receipt
3. Ensure tmpfiles/sysusers are installed and executed as intended
4. Add flock where required

Severity: P0 if breaks autoheal/maintenance/watchdog on Tier 0.

**Class D -- Distro Path Resolution / Polkit**

Symptoms: Polkit rules installed into wrong directory, hardcoded paths, distro config missing required keys.

Actions:
1. Verify `/etc/nftban/distros/*.conf` includes required keys
2. Ensure the resolver writes resolved paths into the receipt
3. Ensure all installation and audit logic reads polkit dir from receipt

Severity: P0 on Tier 0, P1 on Tier 1.

**Class E -- Receipt / Audit Contract**

Symptoms: Receipt missing fields, audit fails due to leftovers, receipt claims differ from actual system state.

Actions:
1. Treat receipt as authoritative; reconcile actual system state with receipt
2. Remove leftovers rather than ignoring them
3. Ensure generator feeds receipt directories and executable lists

Severity: P0 on Tier 0.

### Required Evidence for Closing a CI Issue

A CI failure is not "fixed" until:

- [ ] Root cause is identified (one of classes A-E)
- [ ] A patch is provided
- [ ] Tier 0 runs pass
- [ ] Receipt-based audit passes (`--strict`)
- [ ] No cron artifacts exist

### Anti-Patterns (Reject in Review)

| Anti-Pattern | Why It's Wrong |
|--------------|----------------|
| Replacing systemd timers with cron | Violates scheduling contract |
| Recursive chmod/chown "repair" logic | Bypasses FHS spec, race conditions |
| Hardcoding polkit rules dir | Breaks cross-distro compatibility |
| Writing to /etc as unprivileged service | Security violation |
| Distro-specific hacks instead of central configs | Causes drift, maintenance burden |
| Ignoring receipt audit failures | Masks real issues |

### Failure Quick Reference

| Error / Symptom | Class |
|-----------------|-------|
| `GLIBC_2.xx not found` | A |
| `permission denied` on script | B |
| `chown: invalid user` | B |
| `Unit not found` | C |
| `timer failed to start` | C |
| `polkit: no authorization` | D |
| `receipt validation failed` | E |
| `unknown unit in system` | E |

---

## See Also

- [Installation Guide](Installation-Guide) - Prerequisites and install procedures
- [Security Architecture](Security-Architecture) - Polkit, access control, FHS
- [FHS Compliance](FHS-Compliance) - Directory structure and permissions
- [Configuration Reference](Configuration-Reference) - Distro configuration variables

---

If NFTBan builds and passes receipt-based audit on Ubuntu 24.04, Debian 12, and Rocky 9, it is correct. Everything else is compatibility, not design input.
