# Permanent Ban Cleanup (`nftban cleanup`)

> As of v1.237.0; unchanged on main `f98c7852` (2026-11-25) and on main `ef50802e` (2026-11-26).
> Examples are taken from the code at that commit; **re-verify on the v1.238.2 RC packages** before
> relying on exact output.

`nftban cleanup` removes **old automatic permanent bans** so that ban sets do not grow without limit.
It never removes a ban on its own: you preview, then execute.

---

## What can be removed, and what is protected

A ban is held by one or more **reasons**: the `blacklist.d` files that list the address (for example
`30-persistent-offenders.conf`). Cleanup removes individual reasons. An address leaves the firewall only
when no reason is left (`cmd/nftband/daemon_cleanup_v1237.go:155-215`).

A reason is **eligible** only when all of these hold (`internal/safety/cleanup_eligibility.go:17-24,109-150`):
- its source is an automatic one: `persistent`, `login`, `portscan` or `ddos`. Manual, feed and GeoBan
  bans are never candidates;
- the address is tracked with the time it was banned, recorded at ban time;
- that ban time is older than **30 days** (`internal/safety/limits.go:174`, `BanAgeThresholdDays = 30`).

A reason is **never selected** (excluded) when:

| Exclusion | Meaning |
|---|---|
| `recorded-manual` | the address is also in the manual list; it stays until you unban it |
| `protected` | the address was marked with `nftban protect <ip>` |
| `unknown-age-not-tracked` | no tracking entry: the age is unknown and is never guessed |
| `legacy-age-unverified` | tracked before v1.237.0 without a ban-time age |
| `ambiguous-provenance` | the tracked source differs from the reason file |
| `unreliable-age-bulk-window` | the recorded time falls in a window where many bans were re-recorded at once |
| `younger-than-threshold` | banned less than 30 days ago |
| `rollout-rewrite` | re-recorded by an earlier upgrade procedure, so the stored age is not the ban time |

Bans tracked before the upgrade to v1.237.0 are therefore not removed by cleanup, whatever their age.

---

## Workflow

All modes need the daemon (`nftband`) running (`cli/lib/nftban/cli/cmd_cleanup.sh:97-101`).

### 1. Look at the numbers

```bash
nftban cleanup --stats
```

### 2. Preview (default, changes nothing)

```bash
nftban cleanup --dry-run            # same as: nftban cleanup
nftban cleanup --dry-run --count 50 # at most 50, oldest first
```

The preview lists the reasons that **would** be removed and, under "Excluded (never selected)", how many
were excluded for each reason in the table above. It uses the same selection as `--execute`.

### 3. Execute

```bash
nftban cleanup --execute            # asks: Are you sure you want to proceed? [y/N]
nftban cleanup --execute --count 50
nftban cleanup --execute --yes      # no prompt; required with --json or without a terminal
```

It reports removed reasons, earlier interrupted removals it finished, failures, and the excluded counts.

Rules (`cmd_cleanup.sh:58-95`): only one of `--dry-run`, `--execute`, `--stats` (two different modes are
refused); `--count` takes 1–999999 (default 100); `--execute` needs the confirmation or `--yes`.

### How one removal works

For each selected reason, under the lock of every reason file
(`daemon_cleanup_v1237.go:155-215`):
1. re-check eligibility with the current state; skip if it no longer qualifies;
2. mark the entry as "removal pending";
3. remove the address from that reason file;
4. if another reason still lists the address, keep the firewall entry and clear the mark;
5. otherwise delete the address from the firewall set, then its tracking entry.

If the run stops part-way, the next run finishes the marked removals first.

---

## Protecting an address

```bash
nftban protect <ip>      # never removed by cleanup
nftban unprotect <ip>
```

---

## Recovery

Cleanup does not keep a copy of the removed reasons. To block an address again, ban it again:

```bash
nftban ban <ip>          # permanent manual ban (asks for confirmation); manual bans are never cleaned
```

Check the result in the kernel, not only in CLI output:

```bash
nftban search <ip>
nft list set ip nftban blacklist_manual_ipv4 | grep <ip>
```

---

## See also

- [CLI Commands Reference](CLI-Commands-Reference)
- [Blacklist & Threat Feeds](Blacklist-and-Threat-Intelligence)
