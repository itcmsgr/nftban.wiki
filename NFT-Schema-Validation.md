# NFT Schema Validation

Canonical nftables schema specification and validation system.

---

## Overview

NFTBan uses a **canonical nftables schema** to ensure consistent table structure across installations and prevent configuration drift. The schema defines the exact table, set, and chain structure, along with comprehensive validation functions.

Key features:
- Separate `ip nftban` and `ip6 nftban` tables (not inet dual-stack)
- Security-critical rule ordering validation
- CVE-2025-NFTBAN-001 detection (inet filter bypass)
- 6 validation functions for comprehensive checking
- Auto-detection of deprecated tables
- Runtime health checks

---

## Table Architecture

### NFTBan Table Architecture

NFTBan uses **separate** IPv4 and IPv6 tables for clarity, performance, and maintainability.

**NFTBan Schema (v1.39.0):**
```nft
table ip nftban {
    set whitelist_ipv4 { type ipv4_addr; flags interval; auto-merge; }
    set blacklist_ipv4 { type ipv4_addr; flags interval,timeout; auto-merge; }
    set blacklist_manual_ipv4 { type ipv4_addr; flags timeout; }
    set tcp_ports_in { type inet_service; }
    set tcp_ports_out { type inet_service; }
    set udp_ports_in { type inet_service; }
    set udp_ports_out { type inet_service; }
    # HTTP Bot Guard sets (6 total, always present, empty when disabled)
    set http_bot_suspect { type ipv4_addr; timeout 300s; }
    set http_bot_pending { type ipv4_addr; timeout 300s; }
    set http_bot_allow { type ipv4_addr; timeout 86400s; }
    set http_bot_grey { type ipv4_addr; timeout 3600s; }
    set http_bot_ban { type ipv4_addr; timeout 3600s; }
    set http_bot_emergency { type ipv4_addr; timeout 600s; }

    chain input {
        type filter hook input priority 0; policy drop;
        ct state invalid drop
        iif lo accept
        ip saddr @whitelist_ipv4 counter accept
        ip saddr @blacklist_ipv4 counter drop
        ip saddr @blacklist_manual_ipv4 counter drop
        ct state established,related accept
        tcp dport @tcp_ports_in accept
        udp dport @udp_ports_in accept
    }

    chain forward { type filter hook forward priority 0; policy drop; }
    chain output { type filter hook output priority 0; policy accept; }
}

table ip6 nftban {
    set whitelist_ipv6 { type ipv6_addr; flags interval; auto-merge; }
    set blacklist_ipv6 { type ipv6_addr; flags interval,timeout; auto-merge; }
    set blacklist_manual_ipv6 { type ipv6_addr; flags timeout; }
    set tcp_ports_in { type inet_service; }
    set tcp_ports_out { type inet_service; }
    set udp_ports_in { type inet_service; }
    set udp_ports_out { type inet_service; }
    # HTTP Bot Guard sets (6 total, always present, empty when disabled)
    set http_bot_suspect6 { type ipv6_addr; timeout 300s; }
    set http_bot_pending6 { type ipv6_addr; timeout 300s; }
    set http_bot_allow6 { type ipv6_addr; timeout 86400s; }
    set http_bot_grey6 { type ipv6_addr; timeout 3600s; }
    set http_bot_ban6 { type ipv6_addr; timeout 3600s; }
    set http_bot_emergency6 { type ipv6_addr; timeout 600s; }

    chain input {
        type filter hook input priority 0; policy drop;
        ct state invalid drop
        iif lo accept
        ip6 saddr @whitelist_ipv6 counter accept
        ip6 saddr @blacklist_ipv6 counter drop
        ip6 saddr @blacklist_manual_ipv6 counter drop
        ct state established,related accept
        tcp dport @tcp_ports_in accept
        udp dport @udp_ports_in accept
        icmpv6 type { nd-router-solicit, nd-router-advert, nd-neighbor-solicit, nd-neighbor-advert } accept
    }

    chain forward { type filter hook forward priority 0; policy drop; }
    chain output { type filter hook output priority 0; policy accept; }
}
```

**Benefits:**
- **Unified Blacklist**: All ban sources (feeds, geoban, manual, auto) route to single `blacklist_ipv4/ipv6`
- **Auto-Merge**: Kernel-level automatic CIDR overlap absorption and adjacent range merging on all interval sets
- **Counters**: Whitelist/blacklist rules have `counter` for visibility via `nftban stats`
- **Performance**: Kernel routes by address family first (no mixed lookups)
- **Port Management**: Each family has directional port sets (`tcp_ports_in/out`, `udp_ports_in/out`)
- **HTTP Bot Guard**: 12 sets (6 per family) always present in schema, empty when module disabled
- **ICMPv6 ND**: Full neighbor discovery support for IPv6
- **Timeout Support**: Blacklist supports automatic expiration via nftables timeout flag

---

## Schema Specification

### Tables

| Table Name | Family | Status | Purpose |
|------------|--------|--------|---------|
| **ip nftban** | IPv4 | Required | Primary IPv4 firewall table |
| **ip6 nftban** | IPv6 | Optional | Primary IPv6 firewall table |

### Sets (per table)

**Core IP Sets:**

| Set Name | Type | Flags | Properties | Purpose |
|----------|------|-------|------------|---------|
| **whitelist_ipv4** / **whitelist_ipv6** | `ipv4_addr` / `ipv6_addr` | `interval` | `auto-merge` | Trusted IPs (admin + internal networks) |
| **blacklist_ipv4** / **blacklist_ipv6** | `ipv4_addr` / `ipv6_addr` | `interval,timeout` | `auto-merge` | Blocked IPs from feeds and geoban (CIDR aggregation) |
| **blacklist_manual_ipv4** / **blacklist_manual_ipv6** | `ipv4_addr` / `ipv6_addr` | `timeout` | - | Blocked IPs from interactive bans (O(1) hash set, v1.33.0+) |

**Port Sets:**

| Set Name | Type | Flags | Purpose |
|----------|------|-------|---------|
| **tcp_ports_in** | `inet_service` | - | Allowed TCP ports inbound (INPUT chain) |
| **tcp_ports_out** | `inet_service` | - | Allowed TCP ports outbound (OUTPUT chain) |
| **udp_ports_in** | `inet_service` | - | Allowed UDP ports inbound (INPUT chain) |
| **udp_ports_out** | `inet_service` | - | Allowed UDP ports outbound (OUTPUT chain) |

**HTTP Bot Guard Sets (always present, empty when disabled):**

| Set Name | Type | Flags | Purpose |
|----------|------|-------|---------|
| **http_bot_suspect** / **http_bot_suspect6** | `ipv4_addr` / `ipv6_addr` | `timeout` | Kernel-populated HTTP bot suspects |
| **http_bot_pending** / **http_bot_pending6** | `ipv4_addr` / `ipv6_addr` | `timeout` | Awaiting bot classification |
| **http_bot_allow** / **http_bot_allow6** | `ipv4_addr` / `ipv6_addr` | `timeout` | Verified allowed crawlers |
| **http_bot_grey** / **http_bot_grey6** | `ipv4_addr` / `ipv6_addr` | `timeout` | Suspicious bots, throttled |
| **http_bot_ban** / **http_bot_ban6** | `ipv4_addr` / `ipv6_addr` | `timeout` | Denied/malicious bots |
| **http_bot_emergency** / **http_bot_emergency6** | `ipv4_addr` / `ipv6_addr` | `timeout` | Emergency pressure blocks |

> **Note on `auto-merge`**: `auto-merge` is a standalone nftables set property (NOT a flag value). It enables kernel-level automatic CIDR overlap absorption and adjacent range merging. This reduces set size and speeds up lookups without any userspace processing. Available since nftables 0.9.0.

**Directional Port Architecture:**

Port rules now support explicit direction control:
- `in` - Allow inbound traffic (INPUT chain)
- `out` - Allow outbound traffic (OUTPUT chain)
- `inout` - Allow both directions (adds to both sets)

All port operations automatically apply to both IPv4 (`ip nftban`) and IPv6 (`ip6 nftban`) tables.

**Dual-Set Architecture (v1.33.0+):**

Sources route to different set types based on their access pattern:

| Source | Target Set | Set Type | Why |
|--------|-----------|----------|-----|
| Threat feeds | `blacklist_ipv4/ipv6` | Interval | CIDR aggregation, batch loading |
| Geographic blocking | `blacklist_ipv4/ipv6` | Interval | Large CIDR ranges |
| Login failures | `blacklist_manual_ipv4/ipv6` | Hash | O(1) interactive insert |
| DDoS detection | `blacklist_manual_ipv4/ipv6` | Hash | O(1) interactive insert |
| Port scan detection | `blacklist_manual_ipv4/ipv6` | Hash | O(1) interactive insert |
| Manual bans (CLI) | `blacklist_manual_ipv4/ipv6` | Hash | O(1) interactive insert |

- **Source tracking**: Maintained in Go daemon database (not nftables)
- **CIDR aggregation**: Automatic kernel-level merge on interval sets
- **Whitelist precedence**: Whitelisted IPs cannot be banned (explicit unwhitelist required first)

### Chains (per table)

**Base Chains (mandatory):**

| Chain | Type | Hook | Priority | Policy | Purpose |
|-------|------|------|----------|--------|---------|
| **input** | filter | input | 0 | drop | Main input filtering |
| **forward** | filter | forward | 0 | drop | Forward traffic filtering |
| **output** | filter | output | 0 | accept | Output traffic filtering |

**Helper Chains (optional - modular protection):**

| Chain | Status | Purpose |
|-------|--------|---------|
| **portscan_detection** | Optional | Port scan detection logging |
| **ddos_protection** | Optional | DDoS protection (SYN flood, conn limits, rate limits) |

Helper chains are created when protection features are enabled and MUST be called via `jump` from input chain AFTER `ct state established`.

---

## Rule Order (Security-Critical)

### The Problem

The order of rules in the input chain is **SECURITY-CRITICAL**. Incorrect ordering allows banned IPs to bypass blocking.

**SECURITY BUG EXAMPLE:**
```nft
chain input {
    ct state established,related accept  # ❌ WRONG: Comes BEFORE blacklist
    ip saddr @blacklist drop             # 🐛 Never reached for established connections!
}
```

**Attack Scenario:**
1. Attacker establishes SSH connection
2. Admin bans attacker's IP
3. Attacker's **existing** connection stays alive! ❌
4. Attacker can continue brute force attack using established connection

### The Solution

**✅ CORRECT RULE ORDER:**

| Priority | Rule | Security Reason |
|----------|------|-----------------|
| 1. | `ct state invalid drop` | Block malformed packets |
| 2. | `iif lo accept` | Loopback always allowed |
| 3. | `ip saddr @whitelist accept` | Trusted IPs bypass all checks |
| 4. | `ip saddr @blacklist drop` | ⚠️ **MUST BE BEFORE established!** |
| 5. | `ct state established,related accept` | ✅ **NOW SAFE** (after blacklist checked) |
| 6. | `icmp type echo-request accept` | ICMP (ping, etc.) |
| 7. | `ct count over 100 drop` | DDoS protection (connection limits) |
| 8. | `tcp dport @tcp_ports_in accept` | Public services inbound (SSH, HTTP, etc.) |
| 9. | `(default deny)` | Drop everything else |

**Key Principle:**
> **Blacklist checks MUST come BEFORE `ct state established` to ensure banned IPs cannot maintain existing connections.**

---

## CVE-2025-NFTBAN-001: inet filter Bypass

### Vulnerability Description

**CVE-2025-NFTBAN-001** allows ALL banned IPs to bypass NFTBan blocking if a legacy `inet filter` table exists with specific configuration.

**Vulnerable Configuration:**
```nft
table inet filter {
    chain input {
        type filter hook input priority 0; policy accept
    }
}
```

**Why This Bypasses NFTBan:**
- `inet filter` has **priority 0** (same as `ip nftban` and `ip6 nftban`)
- With `policy accept`, it processes packets BEFORE nftban tables
- ALL banned IPs can connect! ❌

### Detection

NFTBan automatically checks for this vulnerability during:
- Package installation (DEB postinst - STEP 0)
- Health checks (`nftban health`)
- Schema validation (`nftban firewall validate`)

**Check Manually:**
```bash
# Check if vulnerable table exists
nft list table inet filter 2>/dev/null

# If exists, check for vulnerability
nft list table inet filter | grep -E 'priority 0.*policy accept'
```

### Fix

**Immediate Fix:**
```bash
# Remove the vulnerable table
sudo nft delete table inet filter

# Verify removal
nft list tables
```

**Prevention:**
- Package installation blocks if `inet filter` found (DEB/RPM)
- Health checks warn if detected
- Schema validation marks as CRITICAL error

---

## Validation Functions

NFTBan includes **6 validation functions** to ensure schema compliance.

### 1. Table Validation

**Function:** `nftban_nft_validate_tables()`

**Checks:**
- ✅ `ip nftban` exists (ERROR if missing)
- ✅ `ip6 nftban` exists (WARNING if missing)
- ✅ Detects deprecated tables (INFO):
  - `inet nftban` (v0.6.0-beta legacy)
  - `inet nftban_main` (v0.6.x legacy)
  - `inet nftban_runtime` (v0.6.x legacy)

**Returns:** 0 if valid, 1 if errors

---

### 2. Set Validation

**Function:** `nftban_nft_validate_sets()`

**Checks:**
- ✅ Required sets exist in `ip nftban`:
  - `whitelist_ipv4`
  - `blacklist_ipv4`
  - `tcp_ports_in`, `tcp_ports_out`
  - `udp_ports_in`, `udp_ports_out`
  - `http_bot_suspect`, `http_bot_pending`, `http_bot_allow`, `http_bot_grey`, `http_bot_ban`, `http_bot_emergency`
- ✅ Required sets exist in `ip6 nftban`:
  - `whitelist_ipv6`
  - `blacklist_ipv6`
  - `tcp_ports_in`, `tcp_ports_out`
  - `udp_ports_in`, `udp_ports_out`
  - `http_bot_suspect6`, `http_bot_pending6`, `http_bot_allow6`, `http_bot_grey6`, `http_bot_ban6`, `http_bot_emergency6`

**IPv4 sets missing:** ERROR
**IPv6 sets missing:** WARNING (IPv6 support optional)

**Returns:** 0 if valid, 1 if errors

---

### 3. Set Type & Flags Validation

**Function:** `nftban_nft_validate_set_flags()`

**Checks:**
- ✅ Set types match schema:
  - `whitelist_ipv4`: type `ipv4_addr`
  - `blacklist_ipv4`: type `ipv4_addr`
  - `tcp_ports_in`, `tcp_ports_out`: type `inet_service`
  - `udp_ports_in`, `udp_ports_out`: type `inet_service`
  - `http_bot_*`: type `ipv4_addr` / `ipv6_addr` (6 per family)
- ✅ Set flags match schema:
  - `whitelist_ipv4`: flags `interval`
  - `blacklist_ipv4`: flags `interval,timeout`
  - `http_bot_*`: flags `timeout`

> **Note:** `auto-merge` is a standalone nftables property, not a flag value. The validator checks `flags` only — `auto-merge` appears on a separate line in nftables output and does not interfere with flag validation.

**IPv4 type mismatch:** ERROR
**IPv6 type mismatch:** WARNING
**Flags mismatch:** WARNING (not critical)

**Returns:** 0 if valid, 1 if errors

---

### 4. Chain Validation

**Function:** `nftban_nft_validate_chains()`

**Checks:**
- ✅ Required chains exist:
  - `input` (type filter, hook input, priority 0, policy drop)
  - `forward` (type filter, hook forward, priority 0, policy drop)
  - `output` (type filter, hook output, priority 0, policy accept)
- ✅ Chain policies match schema (drop/accept)

**IPv4 chain missing/wrong:** ERROR
**IPv6 chain missing/wrong:** WARNING

**Returns:** 0 if valid, 1 if errors

---

### 5. Rule Order Validation (SECURITY-CRITICAL)

**Function:** `nftban_nft_validate_rule_order()`

**Checks:**
- ✅ Extracts rule handles (order indicators) from input chain
- ✅ Validates order: `whitelist < blacklist < established`
- ✅ **CRITICAL CHECK:** Blacklist MUST come BEFORE `ct state established`

**How It Works:**
```bash
# Extract handles (handle number indicates rule order)
whitelist_handle=$(nft -a list chain ip nftban input | grep "@whitelist" | grep -oP 'handle \K[0-9]+')
blacklist_handle=$(nft -a list chain ip nftban input | grep "@blacklist" | grep -oP 'handle \K[0-9]+')
established_handle=$(nft -a list chain ip nftban input | grep "ct state.*established" | grep -oP 'handle \K[0-9]+')

# Validate order
if [[ $blacklist_handle -gt $established_handle ]]; then
    echo "CRITICAL: Blacklist MUST come BEFORE 'ct state established' rule!"
    return 1
fi
```

**Blacklist after established:** CRITICAL ERROR (security bug)
**Whitelist after blacklist:** WARNING (inefficient but not critical)

**Returns:** 0 if valid, 1 if critical errors

---

### 6. Full Schema Validation

**Function:** `nftban_nft_validate_full()`

**Runs all 5 validation functions above, plus:**
- ✅ Checks for deprecated tables
- ✅ Shows current set sizes
- ✅ Generates comprehensive report
- ✅ Returns summary with error/warning counts

**Output Example:**
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
NFTBan NFT Schema Validation
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Schema Version: 1.0.0
Architecture: Separate ip/ip6 tables

1. Tables (IPv4 + IPv6):
   ✅ Required tables exist

2. Sets (IPv4):
   ✅ Required sets exist

3. Set Types & Flags (IPv4 + IPv6):
   ✅ Set types and flags correct

4. Chains (IPv4 + IPv6):
   ✅ Required chains exist with correct policies

5. Rule Order Security (IPv4 + IPv6):
   ✅ Rule order is correct (blacklist before established)

6. Legacy Tables:
   ✅ No deprecated tables found

7. Current Set Sizes:
   IPv4: whitelist=5, blacklist=active, tcp_ports_in=3, tcp_ports_out=2, udp_ports_in=2, udp_ports_out=1
   IPv6: whitelist=2, blacklist=active

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Result: ✅ PASSED (0 warnings)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**Returns:** 0 if all pass, 1 if any errors

---

## Running Validation

### CLI Commands

**Quick Health Check:**
```bash
nftban health
```
Runs basic checks including:
- CVE-2025-NFTBAN-001 detection
- Conflicting firewall detection
- Table existence checks

**Full Schema Validation:**
```bash
nftban firewall validate
```
Runs comprehensive schema validation:
- All 6 validation functions
- Rule order security check
- Deprecated table detection
- Set size statistics

**Manual Checks:**
```bash
# Check tables exist
nft list tables

# Check sets in IPv4 table
nft list sets ip nftban

# Check input chain rules (with handles)
nft -a list chain ip nftban input

# Check specific set elements
nft list set ip nftban blacklist_ipv4
```

### During Installation

**Package Managers (DEB/RPM):**
- ✅ Check for CVE-2025-NFTBAN-001 (blocks installation if found)
- ✅ Check for conflicting firewalls (blocks installation if active)
- ✅ Create tables/sets according to canonical schema
- ✅ Run health check after installation

**Manual Installation (install.sh):**
- ✅ Check for conflicting firewalls (interactive prompt to auto-fix)
- ✅ Install nftables if missing
- ✅ Create tables/sets according to canonical schema
- ✅ Validate structure after creation

---

## Common Issues and Fixes

### Issue 1: Missing ip nftban Table

**Symptom:**
```
ERROR: IPv4 table (ip nftban) missing - firewall not active
```

**Cause:** Firewall table was deleted or never created

**Fix:**
```bash
# Re-initialize firewall
nftban firewall init

# Or reinstall
sudo apt reinstall nftban  # Debian/Ubuntu
sudo dnf reinstall nftban  # RHEL/Rocky/AlmaLinux
```

---

### Issue 2: Blacklist After Established (CRITICAL)

**Symptom:**
```
CRITICAL: Blacklist MUST come BEFORE 'ct state established' rule!
  Current order allows banned IPs to maintain established connections!
```

**Cause:** Rules were manually reordered or table was manually edited

**Fix:**
```bash
# Re-create input chain with correct rule order
nftban firewall rebuild

# Or flush and reinitialize
nft flush chain ip nftban input
nftban firewall init
```

---

### Issue 3: CVE-2025-NFTBAN-001 Detected

**Symptom:**
```
CRITICAL: inet filter table with 'policy accept' at priority 0 bypasses nftban blocking
  └─ All banned IPs can still connect!
  └─ FIX: nft delete table inet filter
```

**Cause:** Legacy `inet filter` table exists from old firewall setup

**Fix:**
```bash
# Remove vulnerable table
sudo nft delete table inet filter

# Verify removal
nft list tables

# Re-run health check
nftban health
```

---

### Issue 4: Wrong Set Type

**Symptom:**
```
ERROR: Wrong type on ip nftban blacklist_ipv4: expected 'ipv4_addr', got 'ipv4_cidr'
```

**Cause:** Set was created with wrong type

**Fix:**
```bash
# Delete and recreate set
nft delete set ip nftban blacklist_ipv4
nft add set ip nftban blacklist_ipv4 { type ipv4_addr \; flags interval,timeout \; }

# Or reinitialize firewall
nftban firewall init
```

---

### Issue 5: Deprecated Table Found

**Symptom:**
```
⚠️  Legacy table: inet nftban
  Reason: OLD: v0.6.0-beta single inet table (deprecated)
  Action: Can be removed after migration to ip/ip6 tables
```

**Cause:** Upgrade from v0.6.x left old table

**Fix:**
```bash
# Verify current tables exist
nft list table ip nftban
nft list table ip6 nftban

# Remove deprecated table
sudo nft delete table inet nftban

# Re-run validation
nftban firewall validate
```

---

### Issue 6: Rogue Tables Detected (v1.17.6+)

**Symptom:**
```
WARNING: Rogue table detected: ip raw
WARNING: Rogue table detected: ip6 raw
```

**Cause:** `iptables-nft`, Docker, or fail2ban created additional tables

**Fix:**
```bash
# Auto-remove rogue tables (runs every 15 min via autoheal)
nftban firewall rebuild

# Or manual removal
nft delete table ip raw
nft delete table ip6 raw
nft delete table ip filter
nft delete table ip nat

# Verify
nft list tables
```

**Prevention:** The autoheal system (v1.17.6+) automatically removes rogue tables every 15 minutes.

---

### Issue 7: cPanel xt-target Rules (v1.17.5+)

**Symptom:**
```
Error: Could not process rule: No such file or directory
nftables.service failed to start
```

**Cause:** cPanel with `iptables-nft` backend injects legacy `xt target REDIRECT` rules into `/etc/sysconfig/nftables.conf`

**Fix:**
```bash
# Check for xt-target rules
nft -c -f /etc/sysconfig/nftables.conf 2>&1 | grep -i "xt target"

# Auto-fix (runs every 15 min via autoheal)
# The fix backs up and replaces the config

# Manual fix
cp /etc/sysconfig/nftables.conf /etc/sysconfig/nftables.conf.backup
cat > /etc/sysconfig/nftables.conf << 'EOF'
#!/usr/sbin/nft -f
include "/etc/nftban/nftables.conf"
EOF

systemctl restart nftables
```

**Prevention:** The autoheal system (v1.17.5+) automatically detects and fixes xt-target rules.

---

### Issue 8: Schema Corruption (Complete Reset)

**Symptom:**
- Multiple validation errors
- `nftban firewall rebuild` fails
- Cannot load NFTBan schema

**Cause:** Severe schema corruption from multiple sources

**Fix:**
```bash
# Complete reset (WARNING: loses all bans/whitelist)
nftban firewall reset --force

# After reset, restore data
nftban whitelist sync       # Auto-detect system IPs
nftban geoban sync          # Restore country blocks
nftban feeds sync           # Restore threat feeds
```

---

## 📊 Schema Specification File

### Location

**Canonical schema:** `/usr/lib/nftban/lib/nft_schema.sh` (1373 lines)

**Purpose:** Single source of truth to prevent table structure drift

**Contents:**
- Table definitions (ip/ip6 nftban)
- Set definitions with types and flags
- Chain definitions with hooks, priorities, policies
- Validation functions (6 functions)
- Helper functions for IP-to-table mapping
- Rule order specifications
- Security documentation

### Usage in Code

**Import schema:**
```bash
source /usr/lib/nftban/lib/nft_schema.sh
```

**Access constants:**
```bash
echo "$NFTBAN_TABLE_IPV4"        # Output: ip nftban
echo "$NFTBAN_TABLE_IPV6"        # Output: ip6 nftban

# Get table for specific IP
table=$(nftban_nft_get_table_for_ip "1.2.3.4")      # ip nftban
table=$(nftban_nft_get_table_for_ip "2001:db8::1")  # ip6 nftban

# Get set name for operation
set=$(nftban_nft_get_set_name "1.2.3.4" "blacklist")  # blacklist_ipv4
set=$(nftban_nft_get_set_name "1.2.3.4" "whitelist")  # whitelist_ipv4
```

**Run validation:**
```bash
# Full validation with report
nftban_nft_validate_full

# Individual checks
nftban_nft_validate_tables
nftban_nft_validate_sets
nftban_nft_validate_chains
nftban_nft_validate_set_flags
nftban_nft_validate_rule_order
```

---

## 🔗 Integration with Health Checks

### Health Check Functions

**Function:** `nftban_health_check_nftables_security()`
**Location:** `/usr/lib/nftban/core/nftban_health.sh`

**Checks:**
- ✅ CVE-2025-NFTBAN-001 (inet filter bypass)
- ✅ `ip nftban` table exists (CRITICAL if missing)
- ✅ `ip6 nftban` table exists (WARNING if missing)

**Returns:**
- `0` = OK
- `1` = WARNING
- `2` = CRITICAL ERROR

**Called by:**
- `nftban health` command
- Package installation (DEB postinst)
- System health monitoring

---

## Related Documentation

- **[FHS Compliance](FHS-Compliance)** - Directory structure and permissions
- **[Installation Guide](Installation-Guide#firewall-conflict-detection)** - Firewall conflict detection and migration
- **[Installation Guide](Installation-Guide)** - Installation requirements
- **[CLI Commands Reference](CLI-Commands-Reference)** - Complete command list
- **[Configuration Reference](Configuration-Reference)** - All config options

