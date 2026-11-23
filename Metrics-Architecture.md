# Metrics & Evidence Model

> Type: Architecture (Verification & Trust)
> Scope: Counter catalog, evidence classes, metric interpretation, export
> Since: v1.81.0 (vocabulary + catalog freeze)
> Terminology: [Glossary & Vocabulary](Glossary-and-Vocabulary)
> Last verified: daemon endpoint, exporter paths and counter list against v1.237.0 (2026-11-23)

---

## Purpose

> See also: [Glossary](Glossary-and-Vocabulary) | [Health Model](Health-Model) | [NFT Schema](NFT-Schema-Validation) | [Known Limitations](Known-Limitations-and-Validation-Scope)

This page defines how NFTBan metrics work: what counters exist, what they
prove, what they do NOT prove, and how evidence flows from kernel to operator.

Metrics in NFTBan are semantic — every counter has one defined meaning.
The evidence model determines how counter values translate into health states.

---

## Evidence Classes

Every metric belongs to one evidence class:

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

## Kernel Counter Catalog

The authoritative list on a host is `nft list counters ip nftban` / `ip6 nftban`. The
tables below cover the input-path counters; the schema also defines output counters
(`output_loopback_accept`, `output_established_accept`, `output_tcp_accept`,
`output_udp_accept`, `output_egress_audit`).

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
| `input_whitelist_accept` | Base | ENFORCEMENT | Whitelist bypass (trusted traffic accepted) | Traffic is safe |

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
| `anchor_hygiene` | 0 | Packets entered pipeline |
| `anchor_trusted` | 1 | Reached trust phase |
| `anchor_ban` | 2 | Reached ban enforcement |
| `anchor_established` | 3 | Reached connection tracking |
| `anchor_detect` | 4 | Reached detection phase |
| `anchor_service` | 5 | Reached service admission |
| `anchor_final` | 6 | Reached final drop |

**Flow validation:** If `anchor_hygiene > 0` but a later anchor = 0, the
pipeline is structurally broken between those phases.

### Aggregate counters (DERIVED)

| Counter | Meaning | Rule |
|---|---|---|
| `total_input_accept` | Sum of all input accept paths | Cannot be used for module claims |
| `total_input_drop` | Sum of all input drop paths | Cannot be used for protection claims |

### Family-specific counters

- `input_syn_prefix_drop` (IPv6 only) — /64 prefix SYN rate exceeded (anti-rotation).
- `input_campaign_prefix_drop` (IPv4 only) — drops from the /24 campaign set.

---

## Module Evidence Mapping

How each module's effective state is derived from kernel evidence:

| Module | Evidence source | ENFORCING when | IDLE when |
|---|---|---|---|
| DDoS | 5 dedicated counters | Any counter > 0 | All counters = 0 |
| BotGuard | 6 dedicated sets | Ban/grey/emergency set > 0 elements | All sets empty |
| Portscan | Structure only | Never (no counter) | Always (validator limitation) |
| LoginMon | Journal (outside validator) | Never from validator | Always (validator limitation) |
| Blacklist (manual) | Dedicated set + counter | Elements > 0 AND drops > 0 | Elements = 0 |
| Blacklist (feeds/geoban) | Shared set + shared counter | `input_blacklist_drop` > 0 (family level) | Counter = 0 |

---

## Daemon `/metrics` endpoint

The Go daemon (`nftband`) exposes a Prometheus-compatible endpoint at
`http://127.0.0.1:9580/metrics`, registered via `promauto` on the default
registry. As of v1.237.0 (since v1.218.0) the listener binds `127.0.0.1:9580` by
default, and `/metrics` itself answers only requests from `127.0.0.1`/`::1`, so
Prometheus, VictoriaMetrics, or vmagent must run on the same host or reach it over
an SSH tunnel.

The same listener serves `/health` and `/api/v1/*` without authentication. A
non-loopback `NFTBAN_API_ADDR` is refused (the daemon logs `[SECURITY][ERROR]` and
binds loopback) unless the daemon's environment sets
`NFTBAN_API_ALLOW_INSECURE_BIND=YES`; if you do that, restrict `:9580` to trusted
sources.

The exact set of emitted metric names is defined by the daemon registrants
(`internal/metrics/`, `internal/watchdog/metrics.go`) — treat any published
count as a dated snapshot generated from code, not a fixed contract.

**Two metric surfaces, not one relay.** The daemon `/metrics` endpoint and the
shell unified exporter are **distinct** surfaces. The unified exporter is **not**
a pure relay of daemon metrics: it independently reads kernel counters
(`nft list counters`), collects some local/file-backed signals, and writes a
Prometheus textfile. Validator-backed health surfaces use the validator as their
canonical kernel-evidence source, which reduces — but does not eliminate —
independent kernel inspection across shell paths. Do not assume a single metric
value is computed identically on both surfaces; reconcile by source when they
disagree.

---

## Metrics Export

NFTBan exports metrics through the unified exporter service.

### Export flow

```
Kernel counters → nft list counters → exporter script → textfile/JSON
                                                            │
                                          ┌─────────────────┴──────────────┐
                                          ▼                                 ▼
                                    Prometheus                         JSON cache
                                    (textfile)                 (/var/cache/nftban/metrics/)
```

### Exporter service

| Property | Value |
|---|---|
| Service | `nftban-unified-exporter.service` |
| Timer | `nftban-unified-exporter.timer` |
| Output | JSON cache (on by default); Prometheus textfile when `NFTBAN_EXPORT_PROMETHEUS="true"` |
| Location | `/var/cache/nftban/metrics/` (`NFTBAN_JSON_CACHE_DIR`), `/var/lib/node_exporter/textfile_collector/nftban.prom` (`NFTBAN_PROMETHEUS_TEXTFILE_DIR`) |

Details and enablement: [Exports & Integrations](Exports-and-Integrations-v190).

### What is exported

- Named counter values
- Set element counts
- Service states
- Module health states (from validator)
- System metrics (ban count, feed ranges, uptime)

### What is NOT exported

- Raw kernel ruleset (too large)
- Per-IP set membership (privacy + size)
- Journal events (outside exporter scope)
- Meter contents (dynamic, not stable for export)

---

## Verification (MANDATORY)

```bash
# Check a specific counter
nft list counter ip nftban input_blacklist_drop
# Counter > 0 = ENFORCEMENT evidence. Counter = 0 = NEUTRAL.

# Check all counters
nft list counters ip nftban

# Check anchor flow
for a in anchor_hygiene anchor_trusted anchor_ban anchor_established \
         anchor_detect anchor_service anchor_final; do
    val=$(nft list counter ip nftban $a 2>/dev/null | grep packets | awk '{print $2}')
    echo "$a: $val packets"
done
# Decreasing values through pipeline is normal (traffic resolved at each phase)

# Check exporter output (textfile only if NFTBAN_EXPORT_PROMETHEUS="true")
head -10 /var/lib/node_exporter/textfile_collector/nftban.prom 2>/dev/null
ls -la /var/cache/nftban/metrics/

# Check via validator
nftban validate --json | jq '.modules.ddos.effective'
# "enforcing" if any DDoS counter > 0, "idle" if all zero
```

---

## Limitations

- **No BotGuard counter.** BotGuard enforcement evidence comes from set
  population, not a dedicated counter. The chain uses `total_input_drop`
  (aggregate) for inline drop counting.
- **No Portscan counter.** Portscan chain only logs. No kernel counter proves
  enforcement.
- **Shared counters.** `input_blacklist_drop` and `input_blacklist_manual_drop`
  cannot attribute enforcement to specific sources.
- **Exporter reads counters, not evidence.** The exporter reports raw counter
  values. It does not interpret them into health states — that is the
  validator's role.
- **Counter reset on rebuild.** All counters reset to 0 after
  `nftban firewall rebuild`. Zero post-rebuild is NEUTRAL, not failure.
