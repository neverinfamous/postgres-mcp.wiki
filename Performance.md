# Performance

postgres-mcp includes a **93+ scenario benchmark suite** across 10 domains, powered by [Vitest Bench](https://vitest.dev/guide/features.html#benchmarking).

## Running Benchmarks

```bash
npm run bench           # Standard run
npm run bench:verbose   # Detailed table output
```

## Benchmark Domains

### Tool Dispatch & Handler Pipeline

Measures Map-based tool lookup, error response construction, progress notification overhead, and the full lookup → handler → serialize pipeline.

| Benchmark                                | Throughput    | Notes                    |
| ---------------------------------------- | ------------- | ------------------------ |
| Map.get() single tool lookup             | ~6.9M ops/sec | O(1) hash-based lookup   |
| Map.get() ×28 tools (full registry scan) | ~2.2M ops/sec | Full registry iteration  |
| Map.has() unknown tool                   | ~5.4M ops/sec | Miss path, fastest       |
| P154 structured error (simple)           | ~960K ops/sec |                          |
| P154 structured error (with context)     | ~600K ops/sec |                          |
| Progress payload construction            | ~680K ops/sec |                          |
| 10 incremental progress updates          | ~101K ops/sec |                          |
| Handler wrapper pipeline (sync)          | ~750K ops/sec | Full dispatch simulation |

### Schema Parsing (Zod)

Measures schema validation throughput for common tool input patterns using Zod.

| Benchmark                                  | Throughput    | Notes                      |
| ------------------------------------------ | ------------- | -------------------------- |
| ReadQuerySchema.parse (simple)             | ~260K ops/sec | Most common query path     |
| WriteQuerySchema.parse (simple)            | ~240K ops/sec |                            |
| ListTablesSchema.parse (default)           | ~520K ops/sec | Fastest — minimal schema   |
| CreateTableSchema.parse (6 cols + FK)      | ~28K ops/sec  | Most complex               |
| TransactionExecuteSchema.parse (100 stmts) | ~5.3K ops/sec | Stress test                |
| zodToJsonSchema conversion                 | ~350K ops/sec | Tool definition generation |
| Raw Zod baseline (trivial)                 | ~1.9M ops/sec | Zod overhead floor         |

### WHERE Clause Validation

Measures the combined regex fast-path optimization for SQL injection prevention.

| Benchmark                             | Throughput        | Notes                        |
| ------------------------------------- | ----------------- | ---------------------------- |
| Simple clause (safe — fast-path exit) | **~3.7M ops/sec** | Single regex test            |
| Complex clause (~110 chars, safe)     | ~976K ops/sec     |                              |
| sanitizeWhereClause()                 | ~1.8M ops/sec     |                              |
| Blocked clause (early rejection)      | ~26K ops/sec      | Iterates individual patterns |

> The fast-path optimization uses a pre-compiled combined regex. Safe queries (99%+ of real traffic) exit after a single test instead of evaluating 20 individual patterns.

### Identifier Sanitization

| Benchmark                            | Throughput    | Notes                    |
| ------------------------------------ | ------------- | ------------------------ |
| validateIdentifier()                 | ~4.4M ops/sec | Set-based keyword lookup |
| sanitizeIdentifier()                 | ~1.5M ops/sec |                          |
| quoteIdentifier() (reserved keyword) | ~1.6M ops/sec |                          |
| sanitizeTableName()                  | ~976K ops/sec |                          |
| createColumnList (10 columns)        | ~174K ops/sec |                          |
| needsQuoting() ×6 identifiers        | ~1.0M ops/sec |                          |

### Auth & Transport Security

| Benchmark                      | Throughput    | Notes                 |
| ------------------------------ | ------------- | --------------------- |
| extractBearerToken (valid)     | ~2.7M ops/sec |                       |
| extractBearerToken (undefined) | ~4.7M ops/sec | No-op fast path       |
| hasScope("read")               | ~5.3M ops/sec |                       |
| hasAnyScope(["admin","full"])  | ~3.7M ops/sec |                       |
| requireToolScope(["read"])     | ~2.0M ops/sec |                       |
| formatOAuthError() ×4 types    | ~900K ops/sec |                       |
| Rate limit check (single IP)   | ~2.3M ops/sec |                       |
| Rate limit (100 unique IPs)    | ~20K ops/sec  | Random access pattern |

### Logger & Sanitization

| Benchmark                               | Throughput        | Notes                          |
| --------------------------------------- | ----------------- | ------------------------------ |
| logger.info (short message, no context) | ~145K ops/sec     | Full sanitize + write          |
| logger.info (1KB message)               | ~132K ops/sec     |                                |
| logger.debug (filtered — no-op)         | **~5.4M ops/sec** | Below minLevel, zero work      |
| message with control characters         | ~96K ops/sec      | Sanitization path              |
| logger.error (with stack trace)         | ~47K ops/sec      |                                |
| Sensitive data redaction (8+ fields)    | ~58K ops/sec      | Recursive context sanitization |
| 100 sequential log calls                | ~1K batches/sec   | ~10μs per call                 |
| 100 filtered debug calls (no-op)        | ~76K batches/sec  | 75× faster than actual logs    |

### Resource & Prompt Generation

| Benchmark                           | Throughput    | Notes           |
| ----------------------------------- | ------------- | --------------- |
| Map.get() URI match                 | ~4.1M ops/sec |                 |
| Resource template scan (Array.find) | ~3.6M ops/sec |                 |
| List all resources (Array.map)      | ~1.0M ops/sec |                 |
| Prompt message assembly (3 msgs)    | ~440K ops/sec |                 |

### Tool Filtering

| Benchmark                            | Throughput    | Notes      |
| ------------------------------------ | ------------- | ---------- |
| parseToolFilter (no filter)          | ~50K ops/sec  |            |
| parseToolFilter ("core,jsonb")       | ~36K ops/sec  |            |
| parseToolFilter (complex expression) | ~19K ops/sec  |            |
| getAllToolNames() (cached)           | ~4.2M ops/sec |            |
| getAllToolNames() (cold)             | ~73K ops/sec  | Cache miss |
| getToolGroup() ×4 lookups            | ~2.4M ops/sec |            |

### Code Mode Sandbox

| Benchmark                            | Throughput    | Notes                     |
| ------------------------------------ | ------------- | ------------------------- |
| CodeModeSandbox.create() cold start  | ~863 ops/sec  | Worker sandbox context initialization |
| sandbox dispose()                    | ~890 ops/sec  | Cleanup path              |
| Pool initialization (minInstances=2) | ~340 ops/sec  |                           |
| validateCode() (safe, 50 chars)      | ~480K ops/sec |                           |
| validateCode() (10KB)                | ~6K ops/sec   |                           |
| validateCode() (blocked)             | ~560K ops/sec | Early rejection           |
| checkRateLimit()                     | ~1.3M ops/sec |                           |
| sanitizeResult() (small)             | ~1.3M ops/sec |                           |
| sanitizeResult() (100 rows)          | ~8K ops/sec   |                           |

### Introspection & Migration Schema Parsing

| Benchmark                                             | Throughput    | Notes                          |
| ----------------------------------------------------- | ------------- | ------------------------------ |
| MigrationInitSchema.parse (required fields)           | ~2.1M ops/sec | Fastest — minimal schema       |
| MigrationRecordSchema.parse (full payload)            | ~140K ops/sec | 7 fields + transforms          |
| SchemaSnapshotSchema.parse (defaults only)            | ~820K ops/sec | Tests default section behavior |
| TopologicalSortSchema.parse (with direction)           | ~580K ops/sec | Enum validation                |
| ConstraintAnalysisSchema.parse (checks array)          | ~370K ops/sec | Multi-element arrays           |
| CascadeSimulatorSchema.parse (required table)          | ~520K ops/sec |                                |

### Metadata Cache & Connection Pool

| Benchmark                            | Throughput    | Notes |
| ------------------------------------ | ------------- | ----- |
| Cache hit + miss pattern             | ~1.7M ops/sec |       |
| Cache set + delete pattern           | ~1.5M ops/sec |       |
| SQL query validation (simple SELECT) | ~690K ops/sec |       |
| SQL query validation (INSERT, write) | ~875K ops/sec |       |

## Optimization History

### March 2026 Performance Audit

Five hot-path optimizations were implemented:

1. **Logger `writeToStderr`** — Replaced O(n) char-by-char taint-breaking loop with `slice(0)`
2. **Logger `sanitizeContext`** — Eliminated `[...Set]` spread allocation; uses direct `for...of` iteration
3. **WHERE clause validation** — Pre-compiled 20 patterns into a single combined regex for fast-path rejection
4. **HTTP body-size enforcement** — Consolidated duplicate request body data listeners into a single stream
5. **Code Mode `createSandboxBindings`** — Data-driven `TOP_LEVEL_ALIASES` constant replaces ~600 lines of manual if-checks

## Environment

Benchmarks were measured on:

- **Node.js** 24.x (V8 engine)
- **OS**: Windows 11
- **Vitest**: 4.0.x with `@vitest/runner` bench mode
