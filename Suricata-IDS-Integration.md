# Suricata IDS Integration

> Last verified: v1.237.0 (2026-11-23)

Suricata is an external IDS. NFTBan does not install, configure, update or manage it.
This page describes what NFTBan v1.237.0 ships for Suricata and what it does not.

---

## What ships

- **CLI.** `nftban suricata status` (also `--json`) and `nftban suricata help`. Since
  v1.228.2 these are the only `nftban suricata` subcommands. `status` is read-only,
  contacts nothing on the host, reports that the integration is dormant, and exits 2.
  The former `install`, `enable`, `disable`, `filters`, `rules`, `daemon`,
  `set-threshold`, `set-action`, `iface`, `profile` and `scan` subcommands were retired
  in v1.228.2 and are not available.
- **Units.** NFTBan ships no Suricata service, rule-management or update timer
  (see [Systemd Units & Timers](Systemd-Units-Overview)).
- **Alert input.** When PortScan or LoginMon runs in Suricata mode, it reads Suricata
  alerts from `/var/log/nftban/suricata/eve-alerts.json`. Producing that file is the
  operator's responsibility (Suricata EVE output configured to write it). DDoS in
  Suricata mode places a block rule, but nothing in NFTBan consumes DDoS alerts from
  Suricata (v1.237.0 and Unreleased v1.238.4).

## Modes that use Suricata alerts

| Module | Key | Values | Page |
|---|---|---|---|
| DDoS | `DDOS_MODE` | `auto` / `classic` / `suricata` | [DDoS Protection](DDoS-Protection) |
| PortScan | `PORTSCAN_MODE` | `auto` / `classic` / `suricata` | [Portscan Detection](Portscan-Detection) |
| LoginMon | `LOGIN_MODE` | `auto` / `classic` / `suricata` / `hybrid` | [Login Monitoring](Login-Monitoring) |

In `auto`, a module uses Suricata only when it detects Suricata on the host. For
DDoS and PortScan, `hybrid` is a legacy value that is refused.

**DDoS, Unreleased (v1.238.4, #1531):** `auto` keeps DDoS in classic mode even when
Suricata is available (`nftban ddos status` shows the basis
`auto_suricata_mode_not_admitted`). An explicit `DDOS_MODE=suricata` is honoured with a
warning in `nftban ddos status`, `nftban ddos mode` and `nftban status`. The new DDoS
fallback applies only to DDoS. See
[DDoS Protection › Mode selection](DDoS-Protection#mode-selection-unreleased-v12383).

## Known limitation

See [Known Limitations › Suricata alert input](Known-Limitations-and-Validation-Scope#suricata-alert-input-as-of-v12370):
bans already in the kernel stay enforced, but a missing or stalled alert file stops
new Suricata-driven detections. The package does not create or rotate the file; a
logrotate template ships at `/etc/nftban/templates/nftban-suricata.logrotate` and is
not installed. A repair is planned (not released).

**Unreleased (v1.238.4), PortScan:**
- The Suricata binary is found at the configured path, the default path or through
  `PATH`, including the EPEL location `/usr/sbin/suricata` (#1535). If Suricata is not
  ready when `PORTSCAN_MODE=suricata` is set, PortScan keeps `classic` and reports the
  transition as incomplete.
- Each EVE alert is acted on once, and the read position persists across cycles and
  restarts (#1538). Before the fix, one alert led to a new ban every minute.
- Known limitation: alert scores are not carried from one daemon cycle to the next.

## Verification

```bash
nftban suricata status                       # dormant-state report (exit code 2)
ls -la /var/log/nftban/suricata/eve-alerts.json
stat -c '%y' /var/log/nftban/suricata/eve-alerts.json   # is it still being written?
nftban ddos mode                             # effective DDoS mode
nftban portscan mode                         # effective PortScan mode
```

## Removed content

Earlier versions of this page documented detection filters, alert routing, resource
profiles, rule management, the Suricata daemon commands and host tuning (irqbalance,
NIC offload, RSS, memory sizing). Those described retired commands or general Suricata
host tuning rather than NFTBan v1.237.0 behaviour and were removed. They remain in the
wiki history.

## See Also

- [Known Limitations & Validation Scope](Known-Limitations-and-Validation-Scope)
- [Systemd Units & Timers](Systemd-Units-Overview)
- [Logging, Rotation & Retention](Logging-Rotation-and-Retention)
