# GeoIP Database Guide

How NFTBan uses a GeoIP database for IP-to-country lookups, and how GeoBan gets the
country address ranges it blocks.

> Last verified: v1.237.0 (2026-11-23)

---

## Two separate data sources

As of v1.237.0 NFTBan uses two different sources for country data:

| Purpose | Source | Command |
|---|---|---|
| **IP-to-country lookups** (`nftban geoip lookup`, status, statistics) | A local `.mmdb` database in `/var/lib/nftban/geoip/` (DB-IP Country Lite by default, or MaxMind GeoLite2-Country) | `nftban geoip update` |
| **GeoBan country blocking** (`nftban geoban ban <CC>`) | Per-country IPv4 range lists downloaded from `ipdeny.com` (`https://www.ipdeny.com/ipblocks/data/countries/<cc>.zone`) | `nftban geoban ban`, `nftban geoban refresh` |

GeoBan does not resolve countries from the `.mmdb` database. Changing the GeoIP
provider does not change which ranges GeoBan blocks.

---

## IP-to-country lookups

```bash
nftban geoip update                     # download the database (runs nftban-core geoip update)
nftban geoip status                     # database file, build date, lookup test
nftban geoip lookup 192.0.2.10          # country of one address (example: documentation range)
nftban geoip lookup 192.0.2.10 json     # JSON output
```

`nftban-core` itself is installed at `/usr/lib/nftban/bin/nftban-core` and is not on
`PATH`; use the `nftban geoip ...` commands above.

### Database providers

| Provider | File | Config value | Requirement |
|---|---|---|---|
| DB-IP Country Lite (default) | `dbip-country-lite.mmdb` | `GEOIP_DB_SOURCE="dbip"` | none (CC BY 4.0; attribution: [DB-IP](https://db-ip.com)) |
| MaxMind GeoLite2-Country | `GeoLite2-Country.mmdb` | `GEOIP_DB_SOURCE="maxmind"` | a GeoLite2 license key in `GEOIP_MAXMIND_LICENSE_KEY` |

Downloads come from `https://download.db-ip.com/free/` (DB-IP) or
`https://download.maxmind.com/` (MaxMind). If `GEOIP_DB_SOURCE="maxmind"` is set without
a license key, the update falls back to DB-IP and says so. Only the Country edition is
downloaded; no City database is fetched.

### Which database lookups use

Lookups and `nftban geoip status` use the first file that exists, in this order:

1. `dbip-country-lite.mmdb`
2. `GeoLite2-City.mmdb`
3. `GeoLite2-Country.mmdb`

Because DB-IP is first, switching to MaxMind does not change lookups while the DB-IP
file is still present (see Limitations).

---

## Configuration

### Keys that are applied

As of v1.237.0 `nftban-core` reads these two keys from, in order (last value wins):
`conf.d/geoip/main.conf` → `conf.d/geoip/main.conf.local` → `conf.d/nftban-go.conf`
(legacy) → `conf.d/nftban-go.conf.local` (legacy) → `/etc/nftban/nftban.conf.local`.

| Key | Default | Meaning |
|---|---|---|
| `GEOIP_DB_SOURCE` | `dbip` | `dbip` or `maxmind` |
| `GEOIP_MAXMIND_LICENSE_KEY` | empty | MaxMind license key |

Set them with the CLI, which writes `conf.d/geoip/main.conf.local`. Run the first three
commands as root: `/etc/nftban/conf.d` is `0750 root:nftban` and `/var/lib/nftban/geoip`
is `0750 nftban:nftban`, so members of the `nftban` group cannot write either (as of v1.240.0):

```bash
nftban geoip config set-source maxmind
nftban geoip config set-key YOUR_LICENSE_KEY   # the file is set to mode 0600
nftban geoip update
nftban geoip config show
nftban geoip config test-download
```

### Shipped keys that are not applied

The shipped `conf.d/geoip/main.conf` uses other names. In v1.237.0 none of these is read:

| Key | Note |
|---|---|
| `GEOIP_PROVIDER` | Not read. Setting `GEOIP_PROVIDER="maxmind"` keeps DB-IP. Use `GEOIP_DB_SOURCE`. |
| `GEOIP_MAXMIND_KEY` (commented) | Not read. Use `GEOIP_MAXMIND_LICENSE_KEY`. |
| `GEOIP_DB_FILE`, `GEOIP_AUTO_UPDATE`, `GEOIP_UPDATE_INTERVAL`, `GEOIP_VERIFY_DOWNLOAD`, `GEOIP_CACHE_LOOKUPS`, `GEOIP_CACHE_TTL`, `GEOIP_LOG_UPDATES`, `GEOIP_LOG_FAILURES`, `GEOIP_PRIVATE_COUNTRY`, `GEOIP_UNKNOWN_COUNTRY` | Not read. File names are fixed; the schedule is the timer below. |

---

## GeoBan country blocking

`ban`, `unban`, `refresh`, `enable` and `disable` write under `/etc/nftban` (`0750 root:nftban`);
run them as root (as of v1.240.0):

```bash
nftban geoban ban CN RU        # as root: download the country lists and block them
nftban geoban unban RU         # as root
nftban geoban list             # countries configured
nftban geoban status
nftban geoban refresh          # as root: re-download the lists of configured countries
nftban geoban enable           # as root (or: disable)
```

`nftban geoban` passes `ban`, `unban`, `whitelist`, `unwhitelist`, `list`, `update`,
`status` and `refresh` to the `nftban geoip` handlers. Note that `nftban geoban update`
therefore updates the GeoIP **database**; use `refresh` for the country lists.

- A banned country's ranges are written to `/etc/nftban/geoban.d/50-ban-<CC>.conf` and
  loaded into `blacklist_ipv4` by the daemon's full sync (shared with feeds; see
  [Blacklist & Threat Intelligence](Blacklist-and-Threat-Intelligence)).
- As of v1.237.0 the download path writes **IPv4 ranges only**; no IPv6 country ranges
  are loaded.
- `GEOBAN_ENABLED` (`conf.d/geoban/main.conf`) ships `"true"`; with no country banned
  nothing is blocked. `GEOBAN_DEFAULT_POLICY` (`"allow"`) is displayed only; there is no
  "allow only listed countries" mode.

Verify in the kernel:

```bash
nft list set ip nftban blacklist_ipv4 | head
journalctl -u nftband | grep -E "SYNC.*Geoban" | tail -3
```


### GeoBan health (what M81-3 checks today)

As of v1.237.0, `nftban health` and the validator (contract M81-3) report the GeoBan
state from the GeoIP lookup database (`/var/lib/nftban/geoip/dbip-country-lite.mmdb`),
not from the country files GeoBan blocks from (`/etc/nftban/geoban.d/50-ban-<CC>.conf`).

- A missing or failed country file is not reported there. Check the configured countries
  with `nftban geoban list` and the loaded ranges with the kernel commands above.
- A GeoIP database warning (VAL-GEOBAN-001) does not by itself mean that GeoBan blocking
  stopped; the country files and the kernel set are the evidence for blocking.
- Country coverage is IPv4 only. IPv6 traffic from a banned country is not blocked by
  GeoBan.

Planned for v1.239 (not released): health checks the country files per country and
address family, and the GeoIP database gets its own result.

---

## Automatic updates

| Timer | Runs | Schedule |
|---|---|---|
| `nftban-core-geoip.timer` | `nftban-core geoip update` (database) | Sunday 02:30, up to 30 min random delay; 30 min after boot; missed runs made up |
| `nftban-geoban-refresh.timer` | `nftban geoip refresh` (GeoBan country lists) | Monday 03:30, up to 30 min random delay; 30 min after boot |

```bash
systemctl list-timers nftban-core-geoip.timer nftban-geoban-refresh.timer
journalctl -u nftban-core-geoip.service -n 50
journalctl -u nftban-geoban-refresh.service -n 50
```

---

## Troubleshooting

### Database file missing

```bash
ls -l /var/lib/nftban/geoip/
nftban geoip update            # as root
```

### Download fails

```bash
nftban geoip config test-download
nftban geoip config show      # for MaxMind, check that a key is set
```

### Permissions

`/var/lib/nftban/geoip` is `0750 nftban:nftban`, set by systemd-tmpfiles from the
package's FHS specification. To restore it, run `systemd-tmpfiles --create` as root
rather than changing ownership by hand.

### Wrong country returned

Update the database (`nftban geoip update`). VPN and proxy addresses show the
location of the VPN or proxy endpoint.

---

## Limitations

- **Provider switch does not affect lookups while the DB-IP file exists.** Lookups
  prefer `dbip-country-lite.mmdb`; after switching to MaxMind, the GeoLite2 file is
  downloaded but not used for lookups until the DB-IP file is removed.
- **GeoBan is IPv4-only** in v1.237.0 (country lists from ipdeny.com). IPv6 traffic
  from a banned country is not blocked by GeoBan. The IPv6 count shown by
  `nftban geoban list` is not reliable in v1.237.0: it counts lines containing `:`,
  which includes the comment header of each country file.
- **Country whitelisting has no firewall effect.** `nftban geoban whitelist <CC>`
  reports success and writes `/etc/nftban/geoban.d/40-whitelist-<CC>.conf`, but in
  v1.237.0 the firewall sync loads only `50-ban-*` files. Use `nftban whitelist add --static`
  for addresses that must not be blocked.
- **Shipped config key names differ from the ones the code reads** (see Configuration).

---

### As of v1.238.4

As of v1.238.4 (#1502).

- `nftban geoban whitelist <CC>` becomes a **GeoBan exception**: it removes that
  country's addresses from GeoBan blocking only. It is not a global whitelist; threat
  feeds, detection modules and manual bans still block those addresses.
- A country cannot be both blocked and excepted. The command refuses and names the
  command that removes the other entry.
- If the downloaded country data is invalid or empty, the command fails without a
  success message and keeps the existing file.
- The change is applied by the next GeoBan sync (queued, the same as ban/unban).

**Credential handling (v1.238.4, #1504):** see
[Known Limitations › Credential exposure in earlier releases](Known-Limitations-and-Validation-Scope#as-of-v12384-credential-exposure-in-earlier-releases).

---

## Related Documentation

- [Blacklist & Threat Intelligence](Blacklist-and-Threat-Intelligence) — shared blacklist set and counter
- [CLI Commands Reference](CLI-Commands-Reference)
- [Configuration Reference](Configuration-Reference)

---

**Validation:** the privilege of the geoip and geoban commands was read in the v1.240.0 source; not run on a host for this page. Downloads and country blocking: not yet verified for v1.240.0. Whitelist lifetimes: NFTBan v1.240.0, Debian 13, root console, IPv4 and IPv6, 2026-12-22: an entry added without `--static` was gone from the kernel set after `nftban sync`, `nftban firewall reload`, `nftban firewall rebuild` and a reboot; an entry added with `--static` stayed. Other distributions: not yet verified.
