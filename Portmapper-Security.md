# Portmapper (rpcbind) Security Guide

How to handle BSI/Hetzner portmapper exposure notifications and secure port 111.

---

## Executive Summary

| Item | Status |
|------|--------|
| Alert type | Passive exposure (NOT attack) |
| Your server attacked anyone? | NO |
| Reply required? | NO |
| Action needed? | YES - secure port 111 |

---

## Understanding the Alert

### What BSI/Hetzner Detected

The German BSI (Federal Office for Information Security) scans for:

- `rpcbind` / portmapper service
- Listening on UDP/TCP port 111
- Accessible from the public Internet

### Why This Is Dangerous

Port 111 exposure enables:

1. **DDoS Reflection Attacks** - Amplification factor ~7x
2. **RPC Service Enumeration** - Exposes internal service metadata
3. **NFS Exploitation** - If NFS is also exposed
4. **Compliance Violations** - Most security frameworks prohibit this

### This Is NOT an Abuse Complaint

- Your server was NOT attacking anyone
- This is a **passive vulnerability scan result**
- It's a warning, not an accusation

---

## Why This Happened

Common causes:

| Cause | Description |
|-------|-------------|
| Default install | `rpcbind` installed by default on many distros |
| NFS packages | `nfs-utils` pulls in rpcbind as dependency |
| Auto-start | Service enabled by systemd |
| No firewall | Port 111 not blocked |

This is extremely common on fresh servers.

---

## Remediation Options

### Option A: Disable rpcbind (Recommended)

If you are **NOT using NFS**:

```bash
# Stop and disable rpcbind
systemctl stop rpcbind rpcbind.socket
systemctl disable rpcbind rpcbind.socket

# Verify (should show no output)
ss -lunpt | grep :111
```

### Option B: Firewall Block with NFTBan

If rpcbind is required internally:

```bash
# Block port 111 from internet
nftban port block 111/tcp
nftban port block 111/udp

# Or allow only from private networks
nftban whitelist add 10.0.0.0/8 "Private network"
nftban whitelist add 172.16.0.0/12 "Private network"
nftban whitelist add 192.168.0.0/16 "Private network"
```

### Option C: Manual nftables Rules

```bash
# Add rules directly
nft add rule inet nftban input udp dport 111 drop
nft add rule inet nftban input tcp dport 111 drop
```

---

## Verification

After remediation:

```bash
# Check port 111 is not listening publicly
ss -lunpt | grep :111

# External scan (from another server)
nmap -sU -sT -p 111 YOUR_SERVER_IP

# Check NFTBan port status
nftban port status | grep 111
```

Expected result: Port 111 should show as blocked or not listening.

---

## Response to Hetzner/BSI

### Do You Need to Reply?

**NO.**

Hetzner explicitly states:
> "You do not need to send us, or the BSI, a response."

### What Happens After Fix?

- You will not receive further alerts
- The timestamp will stop updating
- No action required from provider

---

## NFTBan Integration

### Automatic Detection (Future)

NFTBan can detect rpcbind exposure:

```bash
# Check for exposed services
nftban security audit

# Shows:
# ⚠ Port 111 (rpcbind) exposed to internet
# Recommendation: Disable rpcbind or block port 111
```

### Security Profile

Apply hardening profile:

```bash
# Apply standard security profile (blocks common dangerous ports)
nftban profile apply hardened

# Includes blocking:
# - Port 111 (rpcbind)
# - Port 135 (MSRPC)
# - Port 445 (SMB)
# - Port 1900 (SSDP/UPnP)
```

---

## Common Dangerous Ports

| Port | Service | Risk | Recommendation |
|------|---------|------|----------------|
| 111 | rpcbind | DDoS amplification | Block or disable |
| 135 | MSRPC | Windows exploitation | Block |
| 137-139 | NetBIOS | SMB attacks | Block |
| 445 | SMB | Ransomware vector | Block |
| 1900 | SSDP | DDoS amplification | Block |
| 11211 | Memcached | DDoS amplification | Block or bind localhost |

---

## Quick Commands

```bash
# Check what's listening
ss -lunpt

# Check specific port
ss -lunpt | grep :111

# Block with NFTBan
nftban port block 111

# Check NFTBan rules
nftban port status

# Apply security profile
nftban profile apply standard
```

---

## Related Documentation

- [[Security-Operations-Guide]] - Security hardening
- [[CLI-Commands-Reference]] - Full command reference
- [[DDoS-Protection]] - DDoS mitigation

