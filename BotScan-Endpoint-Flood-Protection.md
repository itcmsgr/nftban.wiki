# BotScan: Endpoint-Flood Protection (XML-RPC / wp-login)

> **Scope:** As of **v1.190.1**. BotScan is the owner of this event class. This page
> describes the endpoint-flood detector only; it is not a full BotScan reference.

## What it covers

A flood of HTTP requests to a sensitive endpoint — most commonly `POST /xmlrpc.php`
or `POST /wp-login.php` — is a volume signal, not a credential-failure signal. The
server frequently answers these with `200 OK` (the request is well-formed; the
*payload* is the attack), so a detector that keys on error status alone never sees
them.

The endpoint-flood detector counts requests to a watched endpoint **regardless of
response status** and bans a source IP that exceeds a volume threshold within a time
window.

## Ownership boundary

This event class has one owner. The boundary is deliberate:

| Layer | Owns | Does **not** own |
|-------|------|------------------|
| **BotScan** | Endpoint-volume web abuse — POST floods to watched endpoints, status-independent | — |
| **BotGuard** | L3/L4 HTTP burst and concurrency | L7 request semantics; a low-and-slow POST flood under the burst rate is invisible to it |
| **Login Monitoring** | Credential-failure events parsed from auth logs | The `200`-body result of an XML-RPC call — it cannot infer auth outcome from an access-log line |

A request that floods `xmlrpc.php` with `200` responses is therefore handled by
BotScan, not by BotGuard (wrong layer) or Login Monitoring (wrong signal).

## How it works

- The detector keys on **(source IP, endpoint)** and counts requests **per window**.
- It is **method-aware** (default `POST`) and **status-independent** — a `200` counts
  the same as a `403` or `500`.
- It is **volume-based**: a ban requires crossing the threshold within the window. A
  single request to a watched URL never bans, so legitimate XML-RPC traffic
  (Jetpack, pingbacks, mobile apps) below the threshold is not affected.
- Input is the web access log, read by the BotScan collector into the spool and
  classified by the scanner — the same path BotScan already uses for its 404-flood
  and URL-pattern detection. The endpoint-flood counter runs in the same fork-free
  per-line pass, so it adds no per-line process overhead.
- Enforcement reuses BotScan's existing ban path: the scanner emits a batch signal
  that the daemon applies to the nftables ban set. Both IPv4 and IPv6 sources are
  handled. **No new nftables rules or schema fields are introduced** — the ruleset is
  unchanged; only a new detection source feeds the existing enforcement.

## Configuration

The detector is enabled by default. All knobs are read from `main.conf` (override in
`main.conf.local`):

| Setting | Default | Meaning |
|---------|---------|---------|
| `BOTSCAN_ENDPOINT_FLOOD_ENABLED` | `true` | Master switch for the detector. |
| `BOTSCAN_ENDPOINT_FLOOD_METHOD` | `POST` | HTTP method counted. |
| `BOTSCAN_ENDPOINT_FLOOD_THRESHOLD` | `30` | Requests per window, per IP, per endpoint, before a ban. |
| `BOTSCAN_ENDPOINT_FLOOD_WINDOW` | `60` | Window length, in seconds. |
| `BOTSCAN_ENDPOINT_FLOOD_BAN` | `3600` | Ban duration, in seconds. |
| `BOTSCAN_ENDPOINT_FLOOD_ENDPOINTS` | `xmlrpc.php wp-login.php` | Space-separated list of watched endpoints. |

The default threshold (30 POSTs in 60s to a single endpoint from one IP) is set well
above normal Jetpack/pingback traffic. Tune `THRESHOLD`/`WINDOW` for a site with
heavy legitimate XML-RPC use.

## Requirements

- **BotScan must be enabled.** The detector is part of BotScan; if BotScan is off,
  there is no endpoint-flood protection.
- **The web access log must be readable** by the BotScan collector. When no web log
  is present or readable, BotScan reports `WARN_NO_LOGS` / `NO_LOGS` in health rather
  than appearing healthy with no input.

## What it does not do

- It is **not** a blanket URL-pattern ban on `xmlrpc.php`. A single request never bans;
  only sustained volume does.
- It does **not** detect a low-and-slow L7 flood that stays under both this volume
  threshold and the BotGuard burst rate. That gap is acknowledged, not hidden.
- It does **not** change Login Monitoring's ownership of credential-failure events. A
  brute-force run that produces *failed logins* is still scored by Login Monitoring;
  the endpoint-flood detector adds a distinct *volume* signal on top.

## Verifying enforcement

A ban is proven by the kernel, not by a log line. After a flood is detected:

- BotScan records the decision in its log with an `endpoint_flood` reason string
  (method and endpoint included).
- The source IP appears in the active nftables ban set — confirm with `nftban status`
  for the IP, or by inspecting the live set with `nft list set …`. A subsequent
  request from that IP is dropped.

When the ban duration elapses, the entry is removed on the normal expiry path.
