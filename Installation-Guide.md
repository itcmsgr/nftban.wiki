# Installation Guide

> Type: Troubleshooting / Getting Started
> Scope: Install, upgrade, repair, uninstall
> Since: v1.73.0 (Go installer)
> **Current development status:** This page includes behavior merged to main for the
> upcoming **v1.229.12** release. **v1.229.12 has not yet been published** — the latest
> published release is **v1.229.11**. Where behavior differs from v1.229.11, it is
> explicitly identified below.

> Terminology: [Glossary & Vocabulary](Glossary-and-Vocabulary)

---

## Purpose

> See also: [Architecture](Architecture-Overview) | [Supported Platforms](Supported-Platforms) | [Configuration](Configuration-Reference)

This page covers installing NFTBan via package (DEB/RPM) or from source.
The installer enforces the system contract on the kernel: after install,
the kernel must contain the required nftables schema and the validator must
report PROTECTED or IDLE.

The Go installer (`nftban-installer`) manages this lifecycle through a
5-phase state machine with conflict detection and SSH safety.

---

## Prerequisites

- **Linux**: Rocky/Alma/RHEL 9+, Ubuntu 22.04+, Debian 12+
- **nftables**: 1.0+ (native backend — no iptables translation)
- **Bash**: 4.4+
- **systemd**: 252+ (sysusers.d, tmpfiles.d support)
- **jq**: JSON processor (auto-installed by package)
- **Root access**: Required for nftables and systemd operations

**Verify nftables:**
```bash
nft --version    # Must be 1.0+
nft list tables  # Must not error
```

---

## Package Install (Recommended)

### Ubuntu 24.04 / Debian 12 (Tier 0)

```bash
wget https://github.com/itcmsgr/nftban/releases/latest/download/nftban-ubuntu24.04-amd64.deb
sudo apt install -y ./nftban-ubuntu24.04-amd64.deb
```

### Rocky / AlmaLinux / RHEL 9 (Tier 0)

```bash
wget https://github.com/itcmsgr/nftban/releases/latest/download/nftban-el9-x86_64.rpm
sudo dnf install -y ./nftban-el9-x86_64.rpm
```

See [Supported Platforms](Supported-Platforms) for full tier matrix and
additional distributions.

---

## Install Pipeline (5-Phase State Machine)

The Go installer (`nftban-installer`) runs a 5-phase pipeline. Each phase
must succeed before the next begins. If any phase fails, the install stops
and the existing firewall is preserved.

```
Phase 1: DETECT
  ├── SSH port detection (4 sources)
  ├── Conflicting firewall detection
  ├── Panel auto-detection
  └── Authority classification

Phase 2: PREPARE
  ├── Create system user/group
  ├── Create FHS directories
  └── Emergency SSH table (safety net)

Phase 3: SWITCH
  ├── Disable conflicting firewalls (if TAKEOVER)
  ├── Load nftables schema
  └── Atomic table replacement

Phase 4: CONFIGURE
  ├── Apply panel-specific config
  ├── Set SSH port in firewall rules
  └── Enable base services

Phase 5: VALIDATE
  ├── Run Go kernel validator
  ├── Verify structural integrity
  └── Write install state file
```

### Install outcomes

| State | Exit code | Meaning |
|---|---|---|
| **COMMITTED** | 0 | Install complete, NFTBan is authority |
| **DEGRADED** | 1 | Partial success — firewall may need manual attention |
| **FAILED** | 2 | Critical phase failed — existing firewall may not be running |
| **ABORTED** | 3 | Conflicts detected, takeover not approved — existing firewall UNCHANGED |

---

## Authority Model

The installer classifies the host into one of four authority decisions:

| Decision | Meaning | When |
|---|---|---|
| **FRESH** | No conflicting firewalls. Clean install. | No CSF/UFW/firewalld/iptables detected |
| **UPDATE** | NFTBan already owns the firewall. Upgrade. | Previous NFTBan install detected |
| **TAKEOVER** | Conflicts exist, approval granted. | CSF/UFW/firewalld detected + `NFTBAN_TAKEOVER=1` or panel auto-approve |
| **ABORT** | Conflicts exist, no approval. Existing firewall kept. | Conflicts detected, no takeover flag |

### Conflict detection

The installer checks for these conflicting firewalls:

| Firewall | Detection method |
|---|---|
| CSF | `csf.service` + `lfd.service` |
| UFW | `ufw.service` |
| firewalld | `firewalld.service` |
| iptables | `iptables.service` |
| Ghost nft tables | Tables containing `firewalld` or `filter/nat/mangle` substrings |

### Panel auto-approval

On hosts with detected panels (cPanel, DirectAdmin, Plesk, CyberPanel, Hestia,
VestaCP, CWP, InterWorx), the installer auto-approves takeover — no
`NFTBAN_TAKEOVER=1` environment variable needed.

### Non-panel hosts with conflicts

Package install runs in a scriptlet with no stdin. If conflicts exist and no
panel is detected, the install **ABORTs** (exit 3). The banner tells the
operator to re-run with `NFTBAN_TAKEOVER=1`:

```bash
NFTBAN_TAKEOVER=1 dpkg --configure nftban-core   # DEB
NFTBAN_TAKEOVER=1 rpm -ivh nftban-*.rpm           # RPM
```

---

## SSH Port Safety

The installer detects the SSH port from 4 sources (in priority order):

1. `ss -tlnp` (live listener)
2. `/etc/ssh/sshd_config` + `sshd_config.d/*.conf`
3. `/var/lib/nftban/state/ssh_port_active.state` (state file)
4. `/etc/nftban/nftban.conf.local` (explicit config)

During Phase 2 (PREPARE), the installer creates an **emergency SSH table**
that ensures SSH access is preserved even if the main schema fails to load.
This is a separate safety mechanism from the main nftban table.

---

## Repair

If a previous install failed or left the system in DEGRADED state:

```bash
sudo nftban-installer --repair
```

Repair resumes from the last failed phase using the install state file
(`/var/lib/nftban/state/install_state`) and re-runs that phase **in full**. For a
`FAILED_REBUILD` state that is the entire Switch phase — emergency SSH injection,
ghost-table cleanup, and another complete firewall rebuild.

> ⛔ **Collect evidence before you repair.** Repair overwrites the state that explains
> the incident. Run `nftban support` first and preserve the bundle. On v1.229.11 use the
> plain form — `--output` does not work on that release. See
> [Support Bundle & Incident Diagnostics](Support-Bundle-and-Incident-Diagnostics).

### A terminal verdict is not the same as a broken firewall

An installer run can report a terminal failure while the firewall is healthy and
enforcing. Check protection state directly before assuming the host is exposed:

```bash
nft list tables
systemctl is-active nftables nftband
nftban health
```

The installer's global wall-clock budget is **300 seconds**, in v1.229.11 as well as on
main. A firewall rebuild is exempt from it by policy and can legitimately run longer on
hosts with large feed sets.

- **v1.229.11 (current published release):** a successful long rebuild **can still** be
  recorded as `FAILED_REBUILD`, and `nftban update` imposes a separate 30-second timeout
  on the rebuild subprocess. The budget is not written to the log.
- **main / upcoming v1.229.12 (not yet published):** a successful long rebuild is no
  longer converted into a `FAILED_REBUILD` verdict, the separate 30-second `update` door
  is closed, and the budget is logged as `installer global budget=300s deadline=...`.

Note also that the installer checks its deadline when **entering** a phase, so a timeout
error naming a phase may mean that phase never started. Cross-check against the rebuild
start/end pairs in the support bundle before attributing the failure to a phase.

**A rebuild that never returns is not bounded.** NFTBan has no progress-aware
supervision and cannot currently distinguish a long rebuild from a hung one.

---

## What the Installer Creates

The installer enforces the nftables schema into the kernel. After a successful
install, the kernel contains:

- 2 tables (`ip nftban`, `ip6 nftban`)
- 3 base chains per family (input with drop policy, forward, output)
- 7 pipeline anchors in strict order
- Required sets (whitelist, blacklist, port sets)
- Module helper chains (if modules enabled)

See [NFT Schema & Validator Model](NFT-Schema-Validation) for the full
structural contract and required objects.

The validator runs as Phase 5 (VALIDATE) and confirms the kernel matches
expectations. If validation fails, the install reports DEGRADED or FAILED.

---

## Post-Install

After install, verify the system:

```bash
# Check health (kernel-derived truth)
nftban health

# Check validator directly
nftban validate --json | jq '.status'

# Enable modules as needed
nftban ddos enable
nftban portscan enable
nftban login enable
```

Configuration goes in `.local` files (survives upgrades):
```bash
# Example: enable DDoS
echo 'DDOS_ENABLED="true"' > /etc/nftban/conf.d/ddos/main.conf.local
nftban ddos enable
```

See [Configuration Reference](Configuration-Reference) for all config keys.

---

## Updating / Upgrading NFTBan

There are two supported paths. Use the package path when you manage NFTBan with your
distribution's package manager; use `nftban update` when you want NFTBan to fetch,
back up, apply and verify the update itself.

### Package upgrade

```bash
# DEB
sudo apt install -y ./nftban-ubuntu24.04-amd64.deb

# RPM
sudo dnf install -y ./nftban-el9-x86_64.rpm
```

Package upgrades preserve:
- All `.conf.local` override files
- Whitelist and blacklist data
- State files and ban history
- Kernel rules (atomic rebuild on upgrade)

### `nftban update`

```bash
nftban update check          # is a newer version available?
nftban update status         # current version and update configuration
nftban update                # fetch, back up, apply, verify
nftban update list           # available backups
nftban update history        # past update runs   (--json supported)
nftban update rollback       # restore the newest backup
```

Source-selecting forms — `nftban update github [VERSION]`, `nftban update git [BRANCH]`,
`nftban update local /path/to/nftban` — target a specific origin instead of the default
channel. `nftban update auto enable --email admin@example.com` schedules unattended
updates; `nftban update auto status` / `auto disable` manage it.

Requires root. See [CLI Commands Reference](CLI-Commands-Reference) for the full
subcommand list.

### What a normal update does

1. **Backs up first.** A single archive of the installed tree is written to
   `/var/lib/nftban/update-backups/` *before* anything is installed. If the backup step
   fails the update aborts, unless you pass `--force`.
2. **Applies the new version.**
3. **Rebuilds the firewall** — rendered, dry-run validated with `nft -c -f`, then loaded
   in one `nft -f` transaction. Protection-module chains are re-applied afterwards.
4. **Verifies before declaring success** (any of these failing means roll back):
   - the `nftban` table is present in the kernel,
   - every detected SSH port is present both in the live kernel set **and** in durable
     config — the lockout guard,
   - `nftband` is active, the installed VERSION matches, and the Go validator passes.

### Verify an update succeeded

```bash
nftban version
nft list tables                      # expect: table ip nftban, table ip6 nftban
systemctl is-active nftables nftband
nftban health
```

`nftban health` is the authoritative check — CLI output alone is a report, not proof of
enforcement.

### If an update fails

**Collect evidence before you repair.** A repair overwrites the state that explains what
happened.

```bash
nftban support                       # writes /tmp/nftban-support-<timestamp>.tar.gz
cp /tmp/nftban-support-*.tar.gz /root/
```

> On **v1.229.11**, the current published release, use the plain form above.
> `nftban support --output DIR` works on current main / the unpublished v1.229.12.

Then read the result before acting — see
[Support Bundle & Incident Diagnostics](Support-Bundle-and-Incident-Diagnostics). In
particular, a terminal installer verdict does **not** by itself mean the host is
unprotected; check protection state directly with the commands above.

To undo an update, `nftban update rollback` restores the newest backup. Rollback is
destructive and cannot be undone — run `nftban update list` first.

### A note on rebuild duration

A firewall rebuild on a host with large feed sets can run for several minutes. That is
not, by itself, a fault. NFTBan cannot currently distinguish a long rebuild from a hung
one, so if a rebuild appears stuck, diagnose it from outside the installer rather than
assuming a timeout will resolve it. See
[Known Limitations](Known-Limitations-and-Validation-Scope).

### Generated configuration

`/etc/nftban/nftables.conf` is a **generated runtime artifact**, not an operator
configuration file. NFTBan renders it from the packaged template at
`/usr/lib/nftban/templates/nftables.conf.tpl` to a temporary file, then publishes it
over that path — including SELinux labeling — on every firewall reload or rebuild. It
does **not** merge or preserve arbitrary operator content.

> **Direct edits to `/etc/nftban/nftables.conf` are not retained.** The next reload or
> rebuild replaces the file. This has always been true of the runtime; earlier package
> metadata implied otherwise by declaring the file protected configuration.

The file is still installed by both DEB and RPM. What changed is that it is no longer
declared operator-owned: it is not a dpkg conffile and not RPM `%config(noreplace)`.

**Persistent operator settings** belong in `/etc/nftban/nftban.conf.local` and the files
under `/etc/nftban/conf.d/`, which upgrades preserve — see
[Configuration Reference](Configuration-Reference).

#### If you edited that file before upgrading

Upgrades from v1.229.11 and earlier detect unrecognised content and preserve it before
replacing:

- **DEB** — copies it to `/var/lib/nftban/update-backups/` as
  `nftables.conf.pre-1.229.12-ownership-transition.<timestamp>` (mode `0600`), verifies
  the copy by SHA-256, and **aborts the upgrade** if preservation cannot be proven. The
  transition is also recorded in `/var/log/nftban/installer.log`, which the support
  bundle collects.
- **RPM** — preserves it natively as `.rpmsave`.

Your edits are kept, but they are no longer applied. Move anything you still need into
`nftban.conf.local` or the appropriate `conf.d/` file.

---

## Uninstall

```bash
# DEB
sudo apt remove nftban-core
sudo apt purge nftban-core    # also removes config

# RPM
sudo dnf remove nftban-core
```

DEB purge creates a config backup at `/var/tmp/nftban-config-backup-<timestamp>`.

**CSF restoration warning:** If NFTBan took over from CSF, uninstalling NFTBan
does NOT automatically restore CSF. The operator must manually re-enable CSF
services and restore configuration. See the CSF documentation for restoration.

---

## Verification (MANDATORY)

```bash
# Verify install state
cat /var/lib/nftban/state/install_state

# Verify kernel structure
nft list tables
# Expected: "table ip nftban" and "table ip6 nftban"

# Verify health
nftban validate --json | jq '.status'
# Expected: "protected" or "idle"

# Verify SSH port is in firewall
nft list set ip nftban tcp_ports_in
# Must include your SSH port
```

---

## Design Principle

The installer enforces the kernel truth model:

1. **Configuration is intent** — the operator declares what should be enabled
2. **Installer enforces intent** — transforms config into kernel state
3. **Validator verifies reality** — confirms kernel matches expectations
4. **CLI reports derived state** — presents validator output to operator

This model is invariant across install methods and implementation changes.
The installer's role is to bring the kernel from "no NFTBan" to "schema
loaded + validator reports PROTECTED." Everything after that is runtime.

---

## Limitations

- **Source install does not use the Go installer.** `install.sh` is a v1.56-era
  path without the 5-phase pipeline, authority model, emergency SSH table,
  or install state tracking. Package install is recommended.
- **CSF takeover is not reversible automatically.** Uninstall does not restore
  CSF services, cron jobs, or renamed binaries.
- **Install state file is not documented for operators.** The 16-field state
  file at `/var/lib/nftban/state/install_state` requires reading Go source
  to interpret.
- **DEB purge creates backup; source uninstall does not.**
