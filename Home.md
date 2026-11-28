<p align="center">
  <img src="https://nftban.com/nftban-logo.png" alt="NFTBan logo" width="140" height="140">
</p>

<h1 align="center">NFTBan</h1>

NFTBan is an open-source Linux Intrusion Prevention System (IPS) and firewall
manager built on nftables, designed to integrate cleanly with modern Linux
security stacks.

---

## System Definition

NFTBan enforces protection through nftables kernel rules. All packet decisions
(accept, drop, bypass) happen in the kernel. Userspace components (daemon, CLI)
write to kernel sets and present kernel-derived state. They do not enforce.

NFTBan is defined by:

- **Kernel state** — the source of truth (what is actually enforcing)
- **Validator interpretation** — derives health from kernel evidence
- **Vocabulary** — frozen terminology contract (v1.81)
- **Module contracts** — per-module evidence rules and structural requirements
- **CI gates** — automated enforcement of these contracts

---

## Truth Authority Model

When sources disagree, higher priority wins. Always.

| Priority | Source | Role |
|---|---|---|
| 1 (highest) | **Kernel** (`nft list ruleset`) | What is actually enforcing right now |
| 2 | **Validator** (`nftban validate --json`) | Derives health state from kernel. Authoritative for interpretation. |
| 3 | **CLI** (`nftban status`, `nftban health`) | Renders validator output. Never computes truth independently. |
| 4 (lowest) | **Config** (`/etc/nftban/conf.d/`) | Operator intent. May disagree with kernel. |

---

## Health Model

NFTBan evaluates module health through a **4-axis model**, then applies a fifth
**consistency axis** at system level. Each enabled module is checked on four
independent axes:

| Axis | What it checks | Values |
|---|---|---|
| **Config** | Is the module intended to be on? | ENABLED / DISABLED |
| **Structural** | Do the kernel objects exist? | PRESENT / MISSING |
| **Runtime** | Is the required daemon running? | RUNNING / STOPPED / ERROR |
| **Effective** | Is the module taking action? | ENFORCING / OBSERVING / IDLE |
| **Consistency** | Do config and kernel agree? | OK / MISMATCH |

A fifth axis, **Consistency**, checks config-vs-kernel agreement after module
evaluation. ENABLED + MISSING = MISMATCH (DEGRADED). DISABLED + PRESENT =
valid residual (OK).

The overall system reports one of four health states:

| State | Meaning | Exit code |
|---|---|---|
| **PROTECTED** | All axes pass, system capable of enforcement | 0 |
| **IDLE** | All axes pass, no relevant traffic observed | 0 |
| **DEGRADED** | One or more axes fail, partial protection | 1 |
| **DOWN** | Critical failure, no viable protection | 2 |

Precedence: DOWN > DEGRADED > IDLE > PROTECTED.

For the full derivation logic, see [Health Model](Health-Model).

---

## Evidence Model

Every claim about system state must trace to one of these evidence types:

| Evidence | What it proves | Strength |
|---|---|---|
| **Kernel counter > 0** | Enforcement action occurred (drops, rate limits) | Strong |
| **Kernel set population > 0** | Classification or ban entries exist | Strong |
| **Kernel structure exists** | Chain, set, or table is present | Weak (presence only, not effectiveness) |
| **Journal/log event** | Detection or ban event occurred | Context-dependent (external to validator) |
| **Config value** | Operator intended this state | Intent only (not truth) |

### Interpretation rules

- Counter > 0 = POSITIVE evidence (something happened)
- Counter = 0 = NEUTRAL (proves nothing — not failure)
- Structure exists does NOT mean module is effective
- Shared counters cannot be attributed to specific modules
- Aggregate counters cannot be used for module-level claims

---

## Protection and Security-Monitoring Modules

See [Protection & Monitoring Modules](Protection-and-Monitoring-Modules) for the canonical inventory and reading notes.

| Module | Protects or Monitors | Signal Source | Operation |
|---|---|---|---|
| [DDoS Protection](DDoS-Protection) | Network and transport-layer floods | nftables meters and counters | Kernel-enforced; daemon provides runtime management/telemetry where applicable |
| [BotGuard](BotGuard) | HTTP abuse and connection attacks | nftables HTTP signals | Go daemon with centralized enforcement |
| [BotScan](BotScan) | Malicious HTTP requests and exploit probes | Web access logs | Scheduled scanner + daemon consumer (centralized enforcement) |
| [Portscan Detection](Portscan-Detection) | Reconnaissance and connection scanning | Connection-pattern analysis | Classic (as of v1.237.0): `nftband` runs the shell detector every 60 s over a 5,000-line log window; Suricata path as configured; centralized enforcement |
| [Login Monitoring](Login-Monitoring) | Brute-force and authentication abuse | Journald, service logs, panel logs, web-auth logs, Suricata | Go daemon detection + centralized enforcement (legacy shell path in-tree, not deployed) |
| [Blacklist & Threat Feeds](Blacklist-and-Threat-Intelligence) | Known hostile addresses (incl. [GeoBan country blocking](GeoIP-Database-Guide#geoban-country-blocking)) | Manual entries and external intelligence feeds | Multiple producers with centrally synchronized enforcement |
| [Suricata IDS Integration](Suricata-IDS-Integration) | IDS-detected network threats | Suricata EVE JSON (external IDS) | External IDS producer + NFTBan processing |
| [RBL Monitoring](RBL-Monitoring) | Server-IP reputation and mail-delivery blocklisting risk | Public IPv4/IPv6 DNSBL checks | Scheduled and on-demand; observe-only; alerts and reports (no bans, no nftables writes) |
| [DNS Tunnel Suspicion](DNS-Tunnel-Suspicion) | Suspicious DNS behavior | DNS-query analysis | Advisory and non-blocking |

---

## Validator Scope and Limitations

The Go validator (`nftban validate`) is a point-in-time kernel snapshot tool.
It reads `nft -j list ruleset`, evaluates the 4-axis model, and emits findings.

**What the validator can prove:**
- Kernel objects exist (tables, chains, sets, counters)
- Counter values (enforcement evidence for DDoS)
- Set population (enforcement evidence for BotGuard, blacklist)
- Service state (daemon running or stopped)
- Config-kernel consistency (enabled vs present)

**What the validator cannot prove:**
- Portscan enforcement (no dedicated counter exists)
- LoginMon enforcement (journal events outside validator scope)
- Feed-vs-geoban attribution (shared counter)
- LoginMon-vs-operator-ban attribution (shared counter)
- BotGuard module registration in daemon (journal check not performed)
- GeoIP database freshness beyond file existence

**The core `nftban validate` binary does not observe journal, logs, or daemon
internals** — it is a kernel snapshot tool. This is a boundary of the validator,
not of NFTBan health overall: the broader health model incorporates bounded
runtime and source-visibility evidence (module health checks, BotScan
consumer-status, LoginMon source/heartbeat) where implemented — see
[Known Limitations](Known-Limitations-and-Validation-Scope). Absence of
*validator* evidence is not evidence of absence — a module may be actively
enforcing while the validator axis reports IDLE.

**Key consequence:** Some modules report IDLE due to validator scope, not lack
of activity. IDLE means "no validator-observable evidence," not "module inactive."

For the full per-module scope analysis, see [Known Limitations](Known-Limitations-and-Validation-Scope).

---

## Core Invariants

These rules hold at all times and are enforced by CI gates:

1. **Kernel is the only enforcement authority.** All packet decisions happen in
   nftables. Userspace cannot override a kernel verdict.

2. **CLI must never override validator truth (INV-CONS-001).** If the validator
   says DEGRADED, the CLI must say DEGRADED. No softening, no reinterpretation.

3. **Zero counters are neutral, not failure.** Counter = 0 proves nothing.
   It must never be interpreted as degradation or absence of attacks.

4. **Structure does not imply protection.** Chain exists does not mean module
   is effective. Set exists does not mean enforcement is happening.

5. **Shared counters cannot be used for attribution.** `input_blacklist_drop`
   proves blacklist-family enforcement but cannot attribute to feeds or geoban.
   `input_blacklist_manual_drop` cannot attribute to LoginMon or portscan.

6. **Config is intent, not truth.** ENABLED in config does not mean PRESENT in
   kernel. DISABLED in config does not mean MISSING from kernel (residual state
   is valid).

7. **Disabled + present = valid residual.** A module disabled in config but
   present in kernel is in a valid residual state, not a consistency failure.

---

## CI Enforcement

This specification is enforced by automated CI gates. Any gate violation
blocks the build.

| Gate category | What it enforces |
|---|---|
| Vocabulary | No banned terms in CLI output |
| Truth consistency | CLI output matches validator JSON |
| Schema integrity | Required kernel objects in codegen |
| Module contracts | Per-module structural and evidence rules |
| Evidence enforcement | No ENFORCING without counter/set proof |
| Config-kernel consistency | Mismatch detection works correctly |
| CLI contract | CLI respects trust level boundaries |

For the full gate specification, see CI_GATE_SPEC_v1.82.md.

---

## Project Information

| Property | Value |
|---|---|
| **Latest release** | [GitHub Releases](https://github.com/itcmsgr/nftban/releases/latest) · [CHANGELOG](https://github.com/itcmsgr/nftban/blob/main/CHANGELOG.md) |
| **License** | MPL-2.0 |
| **Repository** | [github.com/itcmsgr/nftban](https://github.com/itcmsgr/nftban) |
| **Architecture** | Go + Shell hybrid — counts in [Project Statistics](Project-Statistics) |
| **Platforms** | x86-64 packages for Enterprise Linux 9/10, Debian and Ubuntu. See [Supported Platforms](Supported-Platforms) for distributions and tested versions. |
| **Enforcement** | nftables kernel (`ip nftban` + `ip6 nftban`, 7 pipeline anchors per family) — see [NFT Schema & Validator Model](NFT-Schema-Validation) |
| **Daemon** | `nftband` (Go, runs as root) — writes to kernel sets, runs loginmon + BotGuard |
| **Validator** | `nftban validate` (Go) — read-only, frozen JSON schema |
| **CLI** | `nftban` (Shell) — command index in [CLI Commands Reference](CLI-Commands-Reference) |

---

## Quick Start

```bash
# Check system health (kernel-derived truth)
nftban health

# Check full validator output
nftban validate --json

# Enable modules
nftban ddos enable
nftban portscan enable
nftban botguard enable
nftban login enable
nftban geoban enable
```

---

## Documentation

### Getting Started

- [Installation Guide](Installation-Guide)
- [Supported Platforms](Supported-Platforms)
- [Web Panel Compatibility](Web-Panel-Compatibility)

### Architecture

- [Architecture Overview](Architecture-Overview)
- [Firewall Anchor Architecture](Firewall-Anchor-Architecture)
- [Health Model](Health-Model)
- [Glossary & Vocabulary](Glossary-and-Vocabulary)

### Modules

- [DDoS Protection](DDoS-Protection) | [BotGuard](BotGuard) | [Portscan](Portscan-Detection)
- [Login Monitoring](Login-Monitoring) | [Blacklist & Threat Intelligence](Blacklist-and-Threat-Intelligence)
- [GeoBan country blocking](GeoIP-Database-Guide#geoban-country-blocking) | [GeoIP country lookup](GeoIP-Database-Guide#ip-to-country-lookups) | [AbuseIPDB feed (v1.238.3, unreleased)](AbuseIPDB-Integration)
- [Suricata IDS](Suricata-IDS-Integration) | [DNS Tunnel Suspicion](DNS-Tunnel-Suspicion)

### Operator Reference

- [CLI Commands Reference](CLI-Commands-Reference)
- [Configuration Reference](Configuration-Reference)
- [Known Limitations](Known-Limitations-and-Validation-Scope)
- [Security Operations Guide](Security-Operations-Guide)

### Operations, Communications & Reporting

- [Maintenance & Scheduled Operations](Maintenance-and-Scheduled-Operations)
- [Logging, Rotation & Retention](Logging-Rotation-and-Retention)
- [Communications & Notifications](Communications-and-Notifications)
- [Notification & Report Templates](Notification-and-Report-Templates)
- [Audit Reports & Compliance](Audit-Reports-and-Compliance)

### Verification

- [Binary Verification (SLSA)](Binary-Verification-SLSA)
- [Security Architecture](Security-Architecture)
- [Project Statistics](Project-Statistics)

### Legal

- [License & Commercial Use](License-and-Commercial-Use)
- [Trademark & Branding](Trademark-and-Branding)

---

## How to Verify NFTBan Is Working

```bash
# 1. System health (kernel-derived truth)
nftban validate --json | jq '.status'
# "protected" / "idle" / "degraded" / "down"

# 2. Kernel structure exists
nft list tables
# Must show: "table ip nftban" and "table ip6 nftban"

# 3. Pipeline anchors intact
nft list chain ip nftban input | grep ANCHOR
# Must show 7 anchors: HYGIENE → TRUSTED → BAN → ESTABLISHED → DETECT → SERVICE → FINAL

# 4. Module enforcement evidence
nft list counter ip nftban input_syn_rate_exceeded
# Counter > 0 = DDoS ENFORCING. Counter = 0 = NEUTRAL.

# 5. CLI agrees with validator (INV-CONS-001)
nftban health
# Must show same status as validator
```

---

## License

Mozilla Public License 2.0 (MPL-2.0)
Copyright 2024-2026 NFTBAN Project
