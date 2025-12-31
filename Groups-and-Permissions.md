# NFTBAN Groups & Permissions

**Complete guide to NFTBAN's group-based security model**

> **NFTBAN** is an enterprise-grade firewall management engine built on Linux nftables. Security is foundational to the architecture, using Polkit-based privilege separation with no sudo required for service management.

---

## The Four Groups

NFTBAN v1.0 uses a **4-group security model** for granular access control:

| Group | Purpose | Members | Permissions |
|-------|---------|---------|-------------|
| **nftban** | Operators (CLI & Web GUI) | Admins, operators, GUI users | Full service management, read configs, CLI access, GUI access |
| **nftban-auditor** | Read-only audit | Security auditors | Read logs & reports only, no modifications |
| **nftban-panel** | Panel integration | Panel service accounts (DA, cPanel, etc.) | Limited reload-only access for hosting panels |
| **nftban** (user) | System daemon | System user only | File ownership for `/var/lib/nftban`, `/var/log/nftban` |

> **IMPORTANT:** Human operators go in the `nftban` **group**. The `nftban` **system user** owns daemon files.

---

## Group 1: `nftban` (Operators - CLI & Web GUI)

**Purpose:** Human operators managing the firewall via CLI or Web GUI

**Members:**
```bash
$ getent group nftban
nftban:x:994:admin,operator,webuser
```

**Who should be in this group:**
- System administrators managing firewalls
- Operators using CLI commands (`nftban ban`, `nftban stats`, etc.)
- Users accessing the Web GUI
- Anyone who needs to manage NFTBAN services

**How to add users:**
```bash
# Add user to nftban group
sudo usermod -aG nftban username

# Verify membership
id username

# User must re-login for group to take effect
# Or use: newgrp nftban
```

**File Ownership Note:**
```bash
# The nftban SYSTEM USER (not group members) owns daemon files
drwxr-x---. 5 nftban nftban /var/lib/nftban/
drwxr-x---. 2 nftban nftban /var/log/nftban/
drwxr-x---. 2 nftban nftban /var/cache/nftban/
```

---

## Group 2: `nftban-auditor` (Read-Only Auditors)

**Purpose:** Human operators - CLI commands and Web GUI access

**Members:**
```bash
$ getent group nftban-cli
nftban-cli:x:993:myavoulvou,admin,operator
```

**Who should be in this group:**
- System administrators managing firewalls
- Operators using CLI commands (`nftban ban`, `nftban stats`, etc.)
- Users accessing the Web GUI
- **NOT** the `nftban` system user (that's in the `nftban` daemon group)

**How to add users:**
```bash
# Add user to nftban-cli group
sudo usermod -aG nftban-cli username

# Verify membership
id username

# User must re-login for group to take effect
# Or use: newgrp nftban
```

**Permissions:**

### File Access
```bash
# READ config files (via group ownership)
/etc/nftban/*.conf              r-- (group read)
/etc/nftban/conf.d/*.conf       r-- (group read)

# READ runtime data
/var/lib/nftban/*               r-- (group read)

# READ logs
/var/log/nftban/*               r-- (group read)
```

### Polkit Authorization

Members of the `nftban-cli` group can:

```bash
# Manage NFTBan services (NO sudo needed!)
systemctl start nftban-core.service
systemctl stop nftban-core.service
systemctl restart nftban-login-monitor.service
systemctl enable nftban-suricata.service

# Manage Suricata services
systemctl restart suricata.service
systemctl enable suricata-update.timer

# Run auth helper (for Web GUI)
pkexec /usr/libexec/nftban-auth-helper
```

### CLI Commands (No Polkit needed)

```bash
# These commands work as regular user in nftban-cli group:
nftban status
nftban stats
nftban list
nftban search 1.2.3.4
nftban firewall check 1.2.3.4
nftban firewall stats
nftban feeds list
nftban feeds status
nftban ddos status
nftban geoban list
nftban health check
nftban fhs status
nftban report generate
nftban whitelist list
nftban login status
nftban portscan status
```

### Commands Requiring Root

```bash
# These require sudo (write operations):
sudo nftban ban 1.2.3.4
sudo nftban unban 1.2.3.4
sudo nftban whitelist add 10.0.0.1
sudo nftban feeds enable FIREHOL_LEVEL1
sudo nftban feeds update
sudo nftban ddos enable
sudo nftban geoban block CN
sudo nftban health fix all
sudo nftban firewall reload
sudo nftban wizard
```

### Web GUI Access

**URL:** `https://SERVER:3940`

**Authentication:** PAM (system users in `nftban-cli` group)

> **⚠️ SECURITY: Root login is BLOCKED by design.** The authentication daemon explicitly rejects root login attempts. This is a security hardening measure - use a regular user account in the `nftban-cli` group instead.

Users in the `nftban-cli` group can:
- View dashboard (statistics, graphs)
- Ban/unban IPs
- Manage whitelist
- Configure modules (feeds, ddos, geoban)
- View logs
- Generate reports
- Configure settings

---

## Group 3: `nftban-auditors` (Read-Only)

**Purpose:** Security auditors with read-only access

**Members:**
```bash
$ getent group nftban-auditors
nftban-auditors:x:113:auditor,compliance
```

**How to add users:**
```bash
# Add user to auditors group
sudo usermod -aG nftban-auditors username

# Verify
id username
```

**Permissions:**

### File Access (Read-Only)

```bash
# READ all logs
/var/log/nftban/*                   r-- (group read via ACLs)

# READ runtime data
/var/lib/nftban/*                   r-- (group read)

# READ config files
/etc/nftban/*.conf                  r-- (group read)

# WRITE to auditor reports directory only
/var/lib/nftban/reports/auditors    rw- (group write)
```

### Polkit Authorization (Read-Only Helpers)

**File:** `/etc/polkit-1/rules.d/50-nftban-v030.rules`

```javascript
polkit.addRule(function (action, subject) {
  if (action.id !== "org.freedesktop.policykit.exec") return;

  var prog = action.lookup("program");
  var allowedPrograms = [
    "/usr/libexec/nftban/nftban-procnet",   // Read /proc/net
    "/usr/libexec/nftban/nftban-pkgs",      // Read package info
    "/usr/libexec/nftban/nftban-verify",    // Verify checksums
    "/usr/libexec/nftban/nftban-firewall"   // Read firewall state
  ];

  if (allowedPrograms.indexOf(prog) !== -1 && subject.isInGroup("nftban-auditors")) {
    return polkit.Result.YES;
  }
});
```

**What auditors CANNOT do:**
- Ban/unban IPs
- Modify whitelist
- Change configuration
- Enable/disable modules
- Restart services
- Access Web GUI
- Write to system directories

**Audit Use Cases:**
- Security compliance reporting
- Forensic analysis
- Performance auditing
- Configuration review
- Log analysis

---

## Complete Permission Matrix

| Action | nftban group | nftban-auditors |
|--------|-------------|-----------------|
| **Read configs** | Yes | Yes |
| **Read logs** | Yes | Yes |
| **Read reports** | Yes | Yes |
| **Manage services (systemctl)** | Yes (Polkit) | No |
| **Ban/Unban IPs** | Yes (sudo) | No |
| **Access Web GUI** | Yes | No |
| **Run auth helper** | Yes | No |
| **Run read-only helpers** | No | Yes |
| **Write audit reports** | No | Yes |
| **Modify config** | Yes (sudo) | No |
| **Restart services** | Yes (Polkit) | No |

---

## Setup Examples

### Example 1: Full Admin (CLI + GUI + Service Management)

```bash
# Add to nftban group
sudo usermod -aG nftban admin

# Verify
id admin
# Output: groups=...,nftban,...

# Admin can now:
# - Use all CLI commands
# - Access web GUI at https://SERVER:3940
# - Manage services via systemctl
# - Ban/unban IPs (with sudo)
```

### Example 2: Web UI Only User

```bash
# Add to nftban group (same group for all operators)
sudo usermod -aG nftban webuser

# User can:
# - Access web GUI at https://SERVER:3940
# - Use CLI commands for status/monitoring
# - NOT use sudo commands (unless granted separately)
```

### Example 3: Read-Only CLI User

```bash
# Add to nftban group
sudo usermod -aG nftban operator

# Operator can (without sudo):
nftban status           # Works
nftban stats            # Works
nftban list             # Works
nftban search 1.2.3.4   # Works

# Operator CANNOT (requires sudo):
nftban ban 1.2.3.4      # Need sudo
nftban feeds update     # Need sudo

# Grant specific sudo if needed:
# In /etc/sudoers.d/nftban:
# operator ALL=(root) NOPASSWD: /usr/sbin/nftban ban *, /usr/sbin/nftban unban *
```

### Example 4: Security Auditor

```bash
# Add to auditors group only
sudo usermod -aG nftban-auditors auditor

# Auditor can:
# - Read all logs
# - Execute read-only helpers
# - Write to /var/lib/nftban/reports/auditors
# - Generate audit reports

# Generate custom audit
sudo -u auditor bash
cd /var/lib/nftban/reports/auditors
pkexec /usr/libexec/nftban/nftban-verify > audit_$(date +%Y%m%d).txt
```

---

## Polkit Rules Overview

NFTBan uses multiple Polkit rules for granular access:

| File | Priority | Purpose |
|------|----------|---------|
| `10-nftban-core.rules` | 10 | Core service management (nftban-core, timers) |
| `20-nftban-suricata.rules` | 20 | Native Suricata service management |
| `50-nftban-auth.rules` | 50 | Auth helper for Web GUI |
| `50-nftban-v030.rules` | 50 | Read-only helpers for auditors |
| `60-nftban-services.rules` | 60 | All nftban-* services by prefix |

---

## Security Notes

### Why 3 Groups?

**NFTBan v1.0 uses a clean 3-group model:**
```bash
nftban          # Daemon only (file ownership, NO human users)
nftban-cli      # CLI and Web GUI operators
nftban-auditors # Read-only auditing
```

**Rationale:**
- **Separation:** Daemon group (`nftban`) is separate from human users (`nftban-cli`)
- **Unified access:** CLI and Web GUI users need identical permissions - single group
- **Security:** No human users in daemon group prevents accidental privilege escalation
- **Compliance:** Auditors remain separate for regulatory requirements
- **Retired:** Old `nftban-web` group merged into `nftban-cli` (unified operator access)

### Attack Scenarios

**Scenario 1: Compromised nftban-cli user**
- Can read configs (640 root:nftban, group read via supplementary access)
- Can view logs (monitoring data only)
- Can restart services (limited to nftban-*)
- Can access Web GUI (if credentials known)
- **Cannot** modify code (owned by root)
- **Cannot** modify configs (owned by root, read-only)
- **Cannot** manage other services (sshd, httpd, etc.)
- **Cannot** write to daemon data directories (owned by nftban:nftban)

**Scenario 2: Compromised nftban-auditors user**
- Can read logs and reports
- Can execute read-only helpers
- **Cannot** modify anything
- **Cannot** ban/unban IPs
- **Cannot** access GUI
- **Cannot** restart services

---

## Migration from Previous Versions

If upgrading from NFTBan v0.x with the old 4-group model:

```bash
# Users in old nftban-web group should join nftban-cli:
if getent group nftban-web >/dev/null 2>&1; then
    for user in $(getent group nftban-web | cut -d: -f4 | tr ',' ' '); do
        sudo usermod -aG nftban-cli "$user"
    done
    # Delete retired nftban-web group after migration
    sudo groupdel nftban-web
fi

# Remove human users from nftban daemon group (if any)
# The nftban group should be empty (daemon only)
for user in $(getent group nftban | cut -d: -f4 | tr ',' ' '); do
    if [[ "$user" != "nftban" ]]; then
        echo "Removing $user from nftban daemon group..."
        sudo gpasswd -d "$user" nftban
        # Add to nftban-cli instead
        sudo usermod -aG nftban-cli "$user"
    fi
done
```

---

## Additional Resources

- **Security Architecture:** [Security-Architecture](Security-Architecture)
- **CLI Commands:** [CLI-Commands-Reference](CLI-Commands-Reference)
- **FHS Auto-Heal:** See Security Architecture wiki

---

**Summary:**

| Group | Purpose |
|-------|---------|
| **nftban** | All operators - CLI, Web UI, service management |
| **nftban-auditors** | Read-only audit access |

**Simple, secure, and easy to manage!**
