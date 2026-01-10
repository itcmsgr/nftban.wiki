# NFTBan Security

NFTBan is infrastructure software that modifies firewall state. Security is a primary design requirement.

---

## Reporting Vulnerabilities

**Do NOT report security vulnerabilities through public GitHub issues.**

Report via email: security@itcms.gr

See the [Security Policy (SECURITY.md)](https://github.com/itcmsgr/nftban/blob/main/SECURITY.md) for:
- Vulnerability reporting process
- Disclosure timeline
- Supported versions by tier

---

## Security Documentation

| Document | Description |
|----------|-------------|
| [Security Architecture](Security-Architecture) | FHS Auto-Heal, Polkit integration, privilege boundaries |
| [Security Operations Guide](Security-Operations-Guide) | Hardening, monitoring, emergency procedures |
| [Groups and Permissions](Groups-and-Permissions) | Access control model, group membership |
| [SECURITY.md](https://github.com/itcmsgr/nftban/blob/main/SECURITY.md) | Vulnerability reporting, security model |

---

## Platform Security Tiers

Security fixes are prioritized by tier:

| Tier | Platforms | Priority |
|------|-----------|----------|
| **Tier 0** | Ubuntu 24.04, Debian 12, Rocky 9 | Immediate |
| **Tier 1** | Debian 13, Rocky 10, Ubuntu 26.04 | High |
| **Tier 2** | Ubuntu 22.04, Debian 11, Rocky 8 | Best-effort |

See [Supported Platforms](Supported-Platforms) for full platform contract.

---

## Security Model Summary

### Privilege Boundaries
- Dedicated `nftban` system user for runtime
- Root owns code and config (`/usr/lib/nftban`, `/etc/nftban`)
- Polkit for controlled privilege elevation (no sudo)

### Receipt-Driven Validation
- Installations produce `/var/lib/nftban/install-receipt.json`
- Drift (extra units, unexpected permissions) = security risk
- Receipt is authoritative for audit

### Scheduling Policy
- **systemd timers only** - cron is forbidden
- Maintenance timers are security features (SSH lockout prevention)

### Hardening
- Systemd sandboxing (NoNewPrivileges, ProtectSystem=strict, etc.)
- Filesystem permissions enforced by FHS spec
- Polkit rules are least-privilege and distro-resolved

---

## High-Risk Areas (Review Hotspots)

Changes to these require extra security review:

- systemd unit files, timers, sockets
- polkit rules or helpers
- nftables rule generation
- installer scripts and maintainer scripts (deb/rpm)
- receipt schema or validation logic
- any code paths that modify `/etc/nftban` or firewall state

---

## Related Documentation

- [CI Failure Classification](CI-Failure-Classification) - How CI failures are triaged
- [FHS Compliance](FHS-Compliance) - Filesystem hierarchy standard
- [Configuration Reference](Configuration-Reference) - Config file security
