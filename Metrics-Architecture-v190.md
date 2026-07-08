# Metrics Architecture

> Type: Architecture (Metrics, Evidence, Export)
> Scope: Daemon /metrics endpoint, kernel counter catalog, evidence classes
> Since: v1.78.0 (Go daemon /metrics), updated v1.88.0 | Last verified: v1.218.7
> Terminology: [Glossary & Vocabulary](Glossary-and-Vocabulary)

---

## Purpose

> See also: [Watchdog & Profiles](Watchdog-and-Profiles) | [Exports & Integrations](Exports-and-Integrations) | [Health Model](Health-Model) | [Architecture Overview](Architecture-Overview)

This page defines how NFTBan metrics work: what the daemon exposes, what kernel
counters exist, what they prove, and how data flows from kernel to operator.

---

## Truth Path

Metrics follow the same truth authority as all NFTBan components:

```
┌──────────────────────┐
│  Kernel (nftables)   │  Source of truth: sets, counters, chains, rules
└──────────┬───────────┘
           │ reads kernel state
┌──────────┴───────────┐
│  Validator           │  Truth interpreter: health, consistency, derived states
└──────────┬───────────┘
           │ health + structure consumed by daemon
┌──────────┴───────────┐
│  nftband daemon      │  Runtime surface: /metrics endpoint (108 metrics)
│  + watchdog          │  Pressure monitoring: CPU, MEM, IO, NET scores
└──────────┬───────────┘
           │ scraped or exported by adapters
┌──────────┴───────────┐
│  Export adapters      │  Prometheus scrape, Zabbix trapper, textfile collector
└──────────────────────┘
```

**Invariant:** Export adapters relay daemon metrics. They do not define truth,
compute health, or query the kernel independently. The daemon `/metrics` endpoint
is the canonical runtime metrics surface.

---

## Daemon /metrics Endpoint

The Go daemon (`nftband`) exposes a Prometheus-compatible HTTP endpoint. This
endpoint is always present when the daemon is running. As of v1.88.0:

| Property | Value |
|---|---|
| Endpoint | `http://127.0.0.1:9580/metrics` |
| Format | Prometheus exposition format (standard) |
| ACL | Localhost only (`127.0.0.1`, `::1`) |
| Registration | `promauto` on `prometheus.DefaultRegistry` |
| Total metrics | 108 unique metric names |
| Source | `cmd/nftband/daemon_http.go:99-105` (/metrics ACL) |

The localhost restriction prevents information disclosure. Prometheus,
VictoriaMetrics, or vmagent must run on the same host or use an SSH tunnel.

### Metric categories on /metrics

| Category | Count | Source |
|---|---|---|
| Ban/unban operations | 8 | `internal/metrics/nftban.go` |
| Feed operations | 6 | `internal/metrics/nftban.go` |
| Sync operations | 3 | `internal/metrics/nftban.go` |
| Queue/Event bus | 5 | `internal/metrics/nftban.go` |
| Auth/API | 4 | `internal/metrics/nftban.go` |
| Module status | 1 | `internal/metrics/nftban.go` |
| NFT CLI performance | 2 | `internal/metrics/nftban.go` |
| Protection modules (LoginMon, Portscan, DDoS, Suricata) | 16 | `internal/metrics/nftban.go` |
| IPC | 7 | `internal/metrics/nftban.go` |
| GeoIP/Country | 2 | `internal/metrics/nftban.go` |
| Errors | 1 | `internal/metrics/nftban.go` |
| Memory/Protection state | 6 | `internal/metrics/nftban.go` |
| Permanent bans + CIDR | 5 | `internal/metrics/nftban.go` |
| Port allow + Reconciliation + Schema + Whitelist | 8 | `internal/metrics/nftban.go` |
| Kernel rule counters | 4 | `internal/metrics/rule_counters.go` |
| Attack rate | 1 | `internal/metrics/attack_rate.go` |
| Watchdog (pressure, process, kernel, nftables, cost, CIDR) | 28 | `internal/watchdog/metrics.go` |
| Family init | 1 | `internal/nftbackend/backend.go` |

### Key metrics by role

**Core protection (always present):**
- `nftban_active_bans{family,type}` — current active bans (gauge)
- `nftban_bans_total{source,family}` — cumulative bans (counter)
- `nftban_unbans_total{source,family}` — cumulative unbans (counter)
- `nftban_module_enabled{module}` — which modules are on (gauge)
- `nftban_schema_validation_status` — schema health (gauge)

**Enforcement evidence (kernel-derived):**
- `nftban_nft_named_counter_packets_total{family,counter}` — named counter values
- `nftban_nft_set_elements{set,family}` — set element counts
- `nftban_nft_rules_total` — total firewall rules

**Operations (daemon runtime):**
- `nftban_feeds_ips_loaded{feed_name,family}` — IPs loaded per feed
- `nftban_ipc_requests_total{method,status}` — IPC activity
- `nftban_ban_enforcement_latency_seconds{op}` — ban operation latency
- `nftban_reconciliation_drift_total{set}` — set drift from expected state

**Pressure (watchdog, see [Watchdog & Profiles](Watchdog-and-Profiles)):**
- `nftban_pressure_score{dim}` — per-dimension pressure (CPU, MEM, IO, NET)
- `nftban_operating_mode{mode}` — NORMAL / DEGRADED / SURVIVAL
- `nftban_proc_rss_bytes` — daemon memory usage
- `nftban_conntrack_utilization` — connection tracking table usage

**Protection state (resource pressure responses):**
- `nftban_protection_active` — 1 if protection triggered
- `nftban_memory_pressure_level` — 0=normal, 1=warning, 2=high, 3=critical
- `nftban_cidr_limit_hard` — tier-based CIDR limit

### What is NOT on /metrics

| Component | Why excluded |
|---|---|
| Sampler (16 metrics) | Custom registry for deprecated UI — not on daemon |
| Analytics (3 metrics) | Not registered in daemon process |
| Suricata SID stats (17 metrics) | Registered in CLI process only |
| Shell exporter metrics (~137 names) | Textfile path, not daemon endpoint |

---

## Evidence Classes

Every kernel counter belongs to one evidence class:

| Class | What it proves | Does NOT prove |
|---|---|---|
| **STRUCTURAL** | Object exists in kernel | Function, correctness, effectiveness |
| **CONFIGURATIONAL** | Feature intended by config | Execution, runtime state |
| **RUNTIME** | Process or pipeline is operating | Correctness of output |
| **OBSERVATIONAL** | Traffic or events were seen | Correctness of response |
| **ENFORCEMENT** | Action taken that altered packet path | Attack mitigated, threat neutralized |
| **CONSISTENCY** | Multiple truth sources agree | Any individual source is correct |
| **DERIVED** | Computed interpretation | Primary truth (never authoritative alone) |

---

## Counter Interpretation Rules

### Rule 1: Positive vs neutral

- Counter > 0 = **POSITIVE** evidence (something happened)
- Counter = 0 = **NEUTRAL** (proves nothing)

**Hard rule:** Zero counters must NEVER be interpreted as failure, degradation,
or absence of attacks.

### Rule 2: Aggregates are not primary

`total_input_accept` and `total_input_drop` mix multiple semantic paths.
They cannot be used for module-level claims, protection claims, or
effectiveness claims. Use only for traffic volume estimation.

### Rule 3: Presence is not effectiveness

| Observation | Does NOT mean |
|---|---|
| Chain exists | Module is protecting |
| Set exists | Enforcement happening |
| Counter nonzero | Correct module action |
| Daemon running | Pipeline functioning |

### Rule 4: Enforcement includes accepts

The whitelist accept counter is ENFORCEMENT — it bypasses restriction checks.
Any rule that alters the packet decision path is enforcement.

### Rule 5: Anchor counters prove pipeline continuity

Anchor counters are the ONLY proof of packet traversal through pipeline phases.
If `anchor_hygiene > 0` but `anchor_detect = 0`, the pipeline is broken
between those phases.

### Rule 6: Shared counters cannot attribute

`input_blacklist_drop` is shared between feeds and geoban — cannot attribute.
`input_blacklist_manual_drop` is shared between LoginMon, portscan, and
operator bans — cannot attribute.

---

## Kernel Counter Catalog (IPv4 — 31 counters)

### Enforcement counters (PRIMARY)

| Counter | Module | Evidence | Meaning | Does NOT mean |
|---|---|---|---|---|
| `input_invalid_drop` | Base | ENFORCEMENT | Invalid state packets dropped | Attack blocked |
| `input_blacklist_manual_drop` | Blacklist (shared) | ENFORCEMENT | Manual blacklist drops | System under attack |
| `input_blacklist_drop` | Blacklist (shared) | ENFORCEMENT | Feed/geoban drops | Feeds are effective |
| `input_ct_ssh_drop` | DDoS | ENFORCEMENT | SSH connection limit exceeded | SSH attack blocked |
| `input_ct_http_drop` | DDoS | ENFORCEMENT | HTTP connection limit exceeded | HTTP attack blocked |
| `input_ct_mail_drop` | DDoS | ENFORCEMENT | Mail connection limit exceeded | Mail attack blocked |
| `input_syn_rate_exceeded` | DDoS | ENFORCEMENT | SYN rate exceeded | SYN flood mitigated |
| `input_whitelist_accept` | Base | ENFORCEMENT | Whitelist bypass accepted | Traffic is safe |

### Observational counters (SUPPORTING)

| Counter | Evidence | Meaning |
|---|---|---|
| `input_loopback_accept` | OBSERVATIONAL | Loopback traffic present |
| `input_established_accept` | OBSERVATIONAL | Established/related connections flowing |
| `input_icmp_accept` | OBSERVATIONAL | ICMP essential traffic accepted |
| `input_service_tcp_accept` | OBSERVATIONAL | Traffic reached TCP service admission |
| `input_service_udp_accept` | OBSERVATIONAL | Traffic reached UDP service admission |
| `input_port_allow_tcp_accept` | OBSERVATIONAL | Per-IP TCP access rule matched |
| `input_port_allow_udp_accept` | OBSERVATIONAL | Per-IP UDP access rule matched |

### Pipeline anchors (MARKER)

| Counter | Phase | Meaning |
|---|---|---|
| `anchor_hygiene` | 1 | Packets entered pipeline |
| `anchor_trusted` | 2 | Reached trust phase |
| `anchor_ban` | 3 | Reached ban enforcement |
| `anchor_established` | 4 | Reached connection tracking |
| `anchor_detect` | 5 | Reached detection phase |
| `anchor_service` | 6 | Reached service admission |
| `anchor_final` | 7 | Reached final drop |

### Aggregate counters (DERIVED)

| Counter | Meaning | Rule |
|---|---|---|
| `total_input_accept` | Sum of all input accept paths | Cannot be used for module claims |
| `total_input_drop` | Sum of all input drop paths | Cannot be used for protection claims |

### IPv6 additional counter

`input_syn_prefix_drop` — IPv6 /64 prefix SYN rate exceeded (anti-rotation).
IPv6 total: 32 counters.

---

## Module Evidence Mapping

| Module | Evidence source | ENFORCING when | IDLE when |
|---|---|---|---|
| DDoS | 5 dedicated counters | Any counter > 0 | All counters = 0 |
| BotGuard | 6 dedicated sets | Ban/grey/emergency set > 0 elements | All sets empty |
| Portscan | Structure only | Never (no counter) | Always (validator limitation) |
| LoginMon | Journal (outside validator) | Never from validator | Always (validator limitation) |
| Blacklist (manual) | Dedicated set + counter | Elements > 0 AND drops > 0 | Elements = 0 |
| Blacklist (feeds/geoban) | Shared set + counter | `input_blacklist_drop` > 0 | Counter = 0 |

---

## Verification

```bash
# Check daemon /metrics endpoint (must run on same host)
curl -s http://127.0.0.1:9580/metrics | grep nftban_active_bans

# Check a specific kernel counter
nft list counter ip nftban input_blacklist_drop
# Counter > 0 = ENFORCEMENT evidence. Counter = 0 = NEUTRAL.

# Check all kernel counters
nft list counters ip nftban

# Check anchor flow
for a in anchor_hygiene anchor_trusted anchor_ban anchor_established \
         anchor_detect anchor_service anchor_final; do
    val=$(nft list counter ip nftban $a 2>/dev/null | grep packets | awk '{print $2}')
    echo "$a: $val packets"
done

# Check via validator
nftban-validate --json | jq '.modules.ddos.effective'

# Check textfile exporter output
cat /var/lib/node_exporter/textfile_collector/nftban.prom 2>/dev/null | head -10
```

---

## Limitations

- **No BotGuard counter.** BotGuard enforcement evidence comes from set
  population, not a dedicated counter.
- **No Portscan counter.** Portscan chain only logs. No kernel counter proves
  enforcement.
- **Shared counters.** `input_blacklist_drop` and `input_blacklist_manual_drop`
  cannot attribute enforcement to specific sources.
- **Localhost-only /metrics.** The daemon endpoint is restricted to `127.0.0.1`
  and `::1`. External scrapers require a co-located agent or SSH tunnel.
- **Counter reset on rebuild.** All counters reset to 0 after
  `nftban firewall rebuild`. Zero post-rebuild is NEUTRAL, not failure.
