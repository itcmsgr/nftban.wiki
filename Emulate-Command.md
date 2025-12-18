# NFTBan Emulate Command

**Simulate packet decision and explain why an IP would be blocked or allowed**

**Version:** 1.0.0 | **Date:** December 2025

---

## Overview

The `nftban emulate` command simulates what would happen to a packet from a given IP address. It shows:

- **Decision**: ALLOWED or BLOCKED
- **Why**: Which module, set, or rule made the decision
- **What matched**: The exact CIDR or IP entry that matched (even if user gave a single IP)
- **Where**: Which chain and table handles the packet

This is essential for:
- Debugging "why is this IP blocked?"
- Testing before adding rules
- Understanding CIDR matching
- API/GUI integration

---

## Basic Usage

```bash
# Check what would happen to an IP
nftban emulate 8.8.8.8

# Check with protocol and port
nftban emulate 8.8.8.8 --proto tcp --port 22

# Check outbound traffic
nftban emulate 1.2.3.4 --direction out

# Get JSON output for scripts/API
nftban emulate 8.8.8.8 --json
```

---

## Command Syntax

```
nftban emulate <ip> [options]
```

### Arguments

| Argument | Required | Description |
|----------|----------|-------------|
| `<ip>` | Yes | IPv4 or IPv6 address to test |

### Options

| Option | Short | Values | Default | Description |
|--------|-------|--------|---------|-------------|
| `--proto` | `-p` | tcp, udp, icmp | - | Protocol to test |
| `--port` | - | 1-65535 | - | Port number to test |
| `--direction` | `-d` | in, out, fwd | in | Traffic direction |
| `--json` | `-j` | - | false | Output as JSON |
| `--help` | `-h` | - | - | Show help |

---

## Output Examples

### Blocked IP (Human-Readable)

```bash
$ nftban emulate 8.8.8.8

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
NFTBan Packet Emulation
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

INPUT:   8.8.8.8
RESULT:  ❌ BLOCKED

REASON
────────────────────────────────────────────────────────────
  Module............. threat_feeds
  Source............. BLOCKLISTDE_SSH
  List type.......... blacklist_ipv4
  Matching entry..... 8.8.0.0/16
  Table/Chain........ ip nftban → input
  Rule handle........ 42

EXPLANATION
────────────────────────────────────────────────────────────
  The address 8.8.8.8 is part of 8.8.0.0/16, which is
  present in the unified blacklist, populated by threat feeds.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Allowed IP (Whitelisted)

```bash
$ nftban emulate 10.0.0.1

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
NFTBan Packet Emulation
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

INPUT:   10.0.0.1
RESULT:  ✅ ALLOWED

REASON
────────────────────────────────────────────────────────────
  Module............. whitelist
  Source............. manual
  List type.......... whitelist_ipv4
  Matching entry..... 10.0.0.0/8
  Table/Chain........ ip nftban → input
  Rule handle........ 12

EXPLANATION
────────────────────────────────────────────────────────────
  The address 10.0.0.1 is part of 10.0.0.0/8, which is
  whitelisted as internal/private network.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### JSON Output

```bash
$ nftban emulate 8.8.8.8 --proto tcp --port 22 --json
```

```json
{
  "query": {
    "ip": "8.8.8.8",
    "protocol": "tcp",
    "port": 22,
    "direction": "in",
    "family": "ipv4"
  },
  "result": {
    "decision": "block",
    "reason": {
      "module": "threat_feeds",
      "source": "BLOCKLISTDE_SSH",
      "list_type": "blacklist_ipv4",
      "matching_cidr": "8.8.0.0/16"
    },
    "nftables": {
      "family": "ip",
      "table": "nftban",
      "chain": "input",
      "rule_handle": 42,
      "set_name": "blacklist_ipv4"
    },
    "explanation": "The address 8.8.8.8 is part of 8.8.0.0/16, which is present in the unified blacklist, populated by threat feeds."
  },
  "evaluation_order": [
    {"set": "whitelist_ipv4", "matched": false},
    {"set": "blacklist_ipv4", "matched": true, "entry": "8.8.0.0/16"}
  ]
}
```

---

## Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Packet would be ALLOWED |
| 1 | Error (invalid input, etc.) |
| 2 | Packet would be BLOCKED |

**Use in scripts:**

```bash
if nftban emulate 1.2.3.4 >/dev/null 2>&1; then
    echo "IP is allowed"
else
    echo "IP is blocked"
fi
```

---

## Evaluation Order

The emulate command checks sets in the same order as nftables rules:

| Priority | Check | Action if Match |
|----------|-------|-----------------|
| 1 | Whitelist (`whitelist_ipv4/ipv6`) | ALLOW |
| 2 | Blacklist (`blacklist_ipv4/ipv6`) | BLOCK |
| 3 | GeoBan (country sets) | BLOCK |
| 4 | Port Filter (`tcp_ports/udp_ports`) | BLOCK if port not allowed |
| 5 | Default Policy | Usually BLOCK for new, ALLOW for established |

---

## CIDR Matching

A key feature is CIDR resolution. When you test a single IP:

```bash
nftban emulate 8.8.8.8
```

The system checks all entries in the relevant sets, finding the most specific (longest prefix) match:

| Set Entry | Matches 8.8.8.8? | Prefix Length |
|-----------|------------------|---------------|
| `8.8.8.8` | Yes | /32 (exact) |
| `8.8.8.0/24` | Yes | /24 |
| `8.8.0.0/16` | Yes | /16 |
| `8.0.0.0/8` | Yes | /8 |

The most specific match (/32 > /24 > /16 > /8) is reported.

---

## Module Sources

The command identifies which module added the matching entry:

| Module | Description | Sources |
|--------|-------------|---------|
| `whitelist` | Admin-defined trusted IPs | `manual`, config files |
| `threat_feeds` | Threat intelligence feeds | `FIREHOL_LEVEL1`, `EMERGING_THREATS`, etc. |
| `login_monitor` | Failed login detection | `ssh_bruteforce` |
| `portscan` | Port scan detection | `port_scan_detection` |
| `ddos` | DDoS protection | `syn_flood`, `icmp_flood` |
| `geoban` | Geographic blocking | Country codes (CN, RU, etc.) |
| `manual` | Manual bans | `99-manual.conf` |
| `default_policy` | No rules matched | Chain default |

---

## Use Cases

### 1. Debug "Why is this IP blocked?"

```bash
nftban emulate 1.2.3.4
```

Shows exactly which rule/set is blocking it.

### 2. Test Before Adding Rule

```bash
# Check current status
nftban emulate 5.6.7.8

# Add to whitelist
nftban whitelist add 5.6.7.8

# Verify change
nftban emulate 5.6.7.8
```

### 3. Verify CIDR Coverage

```bash
# I blocked 192.168.0.0/24 - is 192.168.0.100 covered?
nftban emulate 192.168.0.100
```

### 4. Script Integration

```bash
#!/bin/bash
# Block IPs that would be allowed but match a suspicious pattern
for ip in $(cat suspicious_ips.txt); do
    result=$(nftban emulate "$ip" --json)
    decision=$(echo "$result" | jq -r '.result.decision')
    if [[ "$decision" == "allow" ]]; then
        echo "Warning: $ip is currently allowed!"
        # nftban ban "$ip" --reason "suspicious activity"
    fi
done
```

### 5. API/GUI Integration

```bash
# Web API can call:
curl -s "http://localhost:3940/api/v1/emulate?ip=8.8.8.8&proto=tcp&port=22"
```

---

## Related Commands

| Command | Description |
|---------|-------------|
| `nftban search <ip>` | Search for IP in all sets |
| `nftban list` | List all current bans |
| `nftban whitelist list` | Show whitelist entries |
| `nftban ban <ip>` | Add IP to blacklist |
| `nftban unban <ip>` | Remove IP from blacklist |

---

## Aliases

The following aliases work identically:

```bash
nftban emulate 8.8.8.8
nftban explain 8.8.8.8
nftban test 8.8.8.8
```

---

## Troubleshooting

### "No match found"

If the IP doesn't match any whitelist/blacklist:
- Decision will be based on default chain policy
- Usually: ALLOW for established connections, BLOCK for new

### Wrong module reported

Module detection relies on:
1. Checking feed data files
2. Checking config files
3. Checking log files

If source is "unknown", the entry may have been added directly via `nft` command.

### IPv6 support

IPv6 is supported but CIDR matching is simplified. For complex IPv6 ranges, exact match may be reported instead of containing CIDR.

---

## See Also

- **[CLI Commands Reference](CLI-Commands-Reference)** - Complete command list
- **[NFT Schema Validation](NFT-Schema-Reference)** - Validate nftables structure
- **[Configuration Reference](Configuration-Reference)** - Config options
