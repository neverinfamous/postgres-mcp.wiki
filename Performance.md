# Performance

postgres-mcp includes a **93+ scenario benchmark suite** across 10 domains, powered by [Vitest Bench](https://vitest.dev/guide/features.html#benchmarking).

## Running Benchmarks

```bash
pnpm run bench           # Standard run
pnpm run bench:verbose   # Detailed table output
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

Measures the O(N) PostgreSQL lexical scanner (`classifyWhereClause` via `pg-sql-lexer.ts`) for context-aware SQL injection and stacked-statement prevention.

| Benchmark                             | Throughput        | Notes                                  |
| ------------------------------------- | ----------------- | -------------------------------------- |
| Simple clause (safe — fast-path exit) | **~3.7M ops/sec** | Single-pass O(N) lexical scan          |
| Complex clause (~110 chars, safe)     | ~976K ops/sec     |                                        |
| sanitizeWhereClause()                 | ~1.8M ops/sec     |                                        |
| Blocked clause (early rejection)      | ~26K ops/sec      | Detects unsafe tokens outside literals |

> `classifyWhereClause` uses a dedicated O(N) PostgreSQL lexer (`pg-sql-lexer.ts`) that tracks dollar-quoted strings, nested block comments (`/* ... */`), standard strings, and quoted identifiers so literals containing semicolons or keywords are safely distinguished from injected statements or dangerous functions.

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
| CodeModeSandbox.create() cold start  | ~863 ops/sec  | V8 C++ isolate initialization (isolated-vm) |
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
3. **WHERE clause validation** — Context-aware O(N) PostgreSQL lexical scanner (`classifyWhereClause` via `pg-sql-lexer.ts`) replacing fragile multi-pattern regex passes
4. **HTTP body-size enforcement** — Consolidated duplicate request body data listeners into a single stream
5. **Code Mode `createSandboxBindings`** — Data-driven `TOP_LEVEL_ALIASES` constant replaces ~600 lines of manual if-checks

## v4.0.0 Runtime Performance & Observability Features

### Content-Type-Aware Token Estimation

Audit trail records (`postgres://audit`), `postgres://metrics`, and Code Mode (`metrics.tokenEstimate`) compute token usage without `JSON.stringify` heap spikes using content-type-specific divisors:

- **Structured JSON (`/ 3`):** Cycle-safe object graph walker measuring serialized byte/character weight without materializing giant strings
- **SQL Payloads (`/ 3.5`):** Calibrated for SQL keywords, identifiers, and punctuation density
- **Natural-Language Prose (`/ 4`):** Standard ~4 characters-per-token heuristic for markdown and plain text

### Cursor Pagination & MCP Progress Streaming

Large result sets avoid payload truncation and memory pressure through built-in pagination and incremental MCP progress notifications:

- **`pg_read_query` Pagination & Streaming:** Supports keyset/offset `limit` + opaque `cursor` (`nextCursor`) pagination, plus `stream: true` with configurable `chunkSize` to emit incremental MCP progress notifications while rows stream.
- **Full-Text Search Cursors & Facets:** `pg_text_search`, `pg_text_rank`, and `pg_text_headline` accept `limit`/`cursor` pagination (`nextCursor`) and optional `includeFacets` match counts.

### Metrics Observability (`postgres://metrics` & Prometheus)

- **In-Process Percentiles (`postgres://metrics`):** Tracks per-tool latency percentiles (`p50`, `p95`, `p99`), error categories, estimated tokens, `pg.Pool` stats, schema cache metrics, and resource read bytes with bounded ring buffers.
- **Prometheus `/metrics` & OpenTelemetry:** Pass `--metrics-export prometheus` to expose all 35 metric families on `/metrics` (HTTP server or stdio listener on `--metrics-port`, default `9464`). `@opentelemetry/api` `gen_ai.server.*` instruments and opt-in `--opentelemetry` MCP SDK spans activate automatically when you preload an OTel Node SDK. See [Observability](Observability).

## Environment

Benchmarks were measured on:

- **Node.js** 24.x (V8 engine)
- **OS**: Windows 11
- **Vitest**: 5.1.x with `@vitest/runner` bench mode
