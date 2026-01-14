# cPanel Compatibility Guide

NFTBan native nftables firewall compatibility with cPanel/WHM servers.

---

## Executive Summary

| Component | Status | Notes |
|-----------|--------|-------|
| cPHulk | ✅ No conflict | Different layer, no integration needed |
| Mail routing | ✅ Compatible | Works via iptables-nft parallel |
| xtables rules | ⚠️ Removed | Auto-removed during install |
| NFTBan isolation | ✅ Correct | Uses `table inet nftban` |

---

## cPHulk (cPanel Brute Force Protection)

### How cPHulk Works

cPHulk (`cphulkd`) is cPanel's built-in brute force protection:

- Uses **internal databases** and cPanel service hooks
- Blocks accounts and IPs at the **application layer**
- Optionally cooperates with CSF if installed
- Does **NOT** manage nftables directly
- Does **NOT** require iptables or nftables to function

### NFTBan + cPHulk Coexistence

```
┌─────────────────────────────────────────────────────────────────┐
│                        Linux Server                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────────┐      ┌─────────────────────────────┐   │
│  │      NFTBan         │      │        cPHulk               │   │
│  │   (Network Layer)   │      │   (Application Layer)       │   │
│  │                     │      │                             │   │
│  │  • Firewall rules   │      │  • Login attempt tracking   │   │
│  │  • IP blocking      │      │  • Account lockouts         │   │
│  │  • Port control     │      │  • cPanel/WHM protection    │   │
│  │  • Threat feeds     │      │  • Database-driven          │   │
│  └─────────────────────┘      └─────────────────────────────┘   │
│                                                                  │
│  NO CONFLICT - Different layers, independent operation           │
└─────────────────────────────────────────────────────────────────┘
```

**Conclusion:** You do NOT need to integrate NFTBan with cPHulk. They operate at different layers and do not conflict.

---

## nftables.service Failure on cPanel

### Root Cause

When `nftables.service` fails on cPanel with:

```
Error: unsupported xtables compat expression, use iptables-nft with this ruleset
ip protocol tcp tcp dport { 25, 465, 587 } counter packets 0 bytes 0 xt target "REDIRECT"
```

**This is caused by:**

1. cPanel writes iptables REDIRECT rules (mail routing)
2. These are translated into nftables.conf
3. Translation uses xtables compatibility expressions (`xt target`)
4. Native `nft` refuses to load xtables rules

**This is NOT a bug in NFTBan.** Native nftables cannot and will not support xtables compat expressions.

### Are Mail REDIRECT Rules Required?

**NO** — not in `/etc/sysconfig/nftables.conf`

- cPanel mail routing works through `iptables-nft` at runtime
- The REDIRECT rules are effective even if `nftables.service` is disabled
- They do not need to be persisted in nftables.conf
- Keeping them there is architecturally incorrect

### NFTBan Solution

NFTBan automatically:

1. **Detects** xtables compat expressions during installation
2. **Backs up** original config to `/var/backups/nftban/firewall-migration/`
3. **Removes** incompatible `xt target`/`xt match` lines
4. **Allows** cPanel mail routing to continue via iptables-nft

Skip option if needed:
```bash
./install.sh --skip-xtables-fix
# or
NFTBAN_SKIP_XTABLES_FIX=1 ./install.sh
```

---

## Will cPanel Recreate the Rules?

**Yes** — but only via `iptables-nft`, not via native nftables.

Sources that create these rules:
- Exim mail routing hooks
- WHM mail configuration
- cPanel maintenance scripts

**They will NOT break** if you remove the persisted xtables rules from nftables.conf.

---

## Coexistence Model

```
┌─────────────────────────────────────────────────────────────────┐
│                     Linux Netfilter (Kernel)                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────────┐      ┌─────────────────────────────┐   │
│  │   nftables native   │      │      iptables-nft           │   │
│  │   (NFTBan rules)    │      │   (cPanel mail routing)     │   │
│  │                     │      │                             │   │
│  │  table inet nftban  │      │  Translates iptables →      │   │
│  │  {                  │      │  nftables at runtime        │   │
│  │    chain input ...  │      │                             │   │
│  │    chain forward ...│      │  REDIRECT rules work here   │   │
│  │  }                  │      │                             │   │
│  └─────────────────────┘      └─────────────────────────────┘   │
│                                                                  │
│  Both operate in parallel - no conflict                          │
└─────────────────────────────────────────────────────────────────┘
```

---

## Official cPanel Position

As of cPanel 11.132:

- cPanel does **NOT** officially support native nftables
- cPanel assumes iptables-nft compatibility
- cPanel does not test pure nftables
- There is no documented way to stop writing to nftables.conf

**This means:**
- Third-party native nftables firewalls must isolate themselves
- NFTBan's approach is currently the only viable one

---

## Quick Reference

### Installation on cPanel

```bash
# NFTBan auto-detects cPanel and:
# 1. Removes xtables compat rules
# 2. Enables cPanel ports
# 3. Shows panel in banner

./install.sh
```

### Verify Installation

```bash
# Check nftables is running
systemctl status nftables

# Check NFTBan status
nftban status

# Check cPanel ports
nftban panel cpanel status
```

### If Issues Occur

```bash
# Restore original nftables.conf
nftban uninstall --restore-firewall

# Or manually restore backup
ls /var/backups/nftban/firewall-migration/
cp /var/backups/nftban/firewall-migration/TIMESTAMP/nftables.conf.backup \
   /etc/sysconfig/nftables.conf
```

---

## Related Documentation

- [[Installation-Guide]] - Full installation guide
- [[Firewall-Conflict-Detection]] - Conflict resolution
- [[Security-Architecture]] - Security model

