# Optimization Tools and Tweaks

Optional performance optimizations for NFTBan feed processing and large IP set management.

> Last verified: scope note, setup and verification steps against v1.237.0 (2026-11-23)

---

## Table of Contents

- [Purpose](#purpose)
- [CIDR Aggregation](#cidr-aggregation)
- [Supported Methods](#supported-methods)
- [Setup](#setup)
- [Verification](#verification)
- [Distro Compatibility](#distro-compatibility)
- [Health Reporting](#health-reporting)
- [When to Enable](#when-to-enable)
- [Troubleshooting](#troubleshooting)
- [Design Philosophy](#design-philosophy)
- [References](#references)

---

## Purpose

NFTBan processes threat intelligence feeds and geographic IP lists that can contain hundreds of thousands of entries. Without optimization, these lists are loaded as-is into nftables interval sets, resulting in larger sets, higher memory usage, and slower kernel operations.

This page documents optional tools that reduce list sizes through CIDR aggregation. These tools are **optional**; NFTBan works without them.

> **Scope as of v1.237.0.** The daemon merges feed and GeoBan CIDRs itself (Go,
> `internal/setsync`) when it loads them into the interval sets; that path does not use
> the external tools below. `aggregate6` / `netmask` are used only by shell paths: the
> shell feed fallback, GeoBan and firewall dataset helpers
> (`nftban_feeds.sh`, `nftban_geoban.sh`, `nftban_dataset_cidr.sh`).

---

## CIDR Aggregation

### What It Does

CIDR aggregation merges overlapping and adjacent IP entries into compact CIDR blocks.

```
Before:  192.0.2.0/24, 192.0.2.128/25, 198.51.100.0/24
After:   192.0.2.0/24, 198.51.100.0/24

Before:  192.0.2.0/25, 192.0.2.128/25
After:   192.0.2.0/24
```

### Why It Matters

Fewer entries mean a smaller interval set: less kernel memory and less work per set
update. NFTBan publishes no measured figures for this; the effect depends on the lists
in use.

The kernel stores interval sets as red-black trees. Fewer entries = smaller tree = faster lookups and insertions.

---

## Supported Methods

NFTBan automatically selects the best available method. The fallback chain is:

### 1. aggregate6 (Best)

Full CIDR aggregation for both IPv4 and IPv6. Handles merging, normalization, and overlap absorption.

```bash
# IPv4 example
echo -e "192.0.2.0/25\n192.0.2.128/25" | aggregate6 -4
# Output: 192.0.2.0/24

# IPv6 example
echo -e "2001:db8::/48\n2001:db8:1::/48\n2001:db8:2::/48\n2001:db8:3::/48" | aggregate6 -6
# Output: 2001:db8::/46
```

- **IPv4:** Full support
- **IPv6:** Full support
- **Binary location:** `/usr/local/bin/aggregate6`

### 2. netmask (Fallback)

Native system package. Performs basic CIDR normalization for IPv4 only.

```bash
netmask -c < ip_list.txt | sort -u > merged.txt
```

- **IPv4:** Supported
- **IPv6:** Not supported (IPv6 lists use bash fallback)
- **Package:** `netmask` (Debian, Ubuntu, AlmaLinux via EPEL)

### 3. Bash Dedup (Minimal)

Built-in fallback. Removes exact duplicates and contained CIDRs. Does not merge adjacent ranges.

- **IPv4:** Dedup only (no neighbor merge)
- **IPv6:** Dedup only
- **Dependencies:** None (built into NFTBan)

### Method Comparison

| Capability | aggregate6 | netmask | bash |
|-----------|-----------|---------|------|
| IPv4 merge | Yes | Partial | No |
| IPv6 merge | Yes | No | No |
| Adjacent merge (192.0.2.0/25 + 192.0.2.128/25 = /24) | Yes | No | No |
| Overlap absorption | Yes | Partial | No |
| Duplicate removal | Yes | Yes | Yes |
| External dependency | Yes (pip3) | Yes (package) | None |

---

## Setup

### Check which tool is available

```bash
command -v aggregate6 netmask
```

As of v1.237.0, `nftban status` does not report the CIDR method, and there is no NFTBan
command that installs `aggregate6` (an earlier `nftban update --setup-cidr-tools` is not
present in v1.237.0). Installation is manual and optional.

### Manual Install

For environments where the automated setup is not suitable:

```bash
# Python 3.12+ (Debian 13, Ubuntu 24.04, Rocky 10)
pip3 install py-radix-sr --break-system-packages
pip3 install aggregate6 --no-deps --break-system-packages

# Python 3.9-3.11 (AlmaLinux 9, RHEL 9)
pip3 install aggregate6
```

**Why two steps on Python 3.12+:** The upstream `py-radix` C extension does not compile against Python 3.12+ headers. `py-radix-sr` is a maintained fork that fixes this. The `--no-deps` flag tells pip to use the already-installed fork instead of pulling the broken original.

### Prerequisites for Manual Install

| Distro | Python | Packages Needed |
|--------|--------|----------------|
| Debian 13 | 3.13 | `python3-pip python3-dev gcc` |
| Ubuntu 24.04 | 3.12 | `python3-pip python3-dev gcc` |
| Rocky 10 | 3.12 | `python3-pip python3-devel gcc` |
| AlmaLinux 9 | 3.9 | `python3-pip` (no build tools needed) |

These are **not installed automatically** by the NFTBan package. They are build-time tools required only for setting up aggregate6.

---

## Verification

After setup, verify the tool works:

```bash
# Check which tool is available
command -v aggregate6 netmask

# Test IPv4 aggregation
echo -e "192.0.2.0/25\n192.0.2.128/25" | aggregate6 -4
# Expected: 192.0.2.0/24

# Test IPv6 aggregation
echo -e "2001:db8::/48\n2001:db8:1::/48" | aggregate6 -6
# Expected: 2001:db8::/47
```

---

## Distro Compatibility

| Distro | aggregate6 | netmask | bash | Notes |
|--------|-----------|---------|------|-------|
| Debian 13 | Via pip3 (needs gcc) | `apt install netmask` | Built-in | Full support |
| Ubuntu 24.04 | Via pip3 (needs gcc) | `apt install netmask` | Built-in | Full support |
| Rocky 10 | Via pip3 (needs gcc) | **Not available** | Built-in | No netmask in repos |
| AlmaLinux 9 | Via pip3 (direct) | `dnf install netmask` (EPEL) | Built-in | Pre-built wheel |

**Rocky 10 note:** `netmask` is not available in any Rocky 10 repository. aggregate6 is the only CIDR optimization tool on this platform. If aggregate6 is not installed, NFTBan uses bash dedup.

---

## Health Reporting

NFTBan health checks report the active CIDR method.

### Severity Levels

| Condition | Level | Exit Code |
|-----------|-------|-----------|
| aggregate6 active | OK | 0 |
| netmask active (IPv4 fallback) | INFO | 0 |
| bash fallback active | INFO | 0 |
| aggregate6 installed but broken | WARN | 1 |

Missing CIDR tools are reported as **INFO**, not ERROR. NFTBan is fully functional without them.

### JSON Output

```json
{
  "health": {
    "cidr_aggregation": {
      "tool": "aggregate6",
      "ipv4": true,
      "ipv6": true,
      "status": "protected"
    }
  }
}
```

---

## When to Enable

### Enable CIDR Optimization If

- Using threat intelligence feeds (`nftban feeds enable`)
- Using GeoBan for country-level blocking
- Managing more than 10,000 banned IPs
- Running frequent feed updates (hourly or more)
- Observing slow ban operations on loaded systems

### Safe to Skip If

- Manual bans only (fewer than 1,000 IPs)
- Testing or development environments
- No feeds or GeoBan configured
- System resources are not constrained

---

## Troubleshooting

### Installing aggregate6 fails

**Check prerequisites:**

```bash
# Debian/Ubuntu
dpkg -l python3-pip python3-dev gcc

# Rocky/Alma
rpm -q python3-pip python3-devel gcc
```

Install any missing packages, then retry.

### aggregate6 installed but not detected

Verify the binary is in `PATH`:

```bash
which aggregate6
# Expected: /usr/local/bin/aggregate6
```

If installed in a Python user directory, create a symlink:

```bash
ln -s ~/.local/bin/aggregate6 /usr/local/bin/aggregate6
```

### py-radix build fails on Python 3.12+

This is expected. The upstream `py-radix` package has a broken C extension on Python 3.12+.

Fix:

```bash
pip3 install py-radix-sr --break-system-packages
pip3 install aggregate6 --no-deps --break-system-packages
```

### Feeds still large after enabling aggregate6

Aggregation reduces overlapping and adjacent entries. If a feed contains dispersed individual IPs with no overlap, the reduction is minimal. This is normal.

Check actual reduction:

```bash
# View aggregation log entries
grep "CIDR merge" /var/log/nftban/nftban.log
```

Example output:

```
CIDR merge (aggregate6): 500000 -> 48532 (merged 451468 overlaps)
```

---

## Design Philosophy

NFTBan follows the principle: **always work, optimize when available.**

- The firewall never fails because an optimizer is missing
- Optimization tools are optional enhancements, not requirements
- The system adapts to the available environment
- Setup is an explicit admin action, not an implicit side effect of installation

Build tools (`gcc`, `python3-dev`) are never pulled automatically by the NFTBan package. They are installed on demand during explicit CIDR tool setup.

---

## References

- Source: [`cli/lib/nftban/lib/nftban_dataset_cidr.sh`](https://github.com/itcmsgr/nftban/blob/main/cli/lib/nftban/lib/nftban_dataset_cidr.sh) — CIDR merge implementation
- Related: [Performance Benchmarks](archive/Performance-Benchmarks) — IPC and set performance data
- Related: [NFT Schema Validation](NFT-Schema-Validation) — nftables set definitions and `auto-merge`
- Related: [Health Check Architecture](Health-Model) — Health severity model
- Related: [Supported Platforms](Supported-Platforms) — Distro compatibility matrix
- Related: [Installation Guide](Installation-Guide) — Core installation steps
