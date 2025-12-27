# GeoIP Database Guide

> **Learn how NFTBan uses GeoIP databases for geographic blocking and threat analysis**

---

## 🌍 What is GeoIP?

**GeoIP** (Geographic IP) is a database that maps IP addresses to physical locations. When NFTBan receives network traffic, it can look up where that IP address is located in the world.

### Why Does NFTBan Need GeoIP?

NFTBan uses GeoIP databases for several security features:

- **🚫 Geographic blocking** - Block entire countries (e.g., `nftban geoban block CN`)
- **✅ Geographic allowing** - Only allow specific countries (whitelist mode)
- **📊 Threat analysis** - See where attacks are coming from
- **📈 Statistics** - Geographic distribution of banned IPs
- **🔍 IP lookup** - Investigate suspicious IPs (`nftban geoip lookup 8.8.8.8`)

**Example:**
```bash
# Block all traffic from China and Russia
nftban geoban block CN
nftban geoban block RU

# Lookup where an IP is from
nftban geoip lookup 1.2.3.4
# Output: CN/Beijing/Asia/Shanghai
```

---

## 🗄️ Current Database: MaxMind GeoLite2

NFTBan uses the **GeoLite2-City** database from MaxMind, a free and accurate geolocation database.

### Database Details

| Property | Value |
|----------|-------|
| **Database** | MaxMind GeoLite2-City.mmdb |
| **Size** | ~61-70 MB |
| **Location** | `/var/lib/nftban/geoip/GeoLite2-City.mmdb` |
| **Data included** | Country + City + Latitude/Longitude + Timezone |
| **Accuracy** | ~90% country-level, ~60-70% city-level |
| **Cost** | **100% FREE** (no license key required) |
| **Updates** | Weekly (automatically) |

### What Data Does It Provide?

When you lookup an IP address, you get:

```bash
nftban geoip lookup 8.8.8.8
```

**Response:**
```
Country Code: US
City:         Mountain View
Timezone:     America/Los_Angeles
Latitude:     37.386
Longitude:    -122.084
```

This information helps you understand where network traffic is coming from!

---

## 🔄 Automatic Updates: How It Works

NFTBan keeps your GeoIP database fresh automatically using a **systemd timer**.

### Update Schedule

- **📅 Weekly:** Every Sunday at 2:00 AM
- **🔃 On boot:** 30 minutes after system startup
- **⏱️ Randomization:** Random delay (0-60 minutes) to avoid server overload

### Check Update Status

```bash
# See when next update will run
systemctl list-timers nftban-core-geoip.timer

# Check if timer is active
systemctl status nftban-core-geoip.timer

# View update service status
systemctl status nftban-core-geoip.service
```

**Sample output:**
```
NEXT                          LEFT     LAST                          PASSED
Sun 2025-12-28 02:00:00 UTC   1 day    Sun 2025-12-21 02:15:32 UTC   6 days ago
```

### How Updates Work

1. **Timer triggers** every Sunday at 2 AM
2. **Service runs** `nftban-core geoip update`
3. **Downloads** latest database from GitHub mirror
4. **Verifies** database is valid (checks file size)
5. **Backs up** old database (`.mmdb.backup`)
6. **Replaces** old database with new one
7. **Logs result** to journalctl

**View update logs:**
```bash
sudo journalctl -u nftban-core-geoip.service -n 50
```

---

## 🎯 Manual Database Management

### Check Current Database Status

```bash
# Check database info
nftban-core geoip status
```

**Output shows:**
- Database file location
- File size
- Last modified date
- Age of database

### Force Update Now

Don't want to wait for Sunday? Update immediately:

```bash
# Download latest database now
sudo nftban-core geoip update
```

This will:
1. Download fresh database from GitHub
2. Verify download succeeded
3. Backup existing database
4. Replace with new version

**Expected output:**
```
[INFO] Downloading GeoIP database...
[INFO] Download complete: 65.2 MB
[INFO] Backing up old database...
[INFO] Installing new database...
[SUCCESS] GeoIP database updated successfully!
```

### Test GeoIP Lookup

After updating, verify it works:

```bash
# Test with Google DNS
nftban-core geoip lookup 8.8.8.8

# Test with your own IP
nftban-core geoip lookup $(curl -s ifconfig.me)

# Get JSON output (for scripts)
nftban-core geoip lookup 1.1.1.1 --json
```

**JSON output example:**
```json
{
  "ip": "1.1.1.1",
  "country_code": "AU",
  "city": "Sydney",
  "timezone": "Australia/Sydney",
  "latitude": -33.8688,
  "longitude": 151.2093
}
```

### Manual Database File Check

```bash
# Check database file exists
ls -lh /var/lib/nftban/geoip/

# Check file age
stat /var/lib/nftban/geoip/GeoLite2-City.mmdb

# Check permissions (should be nftban:nftban 640)
ls -l /var/lib/nftban/geoip/GeoLite2-City.mmdb
```

**Correct permissions:**
```
-rw-r----- 1 nftban nftban 65234567 Dec 21 02:15 GeoLite2-City.mmdb
```

---

## 🔍 Two Download Methods Explained

NFTBan has **two different ways** to download GeoIP databases. Understanding both helps you choose the right one.

### Method 1: GitHub Mirror (Default ✅)

**What it does:** Downloads database from a trusted GitHub repository mirror

**Command:** `nftban-core geoip update`

**Source:** https://github.com/P3TERX/GeoLite.mmdb

**Advantages:**
- ✅ **No license key required** - Works out of the box
- ✅ **No account needed** - Anonymous downloads
- ✅ **Used by systemd timer** - Automatic weekly updates
- ✅ **Simple** - Just run one command
- ✅ **Reliable** - Mirror updated weekly by community

**Disadvantages:**
- ⚠️ **Third-party mirror** - Not official MaxMind (but trustworthy)
- ⚠️ **Update delay** - Mirror updates a few hours after official release
- ⚠️ **Dependency** - Relies on P3TERX maintaining the repository

**When to use:**
- ✅ You want zero configuration
- ✅ You don't want to create accounts
- ✅ You trust community mirrors (GitHub-hosted)

---

### Method 2: Official MaxMind (Advanced 🔐)

**What it does:** Downloads database directly from MaxMind's official servers

**Command:** `/usr/lib/nftban/core/nftban_geoip_download.sh`

**Source:** https://download.maxmind.com/app/geoip_download

**Advantages:**
- ✅ **Official source** - Direct from MaxMind
- ✅ **No third-party** - No mirror dependency
- ✅ **Still free** - No cost, just requires account

**Disadvantages:**
- ❌ **Requires license key** - Must sign up for free account
- ❌ **Manual configuration** - Need to create config file
- ❌ **Not default** - Systemd timer doesn't use this (yet)

**When to use:**
- ✅ You want official source (no mirrors)
- ✅ You're okay with creating a free MaxMind account
- ✅ You want direct updates

---

### How to Switch to Official MaxMind (Optional)

**Step 1:** Get free license key

Visit: https://www.maxmind.com/en/geolite2/signup

- Create free account
- Generate license key (in Account → License Keys)
- Copy your license key

**Step 2:** Create configuration file

```bash
sudo mkdir -p /etc/nftban/conf.d
sudo nano /etc/nftban/conf.d/geoip.conf
```

Add this content (replace with your key):
```bash
# MaxMind GeoLite2 Official Configuration
MAXMIND_LICENSE_KEY="YOUR_LICENSE_KEY_HERE"
GEOIP_EDITION="GeoLite2-City"
GEOIP_DOWNLOAD_URL="https://download.maxmind.com/app/geoip_download"
GEOIP_DATABASE_DIR="/var/lib/nftban/geoip"
GEOIP_TIMEOUT="300"
```

**Step 3:** Test download

```bash
# Test with shell script
sudo /usr/lib/nftban/core/nftban_geoip_download.sh
```

**Step 4:** Update systemd service (optional)

To make auto-updates use official source:

```bash
sudo systemctl edit nftban-core-geoip.service
```

Add this override:
```ini
[Service]
ExecStart=
ExecStart=/usr/lib/nftban/core/nftban_geoip_download.sh
```

Save and reload:
```bash
sudo systemctl daemon-reload
sudo systemctl restart nftban-core-geoip.timer
```

---

## 📊 Alternative Database Options

While NFTBan uses **GeoLite2-City** by default, other databases exist. Here's a simplified comparison:

### GeoLite2-Country (Lighter Alternative)

**What changes:**
- **Size:** 6 MB instead of 61 MB (10x smaller!)
- **Data:** Country only (no city/coordinates)
- **Accuracy:** 99.8% country detection (better than City)
- **Speed:** Faster lookups (smaller database)

**When to use:**
- You only need country-level blocking
- You want faster performance
- You have limited disk space

**Trade-off:** Can't do city-level analysis or coordinates

---

### IP2Location LITE (Different Provider)

**What it is:** Alternative free database from IP2Location

**Additional data:**
- ISP name (e.g., "Amazon AWS")
- Domain (e.g., "amazonaws.com")
- Usage type (e.g., "Data Center", "Hosting", "VPN")

**When to use:**
- You want to block cloud providers
- You want to detect VPNs/proxies
- You want ISP information

**Trade-off:** Requires code changes (different library)

---

### DB-IP Lite (MaxMind-Compatible)

**What it is:** Another free provider using same MMDB format

**Advantages:**
- Uses same format as MaxMind (easy switch)
- No license key required
- Monthly updates

**When to use:**
- You want MMDB format
- You want an alternative to MaxMind
- You prefer monthly updates

**Trade-off:** Slightly different data structure

---

## 🔧 Troubleshooting

### Database File Missing

**Problem:** `nftban geoip lookup` returns error about missing database

**Solution:**
```bash
# Check if database exists
ls -l /var/lib/nftban/geoip/GeoLite2-City.mmdb

# If missing, download it
sudo nftban-core geoip update

# Check permissions
sudo chown nftban:nftban /var/lib/nftban/geoip/GeoLite2-City.mmdb
sudo chmod 640 /var/lib/nftban/geoip/GeoLite2-City.mmdb
```

---

### Database Too Old

**Problem:** Database hasn't updated in weeks

**Check timer status:**
```bash
# Is timer active?
systemctl is-active nftban-core-geoip.timer

# Is timer enabled?
systemctl is-enabled nftban-core-geoip.timer

# When was last update?
sudo journalctl -u nftban-core-geoip.service -n 20
```

**Fix:**
```bash
# Enable timer if disabled
sudo systemctl enable nftban-core-geoip.timer
sudo systemctl start nftban-core-geoip.timer

# Force update now
sudo nftban-core geoip update
```

---

### Update Fails: Download Error

**Problem:** Update fails with "download error" or "connection timeout"

**Possible causes:**
- Network connectivity issues
- GitHub mirror temporarily down
- Firewall blocking outbound HTTPS

**Solutions:**
```bash
# Test network connectivity
ping -c 3 github.com

# Test HTTPS access
curl -I https://github.com/P3TERX/GeoLite.mmdb

# Try manual download
wget https://github.com/P3TERX/GeoLite.mmdb/raw/download/GeoLite2-City.mmdb

# Check if firewall blocks outbound
sudo nft list ruleset | grep -i output
```

**Workaround:** Switch to official MaxMind (see Method 2 above)

---

### Lookup Returns Wrong Location

**Problem:** IP lookup shows wrong city or country

**Understanding GeoIP accuracy:**
- ✅ **Country-level:** ~90% accurate (very reliable)
- ⚠️ **City-level:** ~60-70% accurate (approximate)
- ⚠️ **Coordinates:** May be off by 10-50km

**Why inaccuracies happen:**
- ISPs reassign IPs to different locations
- Mobile/cellular IPs often show ISP headquarters location
- VPN/proxy IPs show VPN server location
- Database hasn't been updated with IP reassignments

**Solutions:**
- Update database: `sudo nftban-core geoip update`
- Use country-level blocking only (more accurate)
- Cross-reference with other GeoIP services

---

### Permission Denied Errors

**Problem:** `nftban-core geoip update` fails with permission error

**Fix permissions:**
```bash
# Fix database directory ownership
sudo chown -R nftban:nftban /var/lib/nftban/geoip/
sudo chmod 750 /var/lib/nftban/geoip/

# Fix database file
sudo chown nftban:nftban /var/lib/nftban/geoip/GeoLite2-City.mmdb
sudo chmod 640 /var/lib/nftban/geoip/GeoLite2-City.mmdb

# Try again
sudo nftban-core geoip update
```

---

## 🎓 Quick Reference

### Common Commands

```bash
# Check database status
nftban-core geoip status

# Update database manually
sudo nftban-core geoip update

# Lookup IP address
nftban-core geoip lookup <IP>

# Lookup with JSON output
nftban-core geoip lookup <IP> --json

# Check auto-update timer
systemctl status nftban-core-geoip.timer
systemctl list-timers nftban-core-geoip.timer

# View update logs
sudo journalctl -u nftban-core-geoip.service -n 50

# Force update service to run now
sudo systemctl start nftban-core-geoip.service
```

### File Locations

```bash
# Database file
/var/lib/nftban/geoip/GeoLite2-City.mmdb

# Database backup (created during updates)
/var/lib/nftban/geoip/GeoLite2-City.mmdb.backup

# Configuration (optional, for MaxMind official)
/etc/nftban/conf.d/geoip.conf

# Systemd timer
/usr/lib/systemd/system/nftban-core-geoip.timer

# Systemd service
/usr/lib/systemd/system/nftban-core-geoip.service

# Go source code
/home/gituser/github/nftban/pkg/geoip/lookup.go
/home/gituser/github/nftban/cmd/nftban-core/cmd_geoip.go

# Shell script (alternative method)
/usr/lib/nftban/core/nftban_geoip_download.sh
```

### Update Schedule

| Event | When | Command |
|-------|------|---------|
| **Weekly auto-update** | Sundays 2:00 AM | Automatic (systemd timer) |
| **Boot update** | 30 min after boot | Automatic (systemd timer) |
| **Manual update** | Anytime | `sudo nftban-core geoip update` |
| **Force service run** | Anytime | `sudo systemctl start nftban-core-geoip.service` |

---

## 📚 Related Documentation

- **[CLI Commands Reference](CLI-Commands-Reference)** - Full command list
- **[Configuration Reference](Configuration-Reference)** - Central config options
- **[FHS Compliance](FHS-Compliance)** - Directory structure
- **[Security Architecture](Security-Architecture)** - System security design

---

## 💡 Best Practices

### ✅ Recommended Setup (Default)

Keep the default setup for most use cases:
- Use **GeoLite2-City** database (current default)
- Use **GitHub mirror** download method (no license key)
- Keep **weekly auto-updates** enabled
- No configuration required

### ✅ For Privacy-Conscious Users

Switch to official MaxMind source:
- Create free MaxMind account
- Get license key
- Configure `/etc/nftban/conf.d/geoip.conf`
- Update systemd service to use official source

### ✅ For Performance-Focused Users

Switch to **GeoLite2-Country** (smaller database):
- 10x smaller (6 MB vs 61 MB)
- Faster lookups
- Higher accuracy for country-level
- Requires code modification + rebuild

### ✅ Monitoring Database Health

Set up monitoring alerts:
```bash
# Create cron job to alert if database older than 14 days
# Add to /etc/cron.daily/nftban-geoip-check:

#!/bin/bash
DB="/var/lib/nftban/geoip/GeoLite2-City.mmdb"
if [ -f "$DB" ]; then
    AGE_DAYS=$(( ($(date +%s) - $(stat -c %Y "$DB")) / 86400 ))
    if [ $AGE_DAYS -gt 14 ]; then
        echo "WARNING: GeoIP database is $AGE_DAYS days old!" | \
            mail -s "NFTBan: GeoIP database outdated" root@localhost
    fi
fi
```

---

## 🆘 Need Help?

**Database issues:**
1. Check status: `nftban-core geoip status`
2. Check timer: `systemctl status nftban-core-geoip.timer`
3. View logs: `sudo journalctl -u nftban-core-geoip.service -n 50`
4. Force update: `sudo nftban-core geoip update`

**Still stuck?**
- Check [Troubleshooting](#-troubleshooting) section above
- Review [CLI Commands Reference](CLI-Commands-Reference)
- Run health check: `nftban health summary`

---

**Last updated:** December 2025 | NFTBan v1.0.0-beta
