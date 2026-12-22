# Installation Guide

> Type: Troubleshooting / Getting Started
> Scope: Install, upgrade, repair, uninstall
> Since: v1.73.0 (Go installer)
> Terminology: [Glossary & Vocabulary](Glossary-and-Vocabulary)
> Last verified: v1.237.0 (2026-11-23) for prerequisites, package install, takeover,
> exit codes, repair, uninstall and limitations. Install-phase internals and the update
> procedure were not re-verified in this pass.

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

- **Linux, x86_64 (amd64) only**: Rocky / AlmaLinux / RHEL 9 and 10, Ubuntu 22.04 /
  24.04 / 26.04, Debian 12 / 13. Tiers: [Supported Platforms](Supported-Platforms).
  No ARM64 packages are published.
- **Packages pulled in by the NFTBan package** (as declared in v1.237.0): `nftables`
  (≥ 0.9.0), `bash` (≥ 4.0), `systemd`, `jq`, `curl`, `polkit`, `logrotate` and
  others. Use the versions your distribution ships; install with your package manager
  so they are resolved.
- **Root access**: required for nftables and systemd operations.

NFTBan uses the nftables backend directly; no iptables translation is involved.

**Verify nftables:**
```bash
nft --version
nft list tables  # Must not error
```

---

## Package Install (Recommended)

Use the package that matches your distribution exactly. Packages are x86_64 (amd64)
only. The `releases/latest/download/` URLs always point at the latest published
release; the full asset list and checksums are on
[GitHub Releases](https://github.com/itcmsgr/nftban/releases/latest).

| Distribution | Tier | Package |
|---|---|---|
| Ubuntu 24.04 | 0 | `nftban-ubuntu24.04-amd64.deb` |
| Debian 12 | 0 | `nftban-debian12-amd64.deb` |
| Rocky / AlmaLinux / RHEL 9 | 0 | `nftban-el9-x86_64.rpm` |
| Ubuntu 26.04 | 1 | `nftban-ubuntu26.04-amd64.deb` |
| Debian 13 | 1 | `nftban-debian13-amd64.deb` |
| Rocky / AlmaLinux / RHEL 10 | 1 | `nftban-el10-x86_64.rpm` |
| Ubuntu 22.04 | 2 | `nftban-ubuntu22.04-amd64.deb` |

> **Where the EL packages are tested:** the EL9 and EL10 RPMs are built on Rocky Linux 9 and AlmaLinux 10 and
> are used unchanged on RHEL. Qualification on genuine Red Hat Enterprise Linux 9 and 10 is planned for v1.239;
> the tested RHEL minor versions will be listed in [Supported Platforms](Supported-Platforms) after package
> acceptance.

### Debian / Ubuntu (example: Ubuntu 24.04)

Run as root:

```bash
wget https://github.com/itcmsgr/nftban/releases/latest/download/nftban-ubuntu24.04-amd64.deb
apt update &&
apt install -y ./nftban-ubuntu24.04-amd64.deb
```

For Debian 12 use `nftban-debian12-amd64.deb` in both lines; the same pattern applies to
the other DEB packages in the table. Run `apt update` first so the dependencies resolve.

### Rocky / AlmaLinux / RHEL (example: EL9)

Run as root:

```bash
wget https://github.com/itcmsgr/nftban/releases/latest/download/nftban-el9-x86_64.rpm
dnf install -y ./nftban-el9-x86_64.rpm
```

For EL10 use `nftban-el10-x86_64.rpm`. Keep the `./`: without it, `dnf` treats the
argument as a package name.

See [Supported Platforms](Supported-Platforms) for the tier definitions. To verify the
downloaded package against the release checksums, see
[Binary Verification](Binary-Verification-SLSA).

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
| — | 75 | Another installer run holds the installer lock; nothing was done. Retry after it finishes. |

---

## Authority Model

The installer classifies the host into one of these authority decisions (as of v1.237.0):

| Decision | Meaning | When |
|---|---|---|
| **FRESH** | No conflicting firewalls. Clean install. | No CSF/UFW/firewalld/iptables detected |
| **UPDATE** | NFTBan already owns the firewall. Upgrade. | Previous NFTBan install detected |
| **AMBIGUOUS** | NFTBan artifacts present, but not table + chain + running daemon together | e.g. orphan table, daemon without table. Emergency SSH access is injected before any change. |
| **TAKEOVER** | Conflicts exist, approval granted. | CSF/UFW/firewalld/iptables detected + `NFTBAN_TAKEOVER=1`, `--takeover`, or panel auto-approval when explicitly enabled |
| **ABORT** | Conflicts exist, no approval. Existing firewall kept. | Conflicts detected, no approval |

### Conflict detection

The installer checks for these conflicting firewalls:

| Firewall | Detection method |
|---|---|
| CSF | `csf.service` + `lfd.service` |
| UFW | `ufw.service` |
| firewalld | `firewalld.service` |
| iptables | `iptables.service` |

Leftover nftables tables from other tools (for example a `firewalld` table, or
`filter`/`nat`/`mangle` tables without a running service) are logged as observations.
On their own they are not conflicts.

### Panel auto-approval (off by default)

A detected control panel does **not** approve takeover by itself (since v1.100). Panel
presence approves takeover only when the installer runs with `--panel-auto-takeover`
or with `NFTBAN_PANEL_AUTO_TAKEOVER=1` in its environment.

### Hosts with conflicts

Package install runs in a scriptlet with no stdin. If conflicts exist and takeover is
not approved, the install **ABORTs** (exit 3): the package is installed, but the
NFTBan firewall is not active and the existing firewall is unchanged. The installer
prints the command to continue. To approve takeover, run as root:

```bash
NFTBAN_TAKEOVER=1 /usr/lib/nftban/bin/nftban-installer --repair
```

Keep the variable on the same line as the command. If you reach root through `sudo`, a
separate `export` line in your own shell is dropped by sudo's default `env_reset`. Re-running `dpkg --configure` does not work here,
because dpkg already considers the package configured.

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

If a previous install failed or left the system in DEGRADED state, run as root:

```bash
/usr/lib/nftban/bin/nftban-installer --repair
```

Repair resumes from the last failed phase using the install state file
(`/var/lib/nftban/state/install_state`) and re-runs that phase **in full**. For a
`FAILED_REBUILD` state that is the entire Switch phase — emergency SSH injection,
ghost-table cleanup, and another complete firewall rebuild.

> ⛔ **Collect evidence before you repair.** Repair overwrites the state that explains
> the incident. Run `nftban support` first and preserve the bundle
> (`nftban support --output DIR` writes it to `DIR`; on v1.229.11 and earlier `--output`
> does not work, use the plain form). See
> [Support Bundle & Incident Diagnostics](Support-Bundle-and-Incident-Diagnostics).

### A terminal verdict is not the same as a broken firewall

An installer run can report a terminal failure while the firewall is healthy and
enforcing. Check protection state directly before assuming the host is exposed:

```bash
nft list tables
systemctl is-active nftables nftband
nftban health
```

The installer's global wall-clock budget is **300 seconds** (v1.229.11 and later). A
firewall rebuild is exempt from it by policy and can legitimately run longer on
hosts with large feed sets.

- **As of v1.229.12** a successful long rebuild is no longer converted into a
  `FAILED_REBUILD` verdict, the separate 30-second `update` door is closed, and the budget
  is logged as `installer global budget=300s deadline=...`.
- **On v1.229.11 and earlier** a successful long rebuild can still be recorded as
  `FAILED_REBUILD`, and `nftban update` imposes a separate 30-second timeout on the
  rebuild subprocess. The budget is not written to the log.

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
echo 'DDOS_ENABLED="true"' >> /etc/nftban/conf.d/ddos/main.conf.local   # append; '>' would erase existing overrides
nftban ddos enable
```

See [Configuration Reference](Configuration-Reference) for all config keys.

---

### Installation result report (v1.238.4)

NFTBan sends the installation result only with explicit consent.

**When a report is sent.** Only if `COMMUNITY_STATS_ENABLED=yes` is set in
`/etc/nftban/conf.d/community_stats.conf`. When COMMUNITY_STATS_ENABLED is not set to yes, the
installer neither writes nor sends an installation result report. With it, DEB and RPM
installations send the report once, over HTTPS. A failed send does not fail the installation.

**What the report contains.** The payload fields are `event` (`install_result`), `version`,
`distro`, `arch`, `package_type` (`deb`, `rpm`, or `unknown`), `health_state` (the firewall
protection verdict) and `timestamp`.

**Two settings with different roles.**
- `COMMUNITY_STATS_ENABLED` controls whether the installer sends an installation result report.
- By default, the report contains no installation identifier. If `COMMUNITY_STATS_ANONYMIZE=no`
  and a community participant ID is configured, the report includes that ID as `node_id`. The
  participant ID is random, created when you opted in, and not derived from the machine.

The receiving server can see the connection's source IP address. The report itself contains no
source IP field.

Details, including the daily statistics submission: [Community Statistics and
Consent](Community-Statistics-and-Consent).

## Updating / Upgrading NFTBan

There are two supported paths. Use the package path when you manage NFTBan with your
distribution's package manager; use `nftban update` when you want NFTBan to fetch,
back up, apply and verify the update itself.

### Package upgrade

Run as root:

```bash
# DEB (download the new package first, as in Package Install)
apt update &&
apt install -y ./nftban-ubuntu24.04-amd64.deb

# RPM
dnf install -y ./nftban-el9-x86_64.rpm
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

> `nftban support --output DIR` writes the bundle straight to `DIR` (v1.229.12 and
> later). On v1.229.11 and earlier it exits 1 and produces no bundle; use the plain form.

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

Run as root:

```bash
# DEB
apt remove nftban-core
apt purge nftban-core    # also removes config

# RPM
dnf remove nftban-core
```

DEB purge copies `/etc/nftban` (and `/var/lib/nftban/state`) to
`/var/tmp/nftban-config-backup-<timestamp>` before it removes `/etc/nftban`. RPM
removal leaves `/etc/nftban` in place.

**As of v1.238.4 (#1508; DEB only).** The backup is a private directory created
with `mktemp -d /var/tmp/nftban-config-backup-XXXXXXXX` (`root:root 0700`) holding
`0600` tar archives:
- `apt remove` takes the copy, because it is the last step that still sees the shipped
  config files (dpkg deletes them right after);
- `apt purge` reuses that copy only if it is still valid (`root:root 0700`, not a
  symlink, archive present), adds `etc-nftban-at-purge.tar`, and deletes `/etc/nftban`
  and `/var/lib/nftban` only when a backup exists;
- the purge prints where the backup is, what it contains, how to remove it, and a
  restore command that checks ownership and mode before it extracts.

Edits made to shipped config files after `apt remove` are deleted by dpkg before the
purge runs; the remove step says so. The backup is kept until you delete it.

**As of v1.238.4 (#1523 via #1526).** Package removal deletes the `nftban` tables only while it holds the firewall
write lock (`/run/nftban-writers/nft_writers.lock`, waiting at most 60 s). If another
writer keeps the lock, the tables are left in place, the existing nftban rules stay
active, and removal prints a command for root that removes them later under the same
lock:
`flock -w 60 /run/nftban-writers/nft_writers.lock sh -c 'nft delete table ip nftban; nft delete table ip6 nftban'`.

**Firewall restoration:** uninstalling NFTBan does not re-arm a firewall it took over
(CSF, firewalld, UFW). The reverse of takeover is `nftban firewall restore <target>`
(for example `nftban firewall restore csf`), or
`/usr/lib/nftban/bin/nftban-installer --mode=restore`. See
[CLI Commands Reference](CLI-Commands-Reference).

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

- **Source install needs the installer binary.** `install.sh` is a thin bootstrap
  that runs `nftban-installer --source --mode=install` (from `bin/` in the source tree,
  else `/usr/lib/nftban/bin/`). If neither exists it stops and points to
  `install/download-binaries.sh`. Package install is recommended.
- **Takeover is not reversed by uninstall.** Use `nftban firewall restore <target>`
  before or instead of relying on removal.
- **Install state file is not documented for operators.** The 16-field state
  file at `/var/lib/nftban/state/install_state` requires reading Go source
  to interpret.
- **DEB purge creates a backup copy; RPM removal keeps `/etc/nftban` in place.**

---

**Validation:** the edit for v1.240.0 changes only how root is stated. The install, repair and remove commands: not yet verified again for v1.240.0; the versions at the top of this page apply.
