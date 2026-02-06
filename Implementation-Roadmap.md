# Implementation Roadmap

Phased remediation plan for NFTBan security and code quality issues identified in the February 2026 audit.

## Table of Contents

- [Overview](#overview)
- [Phase Diagram](#phase-diagram)
- [Priority Matrix](#priority-matrix)
- [Phase Details](#phase-details)
- [Tracking Table](#tracking-table)
- [Risk Mitigation](#risk-mitigation)
- [Success Criteria](#success-criteria)

---

## Overview

### Timeline Summary

| Phase | Focus | Duration | Person-Days | Priority |
|-------|-------|----------|-------------|----------|
| Phase 1 | Critical Security Fixes | Week 1 | 5 | P0 |
| Phase 2 | High Priority Fixes | Week 2 | 4 | P1 |
| Phase 3 | Quick Wins | Week 3 | 3 | P2 |
| Phase 4 | Code Cleanup | Week 4 | 4 | P3 |
| Phase 5 | Testing & Validation | Week 5 | 3 | P1 |
| **Total** | | **5 Weeks** | **19** | |

### Issue Breakdown

| Category | Critical | High | Medium | Low | Info | Total |
|----------|----------|------|--------|-----|------|-------|
| Go Security | 1 | 2 | 4 | 2 | 1 | 10 |
| Bash/DevOps | 0 | 0 | 1 | 5 | 2 | 8 |
| Quick Wins | 0 | 1 | 2 | 12 | 0 | 15 |
| Duplicate Code | 0 | 0 | 3 | 4 | 0 | 7 |
| Dead Code | 0 | 0 | 0 | 19 | 9 | 28 |
| Complexity | 0 | 3 | 4 | 3 | 0 | 10 |
| **Total** | **1** | **6** | **14** | **45** | **12** | **78** |

---

## Phase Diagram

```mermaid
gantt
    title NFTBan Remediation Timeline
    dateFormat  YYYY-MM-DD
    section Phase 1
    Command Injection (Logs)     :crit, p1a, 2026-02-10, 1d
    Command Injection (Settings) :crit, p1b, 2026-02-10, 1d
    JWT Secret Hardening         :crit, p1c, 2026-02-11, 1d
    pprof Disable               :crit, p1d, 2026-02-11, 1d
    HTTP Timeouts               :crit, p1e, 2026-02-12, 1d
    Path Traversal Fix          :p1f, 2026-02-12, 1d
    CSRF Timing Fix             :p1g, 2026-02-13, 1d

    section Phase 2
    Thread Safety               :p2a, 2026-02-17, 1d
    TLS Verification            :p2b, 2026-02-17, 1d
    Security Headers            :p2c, 2026-02-18, 1d
    Rate Limiting               :p2d, 2026-02-18, 2d
    Body Size Limits            :p2e, 2026-02-20, 1d

    section Phase 3
    Replace Bubble Sorts        :p3a, 2026-02-24, 1d
    Centralize Constants        :p3b, 2026-02-24, 1d
    JSON Decoder Helper         :p3c, 2026-02-25, 1d
    CLI Output Cleaner          :p3d, 2026-02-25, 1d
    Map Value Accessors         :p3e, 2026-02-26, 1d

    section Phase 4
    Dead Code Removal           :p4a, 2026-03-03, 2d
    Complexity Refactoring      :p4b, 2026-03-05, 3d

    section Phase 5
    Unit Tests                  :p5a, 2026-03-10, 2d
    Integration Tests           :p5b, 2026-03-12, 1d
    Regression Tests            :p5c, 2026-03-13, 1d
```

---

## Priority Matrix

```mermaid
flowchart TD
    subgraph P0["P0: Critical (Week 1)"]
        A1[Command Injection<br/>handlers_logs.go]
        A2[Settings Injection<br/>settings_handlers.go]
        A3[JWT Secret<br/>config.go]
        A4[pprof Disable<br/>main.go]
        A5[HTTP Timeouts<br/>main.go]
    end

    subgraph P1["P1: High (Week 2)"]
        B1[TLS Verification<br/>Multiple files]
        B2[CSRF Timing<br/>store.go]
        B3[SSE Limits<br/>sse_handlers.go]
        B4[Security Headers<br/>middleware.go]
        B5[Rate Limiting<br/>New file]
    end

    subgraph P2["P2: Medium (Week 3-4)"]
        C1[Quick Wins<br/>15 items]
        C2[Duplicate Code<br/>7 clusters]
        C3[Dead Code<br/>~400 lines]
    end

    subgraph P3["P3: Low (Backlog)"]
        D1[Complexity<br/>5 functions]
        D2[Test Coverage<br/>8% → 50%]
    end

    A1 --> B1
    A2 --> C1
    A3 --> B5
    A5 --> B4
    B1 --> C2
    B4 --> C3
    C1 --> D1
    C3 --> D2

    style P0 fill:#ff6b6b,color:#fff
    style P1 fill:#ffa94d,color:#000
    style P2 fill:#69db7c,color:#000
    style P3 fill:#74c0fc,color:#000
```

---

## Phase Details

### Phase 1: Critical Security Fixes (Week 1)

| ID | Issue | File | Lines | Effort | Owner | Status |
|----|-------|------|-------|--------|-------|--------|
| 1.1 | Command Injection in Log Search | handlers_logs.go | 87, 195 | 4h | - | Open |
| 1.2 | Weak Default JWT Secret | config.go | 66-67, 171 | 2h | - | Open |
| 1.3 | Settings Form Injection | settings_handlers.go | 146-158 | 3h | - | Open |
| 1.4 | Path Traversal Bypass | handlers_logs.go | 256-258 | 2h | - | Open |
| 1.5 | CSRF Timing Attack | store.go | 73-74 | 1h | - | Open |
| 1.6 | Service Restart Validation | goth.go | 407-431 | 1.5h | - | Open |
| 1.7 | SSE Resource Exhaustion | sse_handlers.go | 104-164 | 3h | - | Open |

**Phase 1 Total: 16.5 hours (~2 person-days)**

---

### Phase 2: High Priority Fixes (Week 2)

| ID | Issue | File | Effort | Owner | Status |
|----|-------|------|--------|-------|--------|
| 2.1 | Thread Safety for Network Stats | goth.go:52-56 | 1h | - | Open |
| 2.2 | Hardcoded GID | handlers_config.go:149 | 1h | - | Open |
| 2.3 | Bash eval Improvements | health_check.sh, nftban_mail.sh | 2h | - | Open |
| 2.4 | Security Headers | middleware.go (new) | 1h | - | Open |
| 2.5 | Rate Limiting for Auth | ratelimit.go (new) | 3h | - | Open |
| 2.6 | Request Body Size Limits | main.go | 1h | - | Open |

**Phase 2 Total: 9 hours (~1 person-day)**

---

### Phase 3: Quick Wins (Week 3)

| ID | Issue | File | Effort | Owner | Status |
|----|-------|------|--------|-------|--------|
| 3.1 | Replace Bubble Sort | metrics_handlers.go:1100 | 30m | - | Open |
| 3.2 | Move validLevels Map | settings_handlers.go:482 | 15m | - | Open |
| 3.3 | Pre-allocate Slices | sse_handlers.go:239 | 15m | - | Open |
| 3.4 | Deduplicate isValidIP | goth.go:2132 | 30m | - | Open |
| 3.5 | Centralize Allowed Modules | handlers_config.go | 15m | - | Open |
| 3.6 | Create JSON Decoder Helper | helpers.go | 2h | - | Open |
| 3.7 | Extract JSON/CLI Cleaner | pkg/util/cli.go (new) | 2h | - | Open |
| 3.8 | Extract Map Value Accessors | pkg/util/json_helpers.go (new) | 1h | - | Open |

**Phase 3 Total: 6.75 hours (~1 person-day)**

---

### Phase 4: Code Cleanup (Week 4)

| ID | Issue | Scope | Effort | Owner | Status |
|----|-------|-------|--------|-------|--------|
| 4.1 | Dead Code - Response Helpers | response.go | 30m | - | Open |
| 4.2 | Dead Code - Util Functions | format.go | 10m | - | Open |
| 4.3 | Dead Code - Feed Parsers | parser.go | 30m | - | Open |
| 4.4 | Dead Code - Unregistered Handlers | Multiple | 1h | - | Open |
| 4.5 | Refactor getSecurity() | goth.go | 3h | - | Open |
| 4.6 | Refactor getMetricsData() | metrics_handlers.go | 3h | - | Open |
| 4.7 | Refactor getResources() | goth.go | 3h | - | Open |
| 4.8 | Extract Bulk Operation Logic | goth.go | 1h | - | Open |

**Phase 4 Total: 14 hours (~2 person-days)**

---

### Phase 5: Testing & Validation (Week 5)

| ID | Focus | Tests | Effort | Owner | Status |
|----|-------|-------|--------|-------|--------|
| 5.1 | Security Unit Tests | 9 test functions | 4h | - | Open |
| 5.2 | Refactoring Unit Tests | 8 test functions | 3h | - | Open |
| 5.3 | Integration Tests | Race detection, SSE load | 2h | - | Open |
| 5.4 | Regression Testing | API smoke tests | 2h | - | Open |

**Phase 5 Total: 11 hours (~1.5 person-days)**

---

## Tracking Table

| Phase | Total Issues | Completed | In Progress | Blocked | Status |
|-------|--------------|-----------|-------------|---------|--------|
| Phase 1 | 7 | 0 | 0 | 0 | Not Started |
| Phase 2 | 6 | 0 | 0 | 0 | Not Started |
| Phase 3 | 8 | 0 | 0 | 0 | Not Started |
| Phase 4 | 8 | 0 | 0 | 0 | Not Started |
| Phase 5 | 4 | 0 | 0 | 0 | Not Started |

---

## Risk Mitigation

### Potential Risks

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Security fix introduces regression | Medium | High | Add tests before fixing; staged rollout |
| Dead code removal breaks external consumers | Low | Medium | Check external API usage first |
| Refactoring introduces subtle bugs | Medium | Medium | Add tests before refactoring |
| Timeline slippage | Medium | Low | Prioritize critical/high issues first |

### Rollback Plan

1. **Git Tags:** Create tag before each phase: `git tag pre-phase-1-security`
2. **Feature Flags:** For JWT strict mode: `NFTBAN_JWT_STRICT_MODE=true`
3. **Staged Rollout:** Deploy to staging first, monitor 48 hours
4. **Backup:** Document current behavior before changes

### Feature Flags

| Flag | Purpose | Default |
|------|---------|---------|
| `NFTBAN_JWT_STRICT_MODE` | Require explicit JWT secret | false |
| `NFTBAN_SSE_RATE_LIMIT` | Enable SSE connection limits | true |
| `NFTBAN_AUTH_RATE_LIMIT` | Enable login rate limiting | true |

---

## Success Criteria

### Phase 1 Complete When:

- [ ] All CRITICAL and HIGH security issues resolved
- [ ] No command injection possible via search/settings
- [ ] JWT secret required at startup (or warning logged)
- [ ] Path traversal blocked with URL encoding
- [ ] SSE connections limited

### Phase 2 Complete When:

- [ ] Thread safety verified with race detector
- [ ] Security headers present on all responses
- [ ] Rate limiting active on auth endpoints
- [ ] Request body size limited

### Phase 3 Complete When:

- [ ] All quick wins implemented
- [ ] No bubble sort in codebase
- [ ] Shared helpers created and used
- [ ] Code duplication reduced by ~200 lines

### Phase 4 Complete When:

- [ ] ~400 lines of dead code removed
- [ ] Complex functions refactored (max 30 lines each)
- [ ] Max nesting depth reduced to 3
- [ ] All refactored code has tests

### Phase 5 Complete When:

- [ ] 100% of new security code has tests
- [ ] Race detector passes
- [ ] No regressions in API responses
- [ ] Test coverage increased by 10%+

---

## Quick Reference Commands

```bash
# Run all tests
go test ./...

# Run with race detector
go run -race ./cmd/nftban-ui/...

# Check for unused code
staticcheck ./...

# Run ShellCheck
find cli/ -name "*.sh" -exec shellcheck {} \;

# Generate coverage report
go test -coverprofile=coverage.out ./...
go tool cover -html=coverage.out
```

---

*Roadmap generated 2026-02-06. Review progress weekly and adjust priorities as needed.*
