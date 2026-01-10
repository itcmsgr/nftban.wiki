# CI Failure Classification Guide (2026)

This guide standardizes how NFTBan CI failures are diagnosed and resolved.
The goal is consistent triage and strict adherence to the Platform Contract.

---

## Severity Levels

### P0 — Release Blocker (Tier 0 failure)

Any failure on Tier 0 platforms is a hard stop:
- Ubuntu 24.04
- Debian 12
- Rocky Linux 9.x

**Action:** Must be fixed before any release.

### P1 — Future Readiness Regression (Tier 1 scheduled CI)

Failures on Tier 1 platforms (Rocky 10, Debian 13, Ubuntu 26.04) are tracked and fixed promptly but do not block Tier 0 releases unless they indicate an imminent Tier 0 regression.

**Action:** Track in issue, fix in next sprint.

### P2 — Legacy Compatibility (Tier 2)

Failures on Tier 2 platforms (Rocky/RHEL 8, Ubuntu 22.04, Debian 11) are best-effort and should not drive architecture.

**Action:** Fix if low-risk, otherwise document limitation.

---

## Failure Classes

### Class A — Build Toolchain / ABI

**Symptoms:**
- GLIBC version errors (e.g., `GLIBC_2.xx not found`)
- Missing symbols or incompatible libc/libpam links
- Go build failures due to toolchain mismatch

**Actions:**
1. Verify build host strategy: RPM builds on Rocky 9; DEB builds on Debian 12 or Ubuntu 22.04
2. Confirm the binary is not linked against too-new glibc
3. Reject "fixes" that raise minimum glibc without explicit contract change

**Owner:** Build/Release Engineering

**Severity:**
- P0 if on Tier 0
- P1 if on Tier 1

---

### Class B — Packaging / Filesystem Contract

**Symptoms:**
- Wrong file paths (`/usr/sbin` vs `/usr/bin`, `/usr/lib/nftban/bin` missing)
- Permissions incorrect (scripts installed 0644 but executed)
- Ownership drift (`/var/lib/nftban` not `root:nftban`)
- Missing generated outputs after fhs-spec changes
- Postinst/spec contains hardcoded mkdir/chmod/chown

**Actions:**
1. Confirm `build/fhs-spec.yaml` is canonical
2. Re-run generator and ensure generated artifacts are staged
3. Ensure install.sh and maint scripts do not create canonical dirs directly
4. Validate with receipt-based audit in strict mode

**Owner:** Packaging/Install Engineering

**Severity:** Typically P0 on Tier 0

---

### Class C — Systemd Units / Timers / Sockets

**Symptoms:**
- Units fail to start; socket missing; timer not enabled
- Timer cadence changed unexpectedly
- Cron usage detected
- Missing flock causing overlap

**Actions:**
1. Confirm scheduling is systemd timers only
2. Ensure unit names and timer behavior match the receipt
3. Ensure tmpfiles/sysusers are installed and executed as intended
4. Add flock where required (health check and other overlap-prone jobs)

**Owner:** Runtime Engineering

**Severity:** P0 if breaks autoheal/maintenance/watchdog on Tier 0

---

### Class D — Distro Path Resolution / Polkit

**Symptoms:**
- Polkit rules installed into wrong directory
- Hardcoded `/etc/polkit-1/rules.d` or `/usr/share/polkit-1/rules.d`
- Distro config missing required `polkit_rules_dir`
- Validation fails because resolver and receipt disagree

**Actions:**
1. Verify `/etc/nftban/distros/*.conf` includes required keys
2. Ensure the resolver writes resolved paths into the receipt
3. Ensure all installation and audit logic reads polkit dir from receipt

**Owner:** Platform Integration

**Severity:**
- P0 for Tier 0
- P1 for Tier 1

---

### Class E — Receipt / Audit Contract

**Symptoms:**
- Receipt missing fields required by schema
- Audit fails due to leftovers (unknown units not in receipt)
- Receipt claims installed/enabled differs from actual

**Actions:**
1. Treat receipt as authoritative; reconcile actual system state with receipt
2. Remove leftovers rather than "ignoring" them
3. Ensure generator feeds receipt directories and executable lists

**Owner:** QA/Release Engineering

**Severity:** P0 on Tier 0

---

## Required Evidence for Closing a CI Issue

A CI failure is not "fixed" until:

- [ ] Root cause is identified (one of classes A–E)
- [ ] A patch is provided
- [ ] Tier 0 runs pass
- [ ] Receipt-based audit passes (`--strict`)
- [ ] No cron artifacts exist

---

## Anti-Patterns (Reject in Review)

| Anti-Pattern | Why It's Wrong |
|--------------|----------------|
| Replacing systemd timers with cron "to make it work" | Violates scheduling contract |
| Recursive chmod/chown "repair" logic | Bypasses FHS spec, race conditions |
| Hardcoding polkit rules dir | Breaks cross-distro compatibility |
| Writing to /etc as unprivileged service | Security violation |
| Adding new distro-specific hacks instead of updating central distro configs | Causes drift, maintenance burden |
| Ignoring receipt audit failures | Masks real issues |

---

## Quick Reference: Failure → Class Mapping

| Error Message / Symptom | Class |
|-------------------------|-------|
| `GLIBC_2.xx not found` | A |
| `permission denied` on script | B |
| `chown: invalid user` | B |
| `Unit not found` | C |
| `timer failed to start` | C |
| `polkit: no authorization` | D |
| `receipt validation failed` | E |
| `unknown unit in system` | E |

---

*This guide is frozen for 2026.*
