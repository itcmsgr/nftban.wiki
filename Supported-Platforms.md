# Official Supported Platforms & Build Contract (2026)

This document defines the authoritative platform correlation and engineering contract for NFTBan as of January 2026.

**This is not informational only — it is binding for build strategy, CI/CD, packaging, and architectural decisions.**

If a platform or behavior is not described here, it is not a design input.

---

## Final Authoritative Correlation Table (Jan 2026)

| Generation | Red Hat Family (RPM) | Kernel | Debian/Ubuntu Family (DEB) | Kernel | Networking (NFT) |
|------------|----------------------|--------|---------------------------|--------|------------------|
| **Tier 1 – Future** | RHEL 10.1 / Rocky 10.1 / AlmaLinux 10.1 | 6.12 LTS | Ubuntu 26.04 / Debian 13 | 6.12 / 6.15+ | nftables 1.1 (legacy removed) |
| **Tier 0 – Focus** | RHEL 9.7 / Rocky 9.7 / AlmaLinux 9.7 | 5.14* | Ubuntu 24.04 / Debian 12 | 6.8 / 6.1 | nftables 1.0 (native) |
| **Tier 2 – Legacy** | RHEL 8.10 / Rocky 8.10 / AlmaLinux 8.10 | 4.18 | Ubuntu 22.04 / Debian 11 | 5.15 / 5.10 | nftables 0.9 (hybrid) |

### Legend

- **Tier 0 (Focus):** must build, test, and pass receipt-based audit
- **Tier 1 (Future):** planned targets; architecture must accommodate, CI is limited/scheduled
- **Tier 2 (Legacy):** best-effort compatibility only; no new design decisions

---

## Platform Support Policy

### Tier 0 — Current Focus (Authoritative)

NFTBan must build, package, and validate correctly on:

- **Ubuntu 24.04 LTS**
- **Debian 12**
- **Rocky Linux 9.x**

Passing receipt-based validation on these platforms defines correctness.

### Tier 1 — Future Targets (Planned, Limited CI)

These platforms define forward compatibility requirements:

- **Rocky Linux 10.x** (released June 11, 2025)
- **Debian 13** (released Aug 9, 2025)
- **Ubuntu 26.04 LTS** (scheduled April 23, 2026)

**Rules:**
- Supported via architecture and central distro configs
- Periodic CI validation (nightly/weekly)
- No hardcoded kernel, nftables, or systemd assumptions

### Tier 2 — Legacy Compatibility (Do Not Design Around)

- **Rocky/RHEL 8.x**
- **Ubuntu 22.04 LTS**
- **Debian 11**

**Rules:**
- Must not break catastrophically
- No new features or architectural concessions
- Fixes accepted only if low-risk

---

## Lock-In Technical Requirements (Engineering Contract)

### 1. Build Host Strategy — Build Old, Run New

To guarantee forward compatibility:

| Package | Build Host | Result |
|---------|------------|--------|
| **RPM** | Rocky Linux 9 | glibc 2.34 ensures binaries run on Rocky 10+ |
| **DEB** | Debian 12 or Ubuntu 22.04 | Guarantees compatibility with Ubuntu 26.04 (prevents `GLIBC_x.y not found`) |

**This rule is mandatory for CI and release pipelines.**

### 2. nftables / Networking Standard (2026)

Legacy iptables kernel modules are removed in Tier 1 platforms.
**Only nftables is supported.**

**Requirements:**
- Use `nft` CLI or libnftables (≥ 1.1)
- Always use the `inet` family (IPv4 + IPv6 unified)

**Standard rule syntax:**
```bash
nft add rule inet filter input tcp dport 22 accept
```

iptables compatibility layers must not be relied upon.

### 3. System Paths & Polkit (Receipt-Driven)

NFTBan uses a receipt-based architecture.
All distro-specific paths must be resolved centrally and recorded in the installation receipt.

**Required distro config keys** (`/etc/nftban/distros/*.conf`):
```ini
[paths]
nft = /usr/sbin/nft
systemctl = /bin/systemctl
polkit_rules_dir = ...
journalctl = /usr/bin/journalctl
```

**Polkit rules directory:**

| Family | Path |
|--------|------|
| Debian / Ubuntu | `/usr/share/polkit-1/rules.d` |
| RHEL / Rocky | `/etc/polkit-1/rules.d` |

Validation must check against the receipt, not OS detection or hardcoded paths.

### 4. Kernel Baseline Policy

- **Tier 0 / Tier 1 target:** Linux 6.12 LTS features
- **Fallback support:** RHEL 9's 5.14 backports
- No assumptions may require newer kernel features without graceful fallback

---

## CI Matrix (Final)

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
| Rocky/RHEL 8 | 2 |
| Ubuntu 22.04 | 2 |
| Debian 11 | 2 |

---

## Distro Configuration Files

For each supported distro, exactly one config exists under:
```
/etc/nftban/distros/
```

### Tier 0 Configs (required now)
- `ubuntu-24.04.conf`
- `debian-12.conf`
- `rocky-9.conf`

### Tier 1 Configs (required for planning)
- `ubuntu-26.04.conf` (when release is real)
- `debian-13.conf`
- `rocky-10.conf`

### Tier 2 Configs (legacy)
- `ubuntu-22.04.conf`
- `debian-11.conf`
- `rocky-8.conf`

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

Resolved values are written to the installation receipt.
Validation must check against receipt, not distro detection.

---

## Final Rule of Thumb

**If NFTBan builds and passes receipt-based audit on Ubuntu 24.04, Debian 12, and Rocky 9, it is correct.**

Everything else is compatibility, not design input.

---

*This section is frozen for 2026.*
