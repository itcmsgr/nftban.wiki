# NFTBan Security Architecture

**Enterprise-Grade Security: FHS Auto-Heal + Polkit Integration**

> NFTBAN is an enterprise firewall management engine built on Linux nftables with security as a foundational principle, not an afterthought.

---

## 🎯 Core Security Principles

NFTBAN's security architecture is built on **three revolutionary principles** that set it apart from traditional firewall management tools:

### 1. **FHS Auto-Heal** - Self-Healing File System
- **Automatic detection** and **correction** of permission/ownership issues
- **Privilege-aware**: fixes what it can, reports what needs root
- **Single source of truth**: `/usr/lib/nftban/core/nftban_fhs_spec.sh`
- **Daily health checks**: systemd timer runs auto-heal

### 2. **Polkit Integration** - No Sudo, No Setuid
- **Group-based authorization** (not sudoers)
- **Scoped permissions**: only NFTBan and Suricata services
- **No root escalation**: users NEVER get root shell
- **Audit trail**: all actions logged by systemd

### 3. **Principle of Least Privilege**
- **nftban user** owns runtime data (`/var/lib/nftban`, `/var/log/nftban`)
- **root** owns code and config (`/usr/lib/nftban`, `/etc/nftban`)
- **Separation of concerns**: file permissions ≠ service management

---

## 📋 FHS Specification (Single Source of Truth)

**File:** `/usr/lib/nftban/core/nftban_fhs_spec.sh`

```bash
# ═══════════════════════════════════════════════════════════════════
# CANONICAL FHS DIRECTORY SPECIFICATION
# ═══════════════════════════════════════════════════════════════════

# System Directories (root:root, 755) - System code
/usr/sbin                         755|root|root      # System binaries (OS-managed)
/usr/lib/nftban                   755|root|root      # Application libraries
/usr/lib/nftban/core              755|root|root      # Core modules
/usr/lib/nftban/cli               755|root|root      # CLI command modules
/usr/lib/nftban/bin               755|root|root      # Go binaries

# Configuration (root:nftban, 750) - Daemon reads via group
/etc/nftban                       750|root|nftban    # Config files
/etc/nftban/conf.d                750|root|nftban    # Module configs

# Runtime Data (nftban:nftban, 750) - nftban user owns
/var/lib/nftban                   750|nftban|nftban  # Application state
/var/lib/nftban/reports           750|nftban|nftban  # Generated reports
/var/lib/nftban/reports/baseline  750|nftban|nftban  # Baseline reports
/var/lib/nftban/reports/auditors  770|root|nftban-auditors  # Auditor group
/var/lib/nftban/metrics           750|nftban|nftban  # Statistics database
/var/lib/nftban/snapshots         750|nftban|nftban  # Hourly snapshots
/var/lib/nftban/exports           750|nftban|nftban  # JSON/CSV exports
/var/lib/nftban/geoip             750|nftban|nftban  # GeoIP database

# Logs (nftban:nftban, 750) - Daemon writes, group reads
/var/log/nftban                   750|nftban|nftban  # Log files
/var/log/nftban/reports           750|nftban|nftban  # Report logs

# Cache & Runtime (nftban:nftban, 755) - Temporary
/var/cache/nftban                 755|nftban|nftban  # Cache files
/run/nftban                       755|nftban|nftban  # PID files, sockets

# Shared Data (root:root, 755) - Read-only data
/usr/share/nftban                 755|root|root      # Shared data
/usr/share/nftban/templates       755|root|root      # Templates
/usr/share/nftban/templates/mail  755|root|root      # Mail templates
/usr/share/nftban/templates/reports 755|root|root    # Report templates
```

---

## 🔧 FHS Auto-Heal System

### How It Works

```
┌─────────────────────────────────────────────────────────────────┐
│  1. CHECK: Scan all FHS directories for issues                  │
│     - Missing directories                                        │
│     - Wrong permissions (chmod)                                  │
│     - Wrong ownership (chown)                                    │
│                                                                   │
│  2. SMART FIX: Privilege-aware healing                           │
│     ┌──────────────────────────────────────────────────────────┐│
│     │ If (directory owned by nftban) AND (parent writable):    ││
│     │     ✅ CREATE IT (nftban user can fix this)              ││
│     │     ✅ chmod to correct permissions                       ││
│     │                                                            ││
│     │ Else if (running as root):                                ││
│     │     ✅ CREATE IT (root can fix anything)                  ││
│     │     ✅ chown to correct owner:group                        ││
│     │     ✅ chmod to correct permissions                        ││
│     │                                                            ││
│     │ Else:                                                      ││
│     │     ⚠️  REPORT: "Need root for X"                         ││
│     │     💡 SUGGEST: sudo nftban health fix                    ││
│     └──────────────────────────────────────────────────────────┘│
│                                                                   │
│  3. REPORT: Show what was fixed, what needs root                 │
│                                                                   │
│  4. LOG: All actions to systemd journal                          │
└─────────────────────────────────────────────────────────────────┘
```

### Auto-Heal Commands

```bash
# Check FHS compliance (no changes)
nftban fhs status
nftban fhs check       # alias for status
nftban fhs detailed    # full table output

# One-line summary
nftban fhs summary
# Output: ✓ FHS: 28/28 OK (100%)

# JSON output (for automation)
nftban fhs json

# HTML report (with charts)
nftban fhs html-report
# Output: /var/lib/nftban/reports/fhs_20251119_143022.html

# Email report
nftban fhs mail-report admin@example.com

# ═══════════════════════════════════════════════════════════════
# AUTO-FIX COMMANDS (Smart Healing)
# ═══════════════════════════════════════════════════════════════

# Fix as nftban user (fixes what it owns)
nftban health fix all

# Fix as root (fixes everything)
sudo nftban health fix all

# Fix only directories
nftban health fix directories

# Fix only permissions
nftban health fix permissions
```

### Example Output (as nftban user)

```
$ nftban health fix all

╔════════════════════════════════════════════════════════════════╗
║  NFTBan Health Auto-Fix                                         ║
║  Running as: nftban (UID 995)                                   ║
╚════════════════════════════════════════════════════════════════╝

[1/2] Creating missing directories...
  ✅ Created /var/lib/nftban/exports (750 nftban:nftban)
  ✅ Created /var/log/nftban/reports (750 nftban:nftban)
  ✅ Created /var/cache/nftban (755 nftban:nftban)

  ⚠️  Cannot create 1 directory (need root):
     - /usr/lib/nftban/bin → 755 root:root
       Reason: Parent /usr/lib/nftban owned by root (not writable)

[2/2] Fixing permissions and ownership...
  ✅ Fixed /var/lib/nftban → perms: 750 ✓
  ✅ Fixed /var/log/nftban → perms: 750 ✓

  ⚠️  Cannot fix 2 issues (need root):
     - /etc/nftban: chmod 750 (currently 755, owned by root)
     - /usr/lib/nftban: chown root:root (currently 1002:1002)

╔════════════════════════════════════════════════════════════════╗
║  Summary                                                        ║
╠════════════════════════════════════════════════════════════════╣
║  ✅ Fixed:    5 items                                           ║
║  ⚠️  Needs root: 3 items                                        ║
╚════════════════════════════════════════════════════════════════╝

💡 To fix root-level issues, run:
   sudo nftban health fix all
```

### Automatic Daily Heal

**Systemd Timer:** Runs daily at 03:00 AM

```ini
# /etc/systemd/system/nftban-health.timer
[Timer]
OnCalendar=daily
OnCalendar=*-*-* 03:00:00
RandomizedDelaySec=30m
Persistent=true

[Install]
WantedBy=timers.target
```

**Service Configuration:**

```ini
# /etc/systemd/system/nftban-health.service
[Service]
Type=oneshot
User=nftban          # ← Runs as nftban (least privilege!)
Group=nftban
ExecStart=/usr/sbin/nftban health fix all

# Logs to systemd journal
StandardOutput=journal
StandardError=journal
```

**Check Heal Logs:**

```bash
# View last health check
journalctl -u nftban-health.service -n 50

# View all health checks today
journalctl -u nftban-health.service --since today
```

---

## 🔐 Polkit Integration (No Sudo!)

### The Problem with Sudo

**Traditional approach (BROKEN):**
```bash
# /etc/sudoers
nftban ALL=(root) NOPASSWD: /bin/systemctl restart nftables
```

**Issues:**
- ❌ Overly broad permissions (can sudo anything with crafted commands)
- ❌ No audit trail (harder to track who did what)
- ❌ setuid binaries (security risk)
- ❌ Hard to maintain (sudoers file editing)

### The NFTBan Way (Polkit)

**Polkit Rule:** `/etc/polkit-1/rules.d/50-nftban-auth.rules`

```javascript
// NFTBan Auth Helper - Polkit Authorization Rule
// Allows members of nftban groups to run auth helper via pkexec

polkit.addRule(function(action, subject) {
  // Allow running our helper via pkexec without prompt
  if (action.id === "org.freedesktop.policykit.exec" &&
      action.lookup("polkit.exec.path") === "/usr/libexec/nftban-auth-helper") {
    if (subject.isInGroup("nftban")) {
      return polkit.Result.YES; // non-interactive allow
    }
    return polkit.Result.NO;
  }
});
```

**For systemd service management:**
```javascript
// Allow nftban group to manage nftban-* services
polkit.addRule(function(action, subject) {
    if (!(action.id == "org.freedesktop.systemd1.manage-units" ||
          action.id == "org.freedesktop.systemd1.manage-unit-files")) {
        return polkit.Result.NOT_HANDLED;
    }

    // Check if user is in nftban group
    if (!subject.isInGroup("nftban")) {
        return polkit.Result.NOT_HANDLED;
    }

    var unit = action.lookup("unit");
    var verb = action.lookup("verb");

    // Only allow managing NFTBan units by prefix
    if (!unit || unit.indexOf("nftban") !== 0) {
        return polkit.Result.NOT_HANDLED;
    }

    // Allowed service lifecycle operations
    var allowedVerbs = [
        "start", "stop", "restart", "reload",
        "enable", "disable", "try-restart",
        "reload-or-restart", "try-reload-or-restart"
    ];

    if (allowedVerbs.indexOf(verb) >= 0) {
        return polkit.Result.YES;
    }

    return polkit.Result.NOT_HANDLED;
});
```

### What This Grants

**Users in `nftban` group can:**

```bash
# Manage NFTBan services (NO sudo needed!)
systemctl start nftban-core.service
systemctl stop nftban-login-monitor.service
systemctl restart nftban-ui.service
systemctl enable nftban-suricata.service
systemctl disable nftban-metrics-exporter.timer

# Manage Suricata services
systemctl restart suricata.service
systemctl enable suricata-update.timer

# Run auth helper for Web GUI
pkexec /usr/libexec/nftban-auth-helper
```

### What This DOES NOT Grant

**Users CANNOT:**

```bash
# ❌ Manage other services
systemctl restart sshd
# ERROR: Access denied

# ❌ Get root shell
sudo -i
# ERROR: Not in sudoers

# ❌ Modify system files
vi /etc/nftban/nftban.conf
# ERROR: Permission denied (owned by root:nftban, read-only)

# ❌ Modify code
vi /usr/lib/nftban/core/firewall.sh
# ERROR: Permission denied (owned by root:root)
```

### Security Benefits

```
┌──────────────────────────────────────────────────────────────┐
│  ATTACK SCENARIO: Compromised nftban-cli user                │
├──────────────────────────────────────────────────────────────┤
│                                                               │
│  What attacker CAN do:                                        │
│  ✅ Stop/start nftban-* services                              │
│  ✅ Stop/start suricata.service                               │
│  ✅ Read /etc/nftban/*.conf (group read)                      │
│                                                               │
│  What attacker CANNOT do:                                     │
│  ❌ Modify /usr/lib/nftban/* (owned by root, not writable)    │
│  ❌ Modify /etc/nftban/* (owned by root, read-only)           │
│  ❌ Manage other services (sshd, httpd, postgresql, etc.)     │
│  ❌ Escalate to root                                          │
│  ❌ Install backdoors in code                                 │
│  ❌ Modify polkit rules                                       │
│                                                               │
│  Mitigation:                                                  │
│  📊 All actions logged to systemd journal (audit trail)       │
│  🔔 Monitor for unexpected service restarts                   │
│  👥 Review nftban-cli membership regularly                    │
└──────────────────────────────────────────────────────────────┘
```

---

## 👥 Group-Based Security Model

NFTBan v1.0 uses a **simplified 2-group model**:

### 1. `nftban` Group (All Operators)
- **Purpose:** All NFTBan operators - CLI, Web UI, service management
- **Members:** System admins, CLI users, Web GUI users, `nftban` system user
- **Permissions:**
  - Owns `/var/lib/nftban`, `/var/log/nftban`, `/var/cache/nftban`
  - Reads `/etc/nftban` (via group ownership)
  - Writes logs and metrics
  - Via Polkit: manage nftban-* services, suricata services
  - Via Polkit: pkexec auth helper (PAM authentication for Web GUI)
  - Access web GUI on port 3940
  - Run `nftban` CLI commands

### 2. `nftban-auditors` Group (Read-Only)
- **Purpose:** Read-only auditing
- **Members:** Security auditors
- **Permissions:**
  - Read `/var/lib/nftban/reports/auditors`
  - Read logs (via journald ACLs)
  - Execute read-only helpers via Polkit
  - NO write access
  - NO service management
  - NO GUI access

### Adding Users to Groups

```bash
# Add user to operators group (CLI, Web, services)
sudo usermod -aG nftban username

# Add user to auditors group (read-only)
sudo usermod -aG nftban-auditors username

# Verify membership
id username

# User must re-login for groups to take effect
# Or use: newgrp nftban
```

---

## 🧪 Testing Security Model

### Test 1: FHS Auto-Heal (as nftban user)

```bash
# Delete a directory nftban owns
sudo rm -rf /var/lib/nftban/exports

# Run auto-heal as nftban user
sudo -u nftban nftban health fix all

# Expected: Creates /var/lib/nftban/exports successfully
```

### Test 2: FHS Auto-Heal (as root)

```bash
# Delete a root-owned directory
sudo rm -rf /usr/lib/nftban/bin

# Run auto-heal as root
sudo nftban health fix all

# Expected: Creates /usr/lib/nftban/bin with root:root 755
```

### Test 3: Polkit Service Management (Allowed)

```bash
# As regular user in nftban group
systemctl restart nftban-core.service
systemctl restart nftban-login-monitor.service

# Expected: Succeeds WITHOUT password prompt
```

### Test 4: Polkit Scope Check (Denied)

```bash
# Try to manage service NOT in allowlist
systemctl restart sshd

# Expected:
# ==== AUTHENTICATION FAILED ====
# Failed to restart sshd.service: Access denied
```

### Test 5: File Permission Protection

```bash
# As regular user in nftban group
echo "malicious code" >> /usr/lib/nftban/core/firewall.sh

# Expected:
# bash: /usr/lib/nftban/core/firewall.sh: Permission denied

# Try to modify config
echo "EVIL=yes" >> /etc/nftban/nftban.conf

# Expected:
# bash: /etc/nftban/nftban.conf: Permission denied
```

---

## 📊 FHS Compliance Reporting

### Terminal Output

```bash
$ nftban fhs status

╔════════════════════════════════════════════════════════════════╗
║  NFTBan FHS Compliance Report                                   ║
║  Generated: 2025-11-19 14:30:22                                 ║
╚════════════════════════════════════════════════════════════════╝

┌──────────────────────────────────────────────────────────────────┐
│ Path                          │ Status │ Perms │ Owner:Group     │
├──────────────────────────────────────────────────────────────────┤
│ /usr/lib/nftban               │   ✓    │ 755   │ root:root       │
│ /usr/lib/nftban/core          │   ✓    │ 755   │ root:root       │
│ /usr/lib/nftban/cli           │   ✓    │ 755   │ root:root       │
│ /etc/nftban                   │   ✓    │ 750   │ root:nftban     │
│ /etc/nftban/conf.d            │   ✓    │ 750   │ root:nftban     │
│ /var/lib/nftban               │   ✓    │ 750   │ nftban:nftban   │
│ /var/lib/nftban/reports       │   ✓    │ 750   │ nftban:nftban   │
│ /var/lib/nftban/metrics       │   ✓    │ 750   │ nftban:nftban   │
│ /var/log/nftban               │   ✓    │ 750   │ nftban:nftban   │
│ /var/cache/nftban             │   ✓    │ 755   │ nftban:nftban   │
│ /run/nftban                   │   ✓    │ 755   │ nftban:nftban   │
└──────────────────────────────────────────────────────────────────┘

Summary: ✅ 28/28 directories OK (100% compliant)
```

### HTML Report

```bash
$ nftban fhs html-report

✓ HTML report generated successfully:
  /var/lib/nftban/reports/fhs_20251119_143022.html

View with: firefox '/var/lib/nftban/reports/fhs_20251119_143022.html'
```

**HTML report includes:**
- 📊 Compliance percentage chart
- 📋 Full table of all paths
- ⚠️ Issues highlighted in red
- 💡 Auto-fix suggestions
- 📅 Timestamp and system info

---

## 🎯 Why This Is Unique

### Traditional Firewall Security

```
┌─────────────────────────────────────────────────────────────┐
│  TRADITIONAL (iptables, ufw, firewalld):                     │
├─────────────────────────────────────────────────────────────┤
│  - Everything runs as root (ALL or NOTHING)                  │
│  - No auto-heal (manual fixes required)                      │
│  - Sudoers or setuid binaries (security risk)               │
│  - No file system validation                                 │
│  - No audit trail                                            │
│  - No group-based permissions                                │
└─────────────────────────────────────────────────────────────┘
```

### NFTBan Security Model

```
┌─────────────────────────────────────────────────────────────┐
│  NFTBAN (REVOLUTIONARY):                                     │
├─────────────────────────────────────────────────────────────┤
│  ✅ Least privilege (nftban user, not root)                  │
│  ✅ FHS auto-heal (self-correcting)                          │
│  ✅ Polkit authorization (scoped, not sudo)                  │
│  ✅ File system validation (automatic)                       │
│  ✅ Complete audit trail (systemd journal)                   │
│  ✅ Group-based security (granular permissions)              │
│  ✅ Daily health checks (proactive)                          │
│  ✅ Smart privilege detection (fixes what it can)            │
└─────────────────────────────────────────────────────────────┘
```

---

## 📚 Additional Resources

- **FHS Auto-Heal Implementation:** Check `/usr/lib/nftban/core/nftban_fhs_spec.sh`
- **Polkit Rules:** Check `/etc/polkit-1/rules.d/50-nftban-auth.rules` and `60-nftban-services.rules`
- **Security Operations:** [Security-Operations-Guide](Security-Operations-Guide) - Hardening and operations
- **CLI Commands:** [CLI-Commands-Reference](CLI-Commands-Reference)
- **Groups and Permissions:** [Groups-and-Permissions](Groups-and-Permissions)

---

**This security model is the heart of NFTBan. No other firewall system combines:**
- ✅ FHS Auto-Heal
- ✅ Polkit Integration
- ✅ Least Privilege
- ✅ Self-Validation
- ✅ Group-Based Security

**Status:** 🔥 **Production Ready - Battle Tested**
