# API Handlers Map

> **Archived.** This page describes an earlier NFTBan design and is kept for reference only; it is not maintained and may not match the current release. There is no current wiki guide for this topic; developer material lives in the repository (`docs/`, `CONTRIBUTING.md`).

Documentation of NFTBan REST API endpoints, routing, and security middleware.

## Table of Contents

- [Overview](#overview)
- [Handler Routing Diagram](#handler-routing-diagram)
- [Endpoint Reference](#endpoint-reference)
- [Security Middleware Flow](#security-middleware-flow)
- [Authentication](#authentication)
- [Response Formats](#response-formats)

---

## Overview

NFTBan exposes two API surfaces:

| API | Base Path | Purpose | Authentication |
|-----|-----------|---------|----------------|
| **REST API** | `/api/v1/` | Programmatic access | JWT Token |
| **GOTH UI API** | `/ui/` | Web dashboard backend | Session Cookie |

**Server:** `nftban-ui` (Go binary)
**Default Port:** 3940/tcp (HTTPS)

---

## Handler Routing Diagram

```mermaid
flowchart TD
    subgraph "Entry Point"
        REQ["HTTPS Request on port 3940"]
    end

    subgraph "Middleware Stack"
        M1[Logger Middleware]
        M2[Recovery Middleware]
        M3[CORS Middleware]
        M4[Security Headers]
        M5[Rate Limiter]
    end

    subgraph "Authentication"
        AUTH1{Path requires auth?}
        AUTH2[JWT Validation]
        AUTH3[Session Validation]
    end

    subgraph "API Router"
        API_AUTH["Auth Endpoints"]
        API_BANS["Ban Endpoints"]
        API_STATUS["Status Endpoints"]
        API_CONFIG["Config Endpoints"]
        API_LOGS["Log Endpoints"]
        API_FEEDS["Feed Endpoints"]
        API_STATS["Stats Endpoints"]
    end

    subgraph "UI Router (/ui)"
        UI_PAGES[Page Handlers]
        UI_API[UI API Handlers]
        UI_SSE[SSE Endpoints]
        UI_STATIC[Static Assets]
    end

    REQ --> M1
    M1 --> M2
    M2 --> M3
    M3 --> M4
    M4 --> M5
    M5 --> AUTH1

    AUTH1 -->|No| UI_STATIC
    AUTH1 -->|API| AUTH2
    AUTH1 -->|UI| AUTH3

    AUTH2 -->|Valid| API_AUTH
    AUTH2 -->|Valid| API_BANS
    AUTH2 -->|Valid| API_STATUS
    AUTH2 -->|Valid| API_CONFIG
    AUTH2 -->|Valid| API_LOGS
    AUTH2 -->|Valid| API_FEEDS
    AUTH2 -->|Valid| API_STATS

    AUTH3 -->|Valid| UI_PAGES
    AUTH3 -->|Valid| UI_API
    AUTH3 -->|Valid| UI_SSE

    style REQ fill:#4fc3f7
    style AUTH2 fill:#ffb74d
    style AUTH3 fill:#ffb74d
```

---

## Endpoint Reference

### Authentication Endpoints

| Method | Path | Handler | Description |
|--------|------|---------|-------------|
| POST | `/api/v1/login` | `SessionLoginHandler` | Authenticate and get JWT |
| POST | `/api/v1/logout` | `LogoutHandler` | Invalidate session |
| GET | `/api/v1/auth/status` | `AuthStatusHandler` | Check auth status |

### Ban Management

| Method | Path | Handler | Description |
|--------|------|---------|-------------|
| POST | `/api/v1/ban` | `BanHandler` | Ban an IP address |
| POST | `/api/v1/unban` | `UnbanHandler` | Unban an IP address |
| GET | `/api/v1/bans` | `BansListHandler` | List active bans |
| POST | `/api/v1/bans/check` | `BanCheckHandler` | Check if IP is banned |

### Status and Health

| Method | Path | Handler | Description |
|--------|------|---------|-------------|
| GET | `/api/v1/status` | `StatusHandler` | System status overview |
| GET | `/api/v1/health` | `HealthHandler` | Health check status |
| GET | `/api/v1/stats` | `StatsHandler` | Ban statistics |
| GET | `/api/v1/stats/bans` | `StatsBansHandler` | Detailed ban stats |
| GET | `/api/v1/stats/trend` | `StatsTrendHandler` | Historical trend data |

### Configuration

| Method | Path | Handler | Description |
|--------|------|---------|-------------|
| GET | `/api/v1/config/{module}` | `ConfigGetHandler` | Get module config |
| POST | `/api/v1/config/{module}` | `ConfigSetHandler` | Set config value |
| POST | `/api/v1/config/{module}/reset` | `ConfigResetHandler` | Reset to defaults |

### Logs

| Method | Path | Handler | Description |
|--------|------|---------|-------------|
| GET | `/api/v1/logs` | `LogsHandler` | View main log |
| GET | `/api/v1/logs/audit` | `AuditLogsHandler` | View audit log |
| GET | `/api/v1/logs/files` | `LogFilesHandler` | List available logs |
| GET | `/api/v1/logs/file/{name}` | `LogFileHandler` | View specific log |

### Feeds Management

| Method | Path | Handler | Description |
|--------|------|---------|-------------|
| GET | `/api/v1/feeds` | `FeedsListHandler` | List threat feeds |
| POST | `/api/v1/feeds/update` | `FeedsUpdateHandler` | Update feeds |
| POST | `/api/v1/feeds/enable` | `FeedEnableHandler` | Enable a feed |
| POST | `/api/v1/feeds/disable` | `FeedDisableHandler` | Disable a feed |

### System Actions

| Method | Path | Handler | Description |
|--------|------|---------|-------------|
| POST | `/api/v1/reload` | `ReloadHandler` | Reload configuration |
| POST | `/api/v1/flush` | `FlushHandler` | Flush temporary bans |
| POST | `/api/v1/service/{name}/restart` | `ServiceRestartHandler` | Restart service |

---

## Security Middleware Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Logger
    participant R as Recovery
    participant S as Security Headers
    participant A as Auth Middleware
    participant H as Handler

    C->>L: Request
    Note over L: Log request details

    L->>R: Forward
    Note over R: Wrap with panic recovery

    R->>S: Forward
    Note over S: Add security headers

    S->>A: Forward
    Note over A: Validate JWT/Session

    alt Invalid Token
        A-->>C: 401 Unauthorized
    else Valid Token
        A->>H: Forward with user context
        H-->>C: Response
    end
```

### Security Headers Applied

| Header | Value | Purpose |
|--------|-------|---------|
| `X-Content-Type-Options` | `nosniff` | Prevent MIME sniffing |
| `X-Frame-Options` | `DENY` | Prevent clickjacking |
| `Content-Security-Policy` | `frame-ancestors 'none'` | Additional frame protection |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Limit referrer leakage |
| `X-XSS-Protection` | `1; mode=block` | Legacy XSS filter |

---

## Authentication

### JWT Token Flow

```mermaid
sequenceDiagram
    participant U as User
    participant UI as nftban-ui
    participant AUTH as nftban-ui-auth
    participant PAM as PAM

    U->>UI: POST login with credentials
    UI->>AUTH: Unix socket auth request
    AUTH->>PAM: pam_authenticate()

    alt PAM Success
        PAM-->>AUTH: Authenticated
        AUTH-->>UI: Success + groups
        UI->>UI: Generate JWT
        UI-->>U: 200 OK with token
    else PAM Failure
        PAM-->>AUTH: Failed
        AUTH-->>UI: Error
        UI-->>U: 401 Unauthorized
    end
```

### Token Structure

```json
{
  "header": {
    "alg": "HS256",
    "typ": "JWT"
  },
  "payload": {
    "sub": "admin",
    "iat": 1707235200,
    "exp": 1707238800,
    "groups": ["nftban", "wheel"]
  }
}
```

### Session Cookie (GOTH UI)

| Cookie | Value | Attributes |
|--------|-------|------------|
| `nftban_session` | Session ID | `HttpOnly; Secure; SameSite=Strict` |
| `nftban_csrf` | CSRF Token | `Secure; SameSite=Strict` |

---

## Response Formats

### Success Response

```json
{
  "success": true,
  "data": {
    "ip": "192.0.2.1",
    "action": "banned",
    "reason": "Manual ban",
    "timestamp": "2026-02-06T14:30:00Z"
  }
}
```

### Error Response

```json
{
  "error": "Invalid IP address format",
  "code": "INVALID_IP",
  "details": {
    "field": "ip",
    "value": "not-an-ip"
  }
}
```

### Paginated Response

```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 50,
    "total": 1250,
    "pages": 25
  }
}
```

---

## Handler Files

| File | Package | Handlers |
|------|---------|----------|
| `pkg/api/handlers_auth.go` | api | Login, Logout, Auth status |
| `pkg/api/handlers_bans.go` | api | Ban, Unban, Check, List |
| `pkg/api/handlers_config.go` | api | Config get/set/reset |
| `pkg/api/handlers_logs.go` | api | Log viewing |
| `pkg/api/handlers_stats.go` | api | Statistics endpoints |
| `pkg/api/handlers_feeds.go` | api | Feed management |
| `pkg/api/handlers_system.go` | api | Reload, Flush, Services |
| `cmd/nftban-ui/handlers/goth.go` | handlers | GOTH UI handlers |
| `cmd/nftban-ui/handlers/sse_handlers.go` | handlers | SSE endpoints |
| `cmd/nftban-ui/handlers/settings_handlers.go` | handlers | Settings forms |

---

## Rate Limiting (Recommended)

Suggested rate limits for security:

| Endpoint | Limit | Window | Notes |
|----------|-------|--------|-------|
| `/api/v1/login` | 5 requests | 1 minute | Brute force protection |
| `/api/v1/ban` | 100 requests | 1 minute | Prevent ban floods |
| `/api/v1/config/*` | 20 requests | 1 minute | Limit config changes |
| `/ui/sse/*` | 3 connections | per user | Resource protection |

---

*Documentation based on NFTBan v1.18.0 API implementation. See source code for complete handler details.*
