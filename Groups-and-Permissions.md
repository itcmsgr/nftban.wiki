# NFTBAN Groups & Permissions

**Complete guide to NFTBAN's group-based security model**

> **NFTBAN** is an enterprise-grade firewall management engine built on Linux nftables. Security is foundational to the architecture, using Polkit-based privilege separation with **no sudo required** for service management.

---

## Overview: The 3-Group Model

NFTBAN v1.0 uses a **3-group security model** for granular access control:

| Group | Purpose | Use Case | Service Management |
|-------|---------|----------|-------------------|
| **nftban** | Operators (CLI & GUI) | Admins, operators, web users | ✅ Full (via Polkit - no sudo) |
| **nftban-auditor** | Read-only auditors | Security, compliance, forensics | ❌ None |
| **nftban-panel** | Panel integration | Hosting panel service accounts | ⚠️ Limited (reload only) |

**Key Innovation:** Members of the `nftban` group can manage all NFTBAN and Suricata services **WITHOUT sudo** via Polkit authorization!

---

## Group 1: `nftban` (Operators - Full Access)

### Purpose
Human operators who manage the firewall via CLI commands or Web GUI.

### Members Example
```bash
$ getent group nftban
nftban:x:994:admin,operator,webuser,john
```

### Who Should Be Added
- ✅ System administrators
- ✅ Firewall operators
- ✅ Web GUI users
- ✅ Anyone who needs to manage NFTBAN services
- ❌ **NOT** panel service accounts (use `nftban-panel` instead)

### How to Add Users
```bash
# Add user to nftban group
sudo usermod -aG nftban username

# Verify membership
id username | grep nftban

# User must re-login for changes to take effect
# Or immediately activate: newgrp nftban
```

---

### Permissions: What `nftban` Group Can Do

#### 1. Service Management (NO SUDO via Polkit!)

**Polkit Rule:** `/etc/polkit-1/rules.d/10-nftban-systemd.rules`

```bash
# Manage ALL NFTBAN services WITHOUT sudo:
systemctl start nftban-core.service
systemctl stop nftban-login-monitor.service
systemctl restart nftban-core-feeds.service
systemctl enable nftban-core-geoip.timer
systemctl disable nftban-watchdog.service

# Manage Suricata IDS WITHOUT sudo:
systemctl restart suricata.service
systemctl enable suricata-update.timer

# Reload systemd daemon
systemctl daemon-reload
```

**Allowed Units (Whitelist):**
- nftban-core.service
- nftban-core-feeds.service / .timer
- nftban-core-geoip.service / .timer
- nftban-login-monitor.service
- nftban-health.service / .timer
- nftban-watchdog.service / .timer
- nftban-ui.service
- nftban-ui-auth.service / .socket
- nftban-metrics-exporter.service / .timer
- nftban-suricata.service
- suricata.service
- suricata-update.service / .timer

#### 2. CLI Commands (No Special Permissions)

Read-only commands work for anyone in the `nftban` group:

```bash
# Status & monitoring (no sudo needed)
nftban status
nftban health summary
nftban stats
nftban list
nftban search 1.2.3.4
nftban feeds list
nftban geoban list
nftban ddos status
nftban portscan status
nftban login status
```

#### 3. Commands Requiring Root

Write operations still need sudo:

```bash
# Ban/unban operations
sudo nftban ban 1.2.3.4
sudo nftban unban 1.2.3.4

# Configuration changes
sudo nftban feeds enable
sudo nftban geoban block CN
sudo nftban ddos enable
sudo nftban whitelist add 10.0.0.1

# Firewall operations
sudo nftban firewall reload
sudo nftban sync
```

#### 4. Web GUI Access

**URL:** `https://SERVER:3940`
**Authentication:** PAM (system users)

Members of the `nftban` group can:
- ✅ Login to Web GUI (PAM authentication)
- ✅ View dashboard and statistics
- ✅ Ban/unban IPs (executes via nftban-core)
- ✅ Manage whitelist
- ✅ Configure modules
- ✅ View logs
- ✅ Generate reports

**Security Note:** Root login is **BLOCKED** by design. GUI authentication daemon explicitly rejects root attempts.

---

## Group 2: `nftban-auditor` (Read-Only Access)

### Purpose
Security auditors and compliance officers with **read-only** access.

### Members Example
```bash
$ getent group nftban-auditor
nftban-auditor:x:993:auditor,compliance,security-team
```

### Who Should Be Added
- ✅ Security auditors
- ✅ Compliance officers
- ✅ Forensic analysts
- ✅ Anyone needing read-only audit access

### How to Add Users
```bash
# Add user to nftban-auditor group
sudo usermod -aG nftban-auditor username

# Verify
id username | grep auditor
```

---

### Permissions: What `nftban-auditor` Group Can Do

#### File Access (Read-Only)

**Polkit Rule:** `/etc/polkit-1/rules.d/20-nftban-auditor.rules`

```bash
# READ all logs
/var/log/nftban/*.log           (read-only)

# READ runtime data
/var/lib/nftban/*                (read-only)

# READ config files
/etc/nftban/*.conf               (read-only)

# WRITE to auditor reports only
/var/lib/nftban/reports/auditors (write allowed)
```

#### Allowed Actions

```bash
# Query service status (read-only)
systemctl status nftban-core.service
systemctl is-active nftban-*.service
systemctl is-enabled nftban-*.timer

# View firewall state (no modifications)
nftban status
nftban list
nftban search IP

# Generate audit reports
# (writes to /var/lib/nftban/reports/auditors only)
```

#### What Auditors CANNOT Do

- ❌ Ban/unban IPs
- ❌ Modify configurations
- ❌ Start/stop/restart services
- ❌ Enable/disable modules
- ❌ Access Web GUI
- ❌ Modify whitelist/blacklist
- ❌ Execute any write operations

---

## Group 3: `nftban-panel` (Panel Integration)

### Purpose
Hosting control panel service accounts (DirectAdmin, cPanel, etc.) with **limited reload-only** access.

### Members Example
```bash
$ getent group nftban-panel
nftban-panel:x:992:nftban-da,nftban-cp,nftban-pl
```

### Who Should Be Added
- ✅ **nftban-da** - DirectAdmin integration service account
- ✅ **nftban-cp** - cPanel/WHM integration service account
- ✅ **nftban-pl** - Plesk integration service account
- ✅ **nftban-wm** - Webmin integration service account
- ❌ **NOT** human users (use `nftban` group instead)

### How Panel Integration Works

**Architecture:**
```
Panel UI → nftban-panelctl wrapper → Polkit checks → systemctl reload
```

**Security Layers:**
1. Unix group membership (`nftban-panel`)
2. Polkit authorization (30-nftban-panel.rules)
3. nftban-panelctl wrapper (enforces command registry RBAC)

---

### Permissions: What `nftban-panel` Group Can Do

**Polkit Rule:** `/etc/polkit-1/rules.d/30-nftban-panel.rules`

#### Allowed Operations (Very Limited!)

```bash
# Query service status
systemctl status nftban-core.service
systemctl is-active nftban-*.service

# RELOAD ONLY (NO start/stop/restart)
systemctl reload nftban-core.service
systemctl reload nftban-core-feeds.service
```

#### What Panel Accounts CANNOT Do

- ❌ Start/stop/restart services (only reload)
- ❌ Enable/disable services
- ❌ Modify firewall rules directly
- ❌ Ban/unban IPs directly
- ❌ Use pkexec for arbitrary commands
- ❌ Access Web GUI
- ❌ Manage non-NFTBAN services

**Why Reload-Only?**
- Reload: Graceful config refresh (safe, no downtime)
- Restart: Could disrupt firewall (panels shouldn't do this)
- Stop: Could disable firewall entirely (dangerous)

---

## Complete Permission Matrix

| Action | nftban | nftban-auditor | nftban-panel |
|--------|--------|----------------|--------------|
| **Service Management** |
| Start/stop/restart services | ✅ Yes (Polkit) | ❌ No | ❌ No |
| Reload services | ✅ Yes (Polkit) | ❌ No | ✅ Yes (limited list) |
| Enable/disable services | ✅ Yes (Polkit) | ❌ No | ❌ No |
| Query service status | ✅ Yes | ✅ Yes | ✅ Yes |
| **Firewall Operations** |
| Ban/unban IPs | ✅ Yes (sudo) | ❌ No | ❌ No |
| Modify whitelist | ✅ Yes (sudo) | ❌ No | ❌ No |
| Reload firewall | ✅ Yes (sudo) | ❌ No | ❌ No |
| Query firewall state | ✅ Yes | ✅ Yes | ✅ Yes |
| **File Access** |
| Read configs | ✅ Yes | ✅ Yes | ❌ No |
| Read logs | ✅ Yes | ✅ Yes | ❌ No |
| Write configs | ✅ Yes (sudo) | ❌ No | ❌ No |
| Write audit reports | ❌ No | ✅ Yes (auditors dir) | ❌ No |
| **GUI & Tools** |
| Access Web GUI | ✅ Yes (PAM) | ❌ No | ❌ No |
| Use nftban CLI | ✅ Yes | ✅ Yes (read-only) | ❌ No |
| Use panelctl wrapper | ❌ No | ❌ No | ✅ Yes |

---

## Polkit Rules Summary

NFTBAN uses 3 Polkit rules for granular access control:

| File | Priority | Group | Purpose |
|------|----------|-------|---------|
| `10-nftban-systemd.rules` | 10 | `nftban` | Full service management (start/stop/restart/reload) |
| `20-nftban-auditor.rules` | 20 | `nftban-auditor` | Read-only service queries |
| `30-nftban-panel.rules` | 30 | `nftban-panel` | Reload-only for panel integration |

**Rule Processing:** Polkit evaluates rules in priority order (10 → 20 → 30).

---

## Common Setup Examples

### Example 1: Full Administrator

```bash
# Add admin to nftban group
sudo usermod -aG nftban alice

# Alice can now:
# - Use all CLI commands
# - Manage services (systemctl) without sudo
# - Access web GUI at https://SERVER:3940
# - Ban/unban IPs (with sudo)
```

### Example 2: Web GUI Only User

```bash
# Add user to nftban group
sudo usermod -aG nftban bob

# Bob can:
# - Login to web GUI
# - View all statistics
# - Use read-only CLI commands
# - Manage services via systemctl
# - Ban/unban via GUI (executes with elevated privileges)
```

### Example 3: Read-Only Auditor

```bash
# Add to nftban-auditor group ONLY
sudo usermod -aG nftban-auditor auditor

# Auditor can:
# - Read all logs
# - View firewall status
# - Generate compliance reports
# - Query service status

# Auditor CANNOT:
# - Modify anything
# - Restart services
# - Access web GUI
```

### Example 4: DirectAdmin Panel Integration

```bash
# Create service account for DirectAdmin
sudo useradd -r -s /sbin/nologin nftban-da
sudo usermod -aG nftban-panel nftban-da

# DirectAdmin integration can:
# - Reload nftban services (limited list)
# - Query service status
# - Call nftban-panelctl wrapper

# DirectAdmin CANNOT:
# - Start/stop services
# - Modify firewall directly
# - Use pkexec for arbitrary commands
```

---

## Security Best Practices

### 1. Minimal Group Membership
```bash
# ❌ DON'T: Add everyone to nftban
# ✅ DO: Only add users who actually manage the firewall
```

### 2. Use Correct Groups
```bash
# ❌ DON'T: Add auditors to nftban group
# ✅ DO: Use nftban-auditor for read-only access
```

### 3. Panel Accounts Only in nftban-panel
```bash
# ❌ DON'T: Add nftban-da to nftban group
# ✅ DO: Keep panel accounts in nftban-panel only
```

### 4. Review Group Membership Regularly
```bash
# Check who's in each group
getent group nftban
getent group nftban-auditor
getent group nftban-panel

# Audit group membership quarterly
```

---

## Troubleshooting

### User Can't Manage Services

**Symptom:**
```bash
$ systemctl restart nftban-core.service
==== AUTHENTICATION COMPLETE ===
Failed to restart nftban-core.service: Access denied
```

**Solution:**
```bash
# 1. Check group membership
id username | grep nftban

# 2. If not in group, add them
sudo usermod -aG nftban username

# 3. User must re-login or run:
newgrp nftban

# 4. Verify Polkit rule exists
ls -la /etc/polkit-1/rules.d/10-nftban-systemd.rules
```

### GUI Login Fails

**Symptom:** User can't login to Web GUI

**Solution:**
```bash
# 1. Verify user is in nftban group
id username | grep nftban

# 2. Check PAM authentication
pamtest nftban-ui username

# 3. Check GUI service is running
systemctl status nftban-ui.service
systemctl status nftban-ui-auth.service
```

---

## Migration from Previous Versions

### From v0.x (4-Group Model)

If upgrading from old 4-group model (nftban, nftban-cli, nftban-web, nftban-auditors):

```bash
# Migrate nftban-cli and nftban-web users to nftban group
for old_group in nftban-cli nftban-web; do
    if getent group $old_group >/dev/null 2>&1; then
        for user in $(getent group $old_group | cut -d: -f4 | tr ',' ' '); do
            echo "Migrating $user from $old_group to nftban"
            sudo usermod -aG nftban "$user"
        done
    fi
done

# Migrate nftban-auditors to nftban-auditor (singular)
if getent group nftban-auditors >/dev/null 2>&1; then
    for user in $(getent group nftban-auditors | cut -d: -f4 | tr ',' ' '); do
        echo "Migrating $user from nftban-auditors to nftban-auditor"
        sudo usermod -aG nftban-auditor "$user"
    done
fi

# Clean up old groups (optional, after verification)
# sudo groupdel nftban-cli
# sudo groupdel nftban-web
# sudo groupdel nftban-auditors
```

---

## Additional Resources

- **Security Architecture:** [Security-Architecture](Security-Architecture)
- **Polkit Rules:** `/etc/polkit-1/rules.d/`
- **CLI Commands:** [CLI-Commands-Reference](CLI-Commands-Reference)
- **Panel Integration:** [Panel-Integration](Panel-Integration)

---

**Summary: Simple, Secure, Powerful**

| Group | Purpose | Permissions |
|-------|---------|-------------|
| **nftban** | Operators (CLI + GUI) | Full service management via Polkit (no sudo needed!) |
| **nftban-auditor** | Read-only auditors | View only, no modifications |
| **nftban-panel** | Panel integration | Reload-only, limited scope |

The `nftban` group provides **full firewall management** without requiring sudo for service operations. This is the power of Polkit-based privilege separation in NFTBAN v1.0!
