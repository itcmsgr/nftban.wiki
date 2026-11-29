# Exports & Integrations

> Type: Architecture
> Scope: Prometheus, VictoriaMetrics, Zabbix, Grafana, connectors
> Since: v1.39.0 (unified exporter), v1.78.0 (daemon /metrics)
> Terminology: [Glossary & Vocabulary](Glossary-and-Vocabulary)
> Last verified: v1.237.0 (2026-11-23), except the Grafana dashboard contents

---

## Purpose

> See also: [Metrics Architecture](Metrics-Architecture) | [Watchdog & Profiles](Watchdog-and-Resource-Profiles)

This page describes how NFTBan metrics reach external monitoring systems.
Export paths do not define truth or compute health. The daemon serves its own
metrics; the shell unified exporter collects its own set (kernel counters, local
files, daemon state) and pushes it to the enabled targets.

---

## Export Architecture

```
nftband daemon (Go)
    |
    +-- /metrics endpoint (localhost:9580)
    |       |
    |       +-- Prometheus (direct scrape)
    |       +-- VictoriaMetrics (direct scrape or vmagent)
    |
    +-- [via shell unified exporter]
            |
            +-- Textfile (.prom) --> node_exporter --> Prometheus/VM --> Grafana
            +-- Zabbix trapper (ZBXD protocol)
            +-- Connectors (Elasticsearch, Kafka, File)
            +-- Portal (pro.nftban.com, opt-in)
```

Two independent export paths exist. The Go daemon `/metrics` endpoint serves
Prometheus-format metrics directly. The shell unified exporter collects a
broader set of system metrics and pushes to multiple targets.

---

## Path 1: Daemon /metrics (Primary)

The daemon HTTP endpoint at `localhost:9580/metrics` is the primary integration
path for Prometheus-compatible systems.

| Property | Value |
|---|---|
| Protocol | HTTP GET, Prometheus exposition format |
| Bind | `127.0.0.1:9580` by default (`NFTBAN_API_ADDR` in `nftban.conf`) |
| ACL | `/metrics` answers only requests from `127.0.0.1` / `::1` (403 otherwise) |
| Metrics | names registered in `internal/metrics/` and `internal/watchdog/`; no fixed count is published |
| Latency | Negligible (in-process registry) |
| Dependencies | Daemon must be running |

### Prometheus

Prometheus scrapes `/metrics` directly. Add to `prometheus.yml`:

```yaml
scrape_configs:
  - job_name: 'nftban'
    scrape_interval: 15s
    static_configs:
      - targets: ['127.0.0.1:9580']
```

Prometheus must run on the same host as NFTBan (localhost ACL).

### VictoriaMetrics

VictoriaMetrics scrapes the same endpoint. No NFTBan-specific configuration
needed. Use the same scrape config as Prometheus, pointed at vmagent or
VictoriaMetrics single-node.

---

## Path 2: Shell Unified Exporter (Multi-Target)

The shell unified exporter runs on a 60-second systemd timer and pushes metrics
to all configured targets.

| Property | Value |
|---|---|
| Service | `nftban-unified-exporter.service` |
| Timer | `nftban-unified-exporter.timer` (`OnUnitActiveSec=60s`, `RandomizedDelaySec=30s`) |
| Entry point | `/usr/lib/nftban/exporters/nftban_unified_exporter.sh` (as of v1.237.0) |
| Config | `conf.d/metrics.conf` (+ `.local`), `conf.d/zabbix.conf`, `conf.d/connectors.conf`, `conf.d/portal.conf` (each + `.local`) |
| User | `nftban` (least privilege, CAP_NET_ADMIN) |
| Resources | 15% CPU, 128 MB memory, 32 tasks max, 120s timeout |


### Collection groups

Group frequency comes from `NFTBAN_COLLECT_EXTENDED_MULT` (5) and
`NFTBAN_COLLECT_INVENTORY_MULT` (60) in `metrics.conf`.

| Group | Frequency | Contents |
|---|---|---|
| **LIVE** | Every run (60s) | Daemon, bans, memory, nftables, connections, bandwidth |
| **EXTENDED** | Every 5 runs (5 min) | Module status, feed health, watchdog, eventbus |
| **INVENTORY** | Every 60 runs (1 hour) | OS, kernel, CPU, hostname, GeoIP, static config |

---

## Prometheus / Textfile Collector

The shell exporter writes Prometheus-format metrics to a textfile that
node_exporter serves.

| Property | Value |
|---|---|
| Switch | `NFTBAN_EXPORT_PROMETHEUS` in `conf.d/metrics.conf` — ships `"false"` |
| Output file | `NFTBAN_PROMETHEUS_TEXTFILE_DIR`/`NFTBAN_PROMETHEUS_OUTPUT_FILE` (default `/var/lib/node_exporter/textfile_collector/nftban.prom`) |
| Format | Prometheus text (HELP/TYPE annotations, no client timestamps) |
| Concurrency | `flock` on `nftban.prom.lock`, temp file + rename |

**Enable it explicitly.** The exporter has an auto-enable path for hosts where the
node_exporter textfile directory exists, but it applies only when
`NFTBAN_EXPORT_PROMETHEUS` is unset, and the shipped `metrics.conf` sets it to `"false"`.
As of v1.237.0, set it in `conf.d/metrics.conf.local`:

```bash
# /etc/nftban/conf.d/metrics.conf.local
NFTBAN_EXPORT_PROMETHEUS="true"
```

If the textfile directory does not exist, the export is skipped and recorded as
`directory_not_found`.

**Flow:**
```
Shell exporter --> nftban.prom --> node_exporter --> Prometheus/VM --> Grafana
```

### Grafana

A starter dashboard ships with NFTBan:

| Property | Value |
|---|---|
| File | `share/dashboards/grafana/nftban-overview.json` |
| Panels | 19 panels across 4 rows (Overview, Bans, Performance, Modules) |
| Datasource | Templated (`${datasource}`) for Prometheus or VictoriaMetrics |
| Metrics source | Shell exporter textfile names (via node_exporter) |

**Import:** Grafana -> Dashboards -> Import -> upload JSON file -> select datasource.

The dashboard uses shell exporter metric names (`nftban_status`,
`nftban_active_count`, `nftban_bans_24h`). These differ from daemon `/metrics`
names (`nftban_active_bans`, `nftban_bans_total`). The dashboard requires the
textfile export path to be active.

---

## Zabbix

As of v1.237.0.

NFTBan pushes metrics to Zabbix with the trapper protocol. No Zabbix agent or
`zabbix_sender` is required on the NFTBan host.

| Property | Value |
|---|---|
| Sender | `export_zabbix` in the shell unified exporter, run by `nftban-unified-exporter.timer` (every 60 s, up to 30 s random delay) as user `nftban` |
| Protocol | ZBXD header + JSON `sender data` request over TCP |
| Transport | `ncat`, else `nc` (one must be installed); timeout `NFTBAN_ZABBIX_TIMEOUT` (10 s) |
| Encryption | **None.** Metrics are sent unencrypted. See Limitations. |
| Template | `/usr/share/nftban/templates/zabbix/nftban_template_7x.yaml` (Zabbix 7.x; 100 trapper items) |
| Guide | `/usr/share/nftban/templates/zabbix/TEMPLATE_GUIDE.md` |
| Config | `/etc/nftban/conf.d/zabbix.conf`, overrides in `conf.d/zabbix.conf.local` |

### Operational flow

```
TARGET SYSTEM                              ZABBIX SERVER
Shell exporter collects metrics
    -> awk converts underscores to dots
       (nftban_daemon_up -> nftban.daemon.up)
    -> strips Prometheus labels, skips *_info{...} metrics
    -> builds one ZBXD packet (all items)  --TCP:10051-->  Trapper receives data
    -> sends via ncat/nc                                   Items in the template are updated
                                                           Triggers evaluate
```

The exporter logs `Zabbix: all metrics sent to <server>:<port>` when the reply contains
`"response":"success"`, otherwise `Zabbix: send failed - <reply>`. A `success` reply
can still report rejected items (`failed: N` in the server's `info` field); the
exporter does not read that count.

### Configuration

Use `nftban zabbix setup` (interactive, or `--server HOST [--port N] [--hostname NAME]
--non-interactive`). It writes `conf.d/zabbix.conf.local` (root:nftban, 0640). By hand:

```bash
# /etc/nftban/conf.d/zabbix.conf.local
NFTBAN_ZABBIX_ENABLED="true"
NFTBAN_ZABBIX_SERVER="<zabbix-server-or-proxy>"
NFTBAN_ZABBIX_PORT="10051"
NFTBAN_ZABBIX_HOSTNAME="auto"     # auto = output of `hostname -f`; must match the host name in Zabbix
```

Keys the exporter applies: `NFTBAN_ZABBIX_ENABLED` (exact `"true"`), `NFTBAN_ZABBIX_SERVER`,
`NFTBAN_ZABBIX_PORT`, `NFTBAN_ZABBIX_HOSTNAME`, `NFTBAN_ZABBIX_TIMEOUT`. The exporter
timer collects and sends whenever `NFTBAN_ZABBIX_ENABLED="true"` and
`nftban-unified-exporter.timer` is active (`nftban zabbix status` shows both); no other
metrics setting is needed.

Shipped keys that are **not applied** in v1.237.0:

| Key(s) | What actually happens |
|---|---|
| `NFTBAN_ZABBIX_TLS_ENABLED`, `NFTBAN_ZABBIX_PSK_ENABLED`, `_PSK_IDENTITY`, `_PSK_FILE`, `_TLS_CERT`, `_TLS_KEY`, `_TLS_CA` | Stored and displayed only. The connection is never encrypted. |
| `NFTBAN_ZABBIX_SECONDARY_ENABLED`, `_SECONDARY_SERVER`, `_SECONDARY_PORT`, `_SECONDARY_TLS_ENABLED` | No reader. Nothing is sent to a secondary server. |
| `NFTBAN_ZABBIX_INTERVAL` | Displayed only. The send cadence is the exporter timer (60 s). |
| `NFTBAN_ZABBIX_LLD_ENABLED`, `_LLD_INTERVAL`, `_SEND_TIMESTAMPS`, `_BATCH_SIZE`, `_METRICS_*` (8), `_DEBUG`, `_RETRIES` | No reader. Every collected metric is sent in one packet, once per run, without retry. |

### Template details

The 7.x template (`nftban_template_7x.yaml`) contains:
- **100 trapper items** (daemon, bans, feeds, resources, nftables, eventbus,
  network, connections, inventory, server metrics, conntrack)
- **2 triggers** on `nftban.daemon.up` (daemon down = DISASTER, no data for 5 min = HIGH)
- **17 host-inventory links** (hostname, OS, kernel and similar fields)
- no low-level discovery rules

**Import:** Zabbix → Data collection → Templates → Import → select the YAML file.
Set host inventory mode to "Automatic" for inventory auto-population. Only the 7.x
template ships; `nftban zabbix template --version 7.0 --output FILE` copies it.

The template's item list and the exporter's metric list are maintained separately.
After import, check **Latest data** for items that never receive a value.

### CLI

As of v1.237.0 (`cmd_zabbix.sh`):

```bash
nftban zabbix setup [--server HOST --port N --hostname NAME --non-interactive]
nftban zabbix status [--json]      # configuration, exporter timer state and last run
nftban zabbix test [--verbose|--dry-run|--quiet]   # connectivity test
nftban zabbix push [--dry-run]     # send now
nftban zabbix reload               # re-read config, then push
nftban zabbix enable | disable     # NFTBAN_ZABBIX_ENABLED in zabbix.conf.local
nftban zabbix template --version 7.0 [--output FILE]
nftban zabbix discover [modules|interfaces|countries|feeds|timers|--all]   # print LLD JSON
nftban zabbix config set KEY VALUE
```

`nftban zabbix setup` can also add an outbound accept rule (comment `zabbix-export`)
to the NFTBan output chain while `NFTBAN_ZABBIX_FIREWALL_AUTO="true"` (default);
`nftban zabbix disable` removes it.

### Limitations

- **No encryption.** As of v1.237.0 the exporter speaks the plain trapper protocol.
  The TLS/PSK keys and the `setup --tls/--psk` options are recorded but not applied,
  and `nftban zabbix status` / `nftban health` may show TLS/PSK as configured. Send
  metrics only over a private network or VPN, or to a local Zabbix proxy.
- **Single server.** Only `NFTBAN_ZABBIX_SERVER` receives data. Targets added with
  `nftban zabbix targets add` are listed by `nftban zabbix targets list` but receive
  nothing; the secondary-server keys are not read either.
- **Labels are stripped.** Per-feed, per-source, per-family breakdown is not
  available in Zabbix. Use Prometheus for label-based granularity.
- **No LLD in the push.** The template has no discovery rules and the timer does not
  send discovery data. `nftban zabbix discover` prints LLD JSON for manual use.
- **No retry.** One send per exporter run; a failure is logged and the next run sends
  fresh values.
- **`nftban zabbix template` defaults to version 5.0**, for which no template ships;
  pass `--version 7.0`.
- **`nftban zabbix config show`** reads `nftban.conf` and reports no configuration;
  use `nftban zabbix status` or read `conf.d/zabbix.conf[.local]`.

### Unreleased (v1.238.4, not yet published)

Merged for v1.238.4, not part of any released version: `nftban health` and
`nftban zabbix status` state that TLS/PSK is not applied and that the transport is
unencrypted (`transport_encrypted=false` in `status --json`); `setup` no longer offers
a TLS/PSK prompt. The transport itself is unchanged.

---

## Connectors (Elasticsearch, Kafka, File)

As of v1.237.0. Connectors are defined one per file in `/etc/nftban/connectors/<name>.conf`
(`CONNECTOR_NAME`, `CONNECTOR_TYPE`, `CONNECTOR_ENABLED`, type-specific keys). Manage
them with `nftban connector`:

```bash
nftban connector add es-prod --type elasticsearch --url https://es.example:9200
nftban connector list | show NAME | test NAME | push NAME
nftban connector enable NAME | disable NAME | remove NAME
```

The exporter timer sends to connectors only when `NFTBAN_EXPORT_CONNECTORS="true"`
in `conf.d/metrics.conf[.local]` (ships `"false"`). It then sends one JSON document
(timestamp, host, unlabelled numeric metrics) per run to each enabled connector:

| Type | Timer exporter (every run) | Keys used by the timer |
|---|---|---|
| `elasticsearch` | HTTP POST `<url>/<index>/_doc` | `CONNECTOR_ES_URL`, `CONNECTOR_ES_INDEX` (default `nftban-metrics`) |
| `kafka` | `kafkacat` producer (skipped if `kafkacat` is missing) | `CONNECTOR_KAFKA_BROKERS`, `CONNECTOR_KAFKA_TOPIC` |
| `file` | JSON line appended | `CONNECTOR_FILE_PATH` (default `/var/log/nftban/metrics.json`) |
| `syslog`, `webhook` | **not sent by the timer** | — (`nftban connector push NAME` sends one event) |

Limitations as of v1.237.0:
- The timer does not use `CONNECTOR_ES_USER` / `CONNECTOR_ES_PASS`; an Elasticsearch
  endpoint that requires authentication rejects the timer's posts. `nftban connector push`
  does use them.
- `conf.d/connectors.conf` is **not** the connector configuration. The exporter sources
  it but reads none of its keys (`NFTBAN_CONNECTOR_*`, ES/Kafka/Syslog/Webhook settings);
  a few are read only by health, status and repair checks.

**Unreleased (v1.238.4, #1503).** `nftban connector add` saves the file as `root:nftban`
`0640`, so the exporter (which runs as `nftban`) can read it; an unreadable connector
file is reported and fails the export cycle instead of counting as sent. Package
upgrades change existing `root:root` connector files to `root:nftban` `0640`. The timer
sends Elasticsearch user and password (through a temporary `0600` netrc file) and
counts only a `2xx` answer as delivered; a Kafka failure is recorded; `syslog` and
`webhook` connectors are reported as `not_supported_by_timer`.

---

## Portal (pro.nftban.com)

As of v1.237.0. Opt-in; off unless configured.

| Property | Value |
|---|---|
| Config | `/etc/nftban/conf.d/portal.conf` (template shipped at `/usr/lib/nftban/setup/portal.conf`; copy it and set the key) |
| Switch | `NFTBAN_PORTAL_ENABLED="true"` and `NFTBAN_PORTAL_API_KEY="<key>"` |
| Endpoint | `NFTBAN_PORTAL_URL` (default `https://pro.nftban.com/api/v1/ingest`), timeout `NFTBAN_PORTAL_TIMEOUT` (30 s) |
| Auth | `Authorization: Bearer <API key>` + `X-NFTBan-Host-Key` |
| Success | HTTP 2xx |

**What is sent, every exporter run (about once a minute) while enabled:**
- host key (`/etc/machine-id`, or SHA-256 of MAC + hostname), short hostname, FQDN,
  primary IPv4 address;
- inventory: MAC address, CPU model and cores, memory and disk size, physical/VM,
  DMI vendor, model and serial number, OS name and release, kernel, architecture,
  NFTBan version, panel, the addresses of every UP interface, subnet mask, and
  `NFTBAN_SERVER_LOCATION` if set;
- a per-module status list;
- every numeric metric from the exporter cache.

Enable it only if sending this host data to that endpoint is acceptable.

**Unreleased (v1.238.4, #1504).** The portal API key is no longer visible in process
arguments, and the portal refuses non-`https` URLs. For affected releases and key
rotation, see
[Known Limitations › Credential exposure in earlier releases](Known-Limitations-and-Validation-Scope#unreleased-v12383-credential-exposure-in-earlier-releases).

Known issue (v1.237.0): the per-module status list reads `/etc/nftban/modules/<module>.conf`,
a path that does not exist, so every module is reported as `0`. **Unreleased (v1.238.4,
#1505):** the list uses the same enable decision as the CLI, health and the Zabbix module
list (`1`/`0`, `null` when the decision cannot be made), and the portal payload is
built as valid JSON.

---

## Important Rules

1. **Exporters do not define truth.** The shell exporter is not a pure relay of
   the daemon: it also reads kernel counters and local files itself. If a value
   differs between the exporter and daemon `/metrics`, compare their sources.

2. **Single writer for textfile.** Only one process should write `nftban.prom`
   at a time. As of v1.237.0 the exporter timer runs only the shell unified
   exporter.

3. **Daemon /metrics is always the reference.** When Prometheus numbers and
   textfile numbers disagree, daemon `/metrics` is authoritative for runtime
   metrics. Textfile may have a different collection timestamp.

4. **Labels are not available in Zabbix.** Zabbix receives scalar values only.
   Per-feed, per-source, per-country breakdown requires Prometheus.

---

## Verification

```bash
# Check daemon /metrics is serving
curl -s http://127.0.0.1:9580/metrics | head -5

# Check textfile exporter is running
systemctl status nftban-unified-exporter.timer

# Check textfile output
cat /var/lib/node_exporter/textfile_collector/nftban.prom 2>/dev/null | wc -l

# Check the last Zabbix send (on the NFTBan host)
nftban zabbix status          # enabled, server, exporter timer state and last run
nftban zabbix test --verbose  # connectivity test against the configured server

# Check Zabbix is receiving (on Zabbix server)
# Latest Data -> filter by host -> check nftban.daemon.up

# Check Grafana dashboard
# Grafana -> Dashboards -> NFTBan Overview -> verify panels show data
```
