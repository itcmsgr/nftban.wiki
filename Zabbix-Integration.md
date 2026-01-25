# Zabbix Integration

**Version:** 1.6.0 | **Updated:** January 2026

NFTBan provides native Zabbix integration via the trapper protocol, enabling real-time metrics export to Zabbix servers with support for Low-Level Discovery (LLD).

---

## Overview

The Zabbix exporter sends metrics directly to Zabbix using the native trapper (sender) protocol. Features include:

- **Unified exporter** - Single timer handles all metrics collection and export
- **Multi-target support** - Send to multiple Zabbix servers with failover
- **TLS/PSK encryption** - Secure communication with Zabbix 5.x+
- **Low-Level Discovery (LLD)** - Dynamic discovery of modules, interfaces, countries, feeds, timers
- **85+ metrics** - Comprehensive coverage of daemon, bans, events, feeds, geoban, nftables
- **Batch sending** - Efficient metric delivery with configurable intervals

---

## Architecture

Zabbix export is handled by the **unified exporter**:

```
┌─────────────────────────────────────────────────────────────────┐
│                    Unified Exporter                              │
│                    nftban-unified-exporter.timer                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   stats.json ──► Collection ──► zabbix_sender ──► Zabbix Server │
│   bans.log                      (trapper protocol)              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**Timer:** `nftban-unified-exporter.timer` (60s interval)

---

## Quick Start

### 1. Enable Zabbix Export

Edit `/etc/nftban/conf.d/zabbix.conf`:

```bash
# Enable Zabbix exporter
NFTBAN_ZABBIX_ENABLED="YES"

# Primary Zabbix server
NFTBAN_ZABBIX_SERVER="zabbix.example.com"
NFTBAN_ZABBIX_PORT="10051"

# Hostname as registered in Zabbix (leave empty for system hostname)
NFTBAN_ZABBIX_HOSTNAME=""

# Enable server inventory metrics
NFTBAN_ZABBIX_METRICS_SERVER="YES"
```

### 2. Ensure Unified Exporter is Running

```bash
# Enable the unified exporter timer
systemctl enable --now nftban-unified-exporter.timer

# Verify it's running
systemctl status nftban-unified-exporter.timer
```

### 3. Import Zabbix Template

Templates are located at `/usr/share/nftban/templates/zabbix/`:

| Zabbix Version | Template File | Format |
|----------------|---------------|--------|
| **7.0+** | `nftban_template_7x.yaml` | YAML with `template_groups` |
| **6.x** | `nftban_template_6x.yaml` | YAML with `groups` |
| **5.x** | `nftban_template_5x.xml` | XML format |

Import via Zabbix web interface: **Data collection -> Templates -> Import**

> **Note:** Zabbix 7.0 uses `template_groups` instead of `groups` in the YAML schema. Use the 7.x template for best compatibility.

### 4. Link Template to Host

1. Go to **Configuration -> Hosts**
2. Select your NFTBan host
3. **Templates** tab -> Link `NFTBan` template

### 5. Test Connection

```bash
nftban zabbix test
```

---

## Configuration Reference

### Basic Settings

Configuration file: `/etc/nftban/conf.d/zabbix.conf`

| Setting | Default | Description |
|---------|---------|-------------|
| `NFTBAN_ZABBIX_ENABLED` | `false` | Enable/disable Zabbix export |
| `NFTBAN_ZABBIX_SERVER` | (empty) | Primary Zabbix server hostname/IP |
| `NFTBAN_ZABBIX_PORT` | `10051` | Zabbix trapper port |
| `NFTBAN_ZABBIX_HOSTNAME` | `auto` | Host name as registered in Zabbix |
| `NFTBAN_ZABBIX_INTERVAL` | `60` | Metrics push interval (seconds) |

### Multi-Target / Failover

| Setting | Default | Description |
|---------|---------|-------------|
| `NFTBAN_ZABBIX_SERVER_SECONDARY` | (empty) | Secondary Zabbix server |
| `NFTBAN_ZABBIX_PORT_SECONDARY` | `10051` | Secondary server port |
| `NFTBAN_ZABBIX_SEND_MODE` | `failover` | Send mode: `all`, `primary`, `failover` |

**Send Modes:**
- `all` - Send to all configured servers
- `primary` - Send only to primary server
- `failover` - Send to primary, fall back to secondary on failure

### TLS/PSK Encryption

| Setting | Default | Description |
|---------|---------|-------------|
| `NFTBAN_ZABBIX_TLS_ENABLED` | `false` | Enable TLS encryption |
| `NFTBAN_ZABBIX_TLS_PSK_IDENTITY` | (empty) | PSK identity string |
| `NFTBAN_ZABBIX_TLS_PSK_FILE` | (empty) | Path to PSK file |

### Advanced Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `NFTBAN_ZABBIX_BATCH_SIZE` | `100` | Max metrics per batch |
| `NFTBAN_ZABBIX_RETRY_COUNT` | `3` | Retry attempts on failure |
| `NFTBAN_ZABBIX_RETRY_INTERVAL` | `5` | Seconds between retries |
| `NFTBAN_ZABBIX_LLD_INTERVAL` | `0` | LLD refresh interval (0 = sync with metrics) |

---

## CLI Commands

### Status & Monitoring

```bash
# Show exporter status and target health
nftban zabbix status

# Show detailed status with metrics
nftban zabbix status --verbose
```

### Testing

```bash
# Test connectivity to Zabbix server
nftban zabbix test

# Test with specific server
nftban zabbix test --server zabbix.example.com --port 10051
```

### Manual Operations

```bash
# Force immediate metric push
nftban zabbix push

# Dry run - show what would be sent
nftban zabbix push --dry-run

# Trigger LLD discovery data send
nftban zabbix discovery
```

### Configuration

```bash
# Show current configuration
nftban zabbix config

# Validate configuration
nftban zabbix config --validate
```

---

## Metrics Reference

### Daemon Metrics

| Key | Type | Description |
|-----|------|-------------|
| `nftban.daemon.uptime` | Counter | Daemon uptime in seconds |
| `nftban.daemon.version` | Text | NFTBan version string |
| `nftban.daemon.status` | Gauge | 1=running, 0=stopped |
| `nftban.daemon.pid` | Gauge | Process ID |

### Ban Metrics

| Key | Type | Description |
|-----|------|-------------|
| `nftban.bans.active` | Gauge | Currently active bans |
| `nftban.bans.total` | Counter | Total bans since start |
| `nftban.bans.temporary` | Gauge | Temporary bans count |
| `nftban.bans.permanent` | Gauge | Permanent bans count |
| `nftban.bans.rate` | Gauge | Bans per minute |
| `nftban.unbans.total` | Counter | Total unbans since start |

### Event Metrics

| Key | Type | Description |
|-----|------|-------------|
| `nftban.events.processed` | Counter | Events processed total |
| `nftban.events.dropped` | Counter | Events dropped total |
| `nftban.events.rate` | Gauge | Events per second |
| `nftban.events.queue_size` | Gauge | Current event queue size |

### Feed Metrics

| Key | Type | Description |
|-----|------|-------------|
| `nftban.feeds.enabled` | Gauge | Enabled feed count |
| `nftban.feeds.loaded` | Gauge | Successfully loaded feeds |
| `nftban.feeds.failed` | Gauge | Failed feed count |
| `nftban.feeds.ips_total` | Gauge | Total IPs from feeds |
| `nftban.feeds.last_update` | Timestamp | Last feed update time |

### NFTables Metrics

| Key | Type | Description |
|-----|------|-------------|
| `nftban.nftables.rules_total` | Gauge | Total rules count |
| `nftban.nftables.sets_total` | Gauge | Total sets count |
| `nftban.nftables.elements_total` | Gauge | Total set elements |
| `nftban.nftables.apply_latency` | Gauge | Rule apply latency (ms) |
| `nftban.nftables.apply_errors` | Counter | Apply errors total |

### Server Inventory Metrics

Both 6.x and 7.x templates include comprehensive server inventory with automatic Zabbix inventory population:

| Key | Type | Inventory Link | Description |
|-----|------|----------------|-------------|
| `nftban.server.hostname` | Text | NAME | Short hostname |
| `nftban.server.fqdn` | Text | HOST_NETMASK | Fully qualified domain name |
| `nftban.server.os` | Text | OS | OS identifier (fedora, ubuntu) |
| `nftban.server.os_release` | Text | OS_SHORT | Pretty name (Fedora 42, Ubuntu 24.04) |
| `nftban.server.kernel` | Text | SOFTWARE | Kernel version |
| `nftban.server.arch` | Text | TYPE | Architecture (x86_64, aarch64) |
| `nftban.server.cpu_cores` | Gauge | - | CPU core count |
| `nftban.server.cpu_model` | Text | HARDWARE | CPU model name |
| `nftban.server.memory_total` | Gauge | - | Total RAM (bytes) |
| `nftban.server.memory_available` | Gauge | - | Available RAM (bytes) |
| `nftban.server.uptime` | Counter | - | Server uptime (seconds) |
| `nftban.server.boot_time` | Timestamp | - | Boot timestamp |
| `nftban.server.primary_ip` | Text | HOST_ROUTER | Primary IPv4 address |
| `nftban.server.interfaces` | Text | - | Network interfaces (JSON array) |
| `nftban.server.timezone` | Text | - | System timezone |
| `nftban.server.virtualization` | Text | TYPE_FULL | VM type (kvm, vmware, docker, none) |
| `nftban.server.cloud_provider` | Text | VENDOR | Cloud (aws, gcp, azure, digitalocean) |
| `nftban.server.region` | Text | LOCATION | Cloud region/datacenter |
| `nftban.server.load_1m` | Float | - | 1-minute load average |
| `nftban.server.load_5m` | Float | - | 5-minute load average |
| `nftban.server.load_15m` | Float | - | 15-minute load average |

---

## Low-Level Discovery (LLD)

NFTBan supports automatic discovery for dynamic entities:

### Discovery Rules

| Discovery Key | Macro | Description |
|---------------|-------|-------------|
| `nftban.discovery.modules` | `{#MODULE}` | Protection modules |
| `nftban.discovery.interfaces` | `{#INTERFACE}` | Network interfaces |
| `nftban.discovery.countries` | `{#COUNTRY}` | Blocked countries |
| `nftban.discovery.feeds` | `{#FEED}` | Threat feeds |
| `nftban.discovery.timers` | `{#TIMER}` | Systemd timers |

### Item Prototypes

Each discovery rule creates items using the discovered macros:

```
# Module discovery creates:
nftban.module.status[{#MODULE}]
nftban.module.bans[{#MODULE}]
nftban.module.events[{#MODULE}]

# Feed discovery creates:
nftban.feed.status[{#FEED}]
nftban.feed.ips[{#FEED}]
nftban.feed.last_update[{#FEED}]
```

---

## Troubleshooting

### Connection Issues

```bash
# Test basic connectivity
nc -zv zabbix.example.com 10051

# Test with zabbix_sender
zabbix_sender -z zabbix.example.com -p 10051 -s "$(hostname)" -k "nftban.test" -o 1

# Check unified exporter logs
journalctl -u nftban-unified-exporter.service -f | grep -i zabbix
```

### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| Connection refused | Firewall blocking | Allow outbound 10051/tcp |
| Host not found | Wrong hostname in Zabbix | Verify `NFTBAN_ZABBIX_HOSTNAME` matches Zabbix host |
| Items not updating | Template not linked | Link NFTBan template to host |
| TLS handshake failed | PSK mismatch | Verify PSK identity and key |

### Debug Mode

```bash
# Enable verbose logging
NFTBAN_ZABBIX_DEBUG="true"

# View debug output
nftban zabbix push --dry-run --verbose
```

---

## See Also

- [Metrics Architecture](Metrics-Architecture) - Overall metrics design
- [Connectors Guide](Connectors-Guide) - Generic export connectors (ES, Kafka, File)
- [Configuration Reference](Configuration-Reference) - Full configuration options
- [CLI Commands Reference](CLI-Commands-Reference) - Complete CLI documentation
- [Timer Schedule](Timer-Schedule) - Timer architecture
