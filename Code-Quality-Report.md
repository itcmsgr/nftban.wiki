# Code Quality Report

Analysis of code quality issues including duplicate code, dead code, complexity hotspots, and quick wins.

## Table of Contents

- [Executive Summary](#executive-summary)
- [Duplicate Code Clusters](#duplicate-code-clusters)
- [Dead Code Summary](#dead-code-summary)
- [Complexity Hotspots](#complexity-hotspots)
- [Quick Wins](#quick-wins)
- [Recommendations](#recommendations)

---

## Executive Summary

| Metric | Value |
|--------|-------|
| Duplicate code clusters | 7 |
| Confirmed dead functions | 19 |
| Suspected dead functions | 9 |
| Estimated dead code lines | ~400 |
| Top complex function lines | ~100 |
| Maximum nesting depth | 6 levels |
| Quick wins identified | 15 |

---

## Duplicate Code Clusters

Seven significant duplicate code clusters were identified, primarily in API and UI handlers.

```mermaid
pie title Duplicate Code Distribution
    "JSON Request Decoding" : 34
    "Allowed Modules Whitelist" : 3
    "JSON Output Extraction" : 3
    "Comment Line Stripping" : 2
    "Map Value Accessors" : 5
    "Settings Args Builder" : 4
    "IP Validation Pattern" : 5
```

### Cluster A: JSON Request Decoding (34 instances)

Identical error handling for JSON body decoding repeated across 34 handlers.

**Pattern:**
```go
if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
    respondJSON(w, http.StatusBadRequest, ErrorResponse{Error: "Invalid request"})
    return
}
```

**Locations:** `pkg/api/handlers_*.go`

**Recommendation:** Create `DecodeJSONBody()` helper in `pkg/api/helpers.go`

---

### Cluster B: Allowed Modules Whitelist (3 instances)

Same module validation map defined 3 times in the same file.

**File:** `/home/gituser/github/nftban/pkg/api/handlers_config.go`
**Lines:** 170-177, 223-230, 274-281

**Recommendation:** Move to package-level `configAllowedModules` variable

---

### Cluster C: JSON Output Extraction (3 instances)

Multiple implementations of extracting JSON from CLI output.

**Locations:**
- `handlers_dashboard.go:104-114` (simple implementation)
- `handlers_config.go:194-204` (simple implementation)
- `settings_handlers.go:537-565` (robust with bracket depth tracking)

**Recommendation:** Use `settings_handlers.go` implementation as shared helper

---

## Dead Code Summary

### Confirmed Dead Code (Safe to Remove)

| File | Function | Lines | Evidence |
|------|----------|-------|----------|
| `pkg/api/handlers_geo.go:113` | `GrafanaStatusHandler` | ~30 | Never registered in router |
| `pkg/api/handlers.go:226` | `StartStatsUpdater()` | ~20 | Never called |
| `pkg/api/handlers_auth.go:52` | `LoginHandler()` | ~40 | Superseded by SessionLoginHandler |
| `pkg/api/ddos_handlers.go:111` | `DDoSControlHandler` | ~50 | Never registered |
| `pkg/api/response.go:112-175` | 6 response helpers | ~60 | Never called |
| `pkg/util/format.go:47` | `FormatPercent()` | ~10 | Never called |
| `settings_handlers.go:647-701` | 3 settings handlers | ~55 | Not registered in router |
| `sse_handlers.go:274` | `HandleSSEDashboardWithContext()` | ~30 | Never called |
| `pkg/feeds/parser.go:132-332` | 4 parser functions | ~100 | Never integrated |

### Suspected Dead Code (Needs Verification)

| Function | File | Verification Command |
|----------|------|---------------------|
| `JSONUnauthorized()` | response.go | `grep -rn 'JSONUnauthorized\(' .` |
| `JSONForbidden()` | response.go | `grep -rn 'JSONForbidden\(' .` |
| `util.IsDir()` | file.go | `grep -rn 'util\.IsDir\(' .` |
| `util.IsFile()` | file.go | `grep -rn 'util\.IsFile\(' .` |
| `ExtractJSONArray()` | json.go | `grep -rn 'ExtractJSONArray\(' .` |
| `feeds.Merge()` | feeds.go | `grep -rn 'feeds\.Merge\(' .` |

---

## Complexity Hotspots

### Top 5 Most Complex Functions

```mermaid
bar chart horizontal
    title Function Complexity (Lines of Code)
    x-axis [0, 20, 40, 60, 80, 100]
    "goth.go:getSecurity()" : 100
    "metrics_handlers.go:getMetricsData()" : 100
    "goth.go:getResources()" : 100
    "handlers_stats.go:StatsBansHandler()" : 80
    "processor.go:handleEvent()" : 92
```

### Complexity Details

| Rank | Function | Lines | Nesting | Issues | Priority |
|------|----------|-------|---------|--------|----------|
| 1 | `getSecurity()` | ~100 | 6 | Multiple fallbacks, deep JSON parsing | HIGH |
| 2 | `getMetricsData()` | ~100 | 4 | Mixes 8+ data fetchers, cache handling | HIGH |
| 3 | `getResources()` | ~100 | 5 | CLI execution, /proc parsing, fallbacks | HIGH |
| 4 | `StatsBansHandler()` | ~80 | 5 | JSON comment stripping, nested parsing | MEDIUM |
| 5 | `handleEvent()` | ~92 | 5 | Ban decision + escalation mixed | MEDIUM |

### Refactoring Strategy

```mermaid
flowchart LR
    subgraph "Current: getSecurity()"
        A[100 lines<br/>6 nesting levels]
    end

    subgraph "Refactored"
        B[getSecurityFromSharedState<br/>~30 lines]
        C[getSecurityFromStatsCLI<br/>~30 lines]
        D[getSecurityFromStatusCLI<br/>~30 lines]
        E[enrichWithNetworkStats<br/>~15 lines]
        F[getSecurity main<br/>~20 lines]
    end

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F

    F --> B
    F --> C
    F --> D
    B --> E
    C --> E
    D --> E
```

---

## Quick Wins

Low-effort, high-impact improvements ranked by priority.

| Priority | File | Issue | Effort | Impact |
|----------|------|-------|--------|--------|
| 1 | metrics_handlers.go:1100 | Manual bubble sort O(n^2) | 15 min | Medium |
| 2 | metrics_handlers.go:1220 | Manual bubble sort for ports | 15 min | Medium |
| 3 | metrics_handlers.go:1241 | Utility functions not shared | 1 hour | High |
| 4 | settings_handlers.go:352 | Closure redefined per call | 15 min | Low |
| 5 | settings_handlers.go:482 | validLevels map recreated | 10 min | Low |
| 6 | goth.go:2132 | Duplicate IP validation | 30 min | Medium |
| 7 | sse_handlers.go:239 | Slice not pre-allocated | 10 min | Low |
| 8 | goth.go:52-56 | Network stats not thread-safe | 30 min | Medium |
| 9 | config.go:167 | JWT secret placeholder | 1 hour | High |
| 10 | handlers_bans.go:59 | Success check via emoji string | 30 min | Medium |

### Example Fix: Replace Bubble Sort

**Before:**
```go
// Sort by blocked descending (simple bubble sort for small dataset)
for i := 0; i < len(traffic); i++ {
    for j := i + 1; j < len(traffic); j++ {
        if traffic[j].Blocked > traffic[i].Blocked {
            traffic[i], traffic[j] = traffic[j], traffic[i]
        }
    }
}
```

**After:**
```go
// Sort by blocked descending
sort.Slice(traffic, func(i, j int) bool {
    return traffic[i].Blocked > traffic[j].Blocked
})
```

---

## Recommendations

### Phase 1: Quick Wins (1 day)

1. Replace bubble sorts with `sort.Slice()` (30 min)
2. Move `validLevels` to package-level constant (10 min)
3. Pre-allocate slices in SSE handler (10 min)
4. Deduplicate `isValidIP` function (30 min)
5. Centralize allowed modules map (15 min)

### Phase 2: Helper Extraction (1 day)

1. Create `DecodeJSONBody()` helper (2 hours)
2. Extract `ExtractJSON()` to pkg/util (1 hour)
3. Move map value accessors to shared package (1 hour)
4. Extract `StripCommentLines()` helper (30 min)

### Phase 3: Dead Code Removal (1 day)

1. Remove unused response helpers (30 min)
2. Remove unused util functions (15 min)
3. Remove unused feed parser functions (30 min)
4. Remove unregistered handlers (1 hour)

### Phase 4: Complexity Reduction (2 days)

1. Refactor `getSecurity()` (3 hours)
2. Refactor `getMetricsData()` (3 hours)
3. Refactor `getResources()` (3 hours)
4. Extract bulk operation logic (1 hour)

---

## Metrics Targets

| Metric | Current | Target | Timeline |
|--------|---------|--------|----------|
| Max function length | ~100 lines | ~30 lines | Q1 2026 |
| Max nesting depth | 6 | 3 | Q1 2026 |
| Duplicate code blocks | ~15 | ~2 | Q1 2026 |
| Dead code lines | ~400 | 0 | Q1 2026 |
| Test coverage | ~8% | 50%+ | Q2 2026 |

---

*Analysis based on static code review of NFTBan v1.9.3. See [Implementation Roadmap](Implementation-Roadmap.md) for detailed action items.*
