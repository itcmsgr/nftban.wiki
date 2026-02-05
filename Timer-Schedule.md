# NFTBan Timer Schedule

**Version:** 1.6.0

## Design Philosophy

### Problems Solved

1. **Thundering Herd**: Multiple hosts firing at exact same time
2. **Duplicate Work**: Legacy separate exporters collecting same metrics multiple times
3. **Monitoring Gaps**: Missing `Persistent=true` caused data loss
4. **Resource Spikes**: All timers running simultaneously

### Solutions Implemented

1. **Unified Exporter**: Single collection, multiple export targets
2. **Deterministic Jitter**: `FixedRandomDelay=true` - same offset per host
3. **Staggered Boot**: Different `OnBootSec` values prevent boot storms
4. **Smart Intervals**: Queue timer increased 2min -> 5min (60% reduction)

---

## Timer Schedule Overview

### Primary Timer: Unified Exporter

The **unified exporter** is the single timer for all metrics collection and export:

| Timer | Interval | Boot Delay | Jitter | Purpose |
|-------|----------|------------|--------|---------|
| `nftban-unified-exporter.timer` | 60s | 45s | 30s (50%) | All metrics collection and export |

**Collection Groups:**
- **live** (60s): Active bans, events, daemon status
- **extended** (5min): Feed stats, module health
- **inventory** (1hr): Server info, configuration state

**Export Targets** (all optional):
- Prometheus textfile (if `NFTBAN_EXPORT_PROMETHEUS=true`)
- Zabbix (if `NFTBAN_ZABBIX_ENABLED=YES`)
- Connectors (if configured)

### High-Frequency Timers (< 5 min)

| Timer | Interval | Boot Delay | Jitter | Purpose |
|-------|----------|------------|--------|---------|
| unified-exporter | 60s | 45s | 30s (50%) | Metrics to all targets |
| watchdog | 90s | 2m | 15s (17%) | System health alerts |

### Medium-Frequency Timers (5-60 min)

| Timer | Interval | Boot Delay | Jitter | Purpose |
|-------|----------|------------|--------|---------|
| queue | 5m | 3m | 2m (40%) | Task queue processing |
| maintenance | 15m | - | 2m (13%) | SSH/IP monitoring, autoheal |

### Twice-Daily Timers

| Timer | Schedule | Jitter | Purpose |
|-------|----------|--------|---------|
| rbl-check | 02:00, 14:00 | 15m | RBL reputation check (every 12 hours) |

### Daily Timers (Staggered Schedule)

| Timer | Schedule | Jitter | Purpose |
|-------|----------|--------|---------|
| health | 03:00 | 30m | Full system health check |
| core-feeds | 03:00 | 30m | Threat feed updates |
| pro-inventory | 04:00 | 15m | Pro inventory collection |

### Weekly Timers

| Timer | Schedule | Jitter | Purpose |
|-------|----------|--------|---------|
| core-geoip | Sun 02:00 | 60m | GeoIP database update |
| suricata-update | Sun 03:00 | 60m | Suricata rules update |

---

## Timeline Visualization

```
Boot Sequence (first 5 minutes):
├─ 0:45  unified-exporter starts
├─ 2:00  watchdog starts
├─ 3:00  queue processor starts
└─ 5:00  all timers running

Hourly Pattern (with jitter):
├─ :00-:30  [unified-exporter window]
├─ :05-:35  [queue window]
└─ :15-:45  [maintenance window]

12-Hour Pattern:
├─ 02:00-02:15  rbl-check
└─ 14:00-14:15  rbl-check

Daily Pattern (staggered to avoid 03:00 pile-up):
├─ 03:00-03:30  health, core-feeds (30m jitter separates them)
└─ 04:00-04:15  pro-inventory
```

---

## Key Settings Explained

### `Persistent=true`
```ini
# CRITICAL for monitoring timers
# Without this: system reboot = missed data points
# With this: catches up on missed runs after boot
Persistent=true
```

### `FixedRandomDelay=true`
```ini
# DETERMINISTIC jitter based on machine-id
# Host A always fires at :15, Host B at :42
# Predictable for debugging, distributed for load
RandomizedDelaySec=30s
FixedRandomDelay=true
```

### `AccuracySec`
```ini
# Allows systemd to batch nearby timers
# Reduces CPU wakeups, improves power efficiency
# 10s for frequent timers, 1m for daily
AccuracySec=10s
```

---

## Timer Management

### Check Timer Status

```bash
# List all NFTBan timers with next/last fire times
systemctl list-timers 'nftban-*' --all

# Check specific timer
systemctl status nftban-unified-exporter.timer

# View timer logs
journalctl -u nftban-unified-exporter.timer --since '1 hour ago'
```

### Enable/Disable Timers

```bash
# Enable unified exporter
systemctl enable --now nftban-unified-exporter.timer

# Disable timer
systemctl disable --now nftban-unified-exporter.timer

# Verify
systemctl list-timers 'nftban-*'
```

### Timer Statistics

```bash
# Preview schedule
systemd-analyze calendar '*:0/15'

# Show actual fire times
systemctl show nftban-unified-exporter.timer -p LastTriggerUSec
systemctl show nftban-unified-exporter.timer -p NextElapseUSecRealtime
```

---

## Performance Impact

### v1.6.0 Architecture

- 1 unified exporter handles all collection and export
- Collection groups with appropriate intervals
- Single timer activation per minute = 60/hour

### Benefits

- **Reduced overhead**: One timer instead of multiple
- **Consistent collection**: All export targets receive same data
- **Efficient intervals**: live/extended/inventory groups
- **Staggered boot**: Exporters spread over 45 seconds

---

## Troubleshooting

### Timer not firing?
```bash
# Check timer status
systemctl status nftban-unified-exporter.timer

# Check if Persistent caught up
journalctl -u nftban-unified-exporter.timer | grep -i persistent
```

### Jitter too aggressive?
```bash
# Reduce jitter in timer file
RandomizedDelaySec=15s  # Instead of 30s

# Or disable for testing
RandomizedDelaySec=0
```

### Metrics delayed?
```bash
# Check actual fire times
systemctl show nftban-unified-exporter.timer -p LastTriggerUSec
systemctl show nftban-unified-exporter.timer -p NextElapseUSecRealtime

# Force immediate run
systemctl start nftban-unified-exporter.service
```

### Check for failed runs
```bash
# Look for failures in the last hour
journalctl -u 'nftban-*.timer' --since '1 hour ago' | grep -i fail

# Check service status
systemctl status nftban-unified-exporter.service
```

---

## See Also

- [Metrics Architecture](Metrics-Architecture) - Metrics design
- [Configuration Reference](Configuration-Reference) - Timer configuration
- [Metrics Architecture](Metrics-Architecture#zabbix-integration) - Zabbix export
- [CLI Commands Reference](CLI-Commands-Reference) - Timer commands
- [RBL Monitoring](RBL-Monitoring) - RBL monitoring documentation
