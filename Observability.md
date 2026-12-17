# Observability & Telemetry

`postgres-mcp` includes a production observability subsystem (`src/observability/`) covering real-time tool latency profiling, AI token accounting (`gen_ai_usage_*`), `pg.Pool` connection health, schema metadata cache telemetry, HTTP transport wire bytes, SQLite `SystemDb` v2 persistence, Split-Path `:ro` JSONL exporter delta ingestion, `@opentelemetry/api` `gen_ai.server.*` instrumentation, and native MCP diagnostic resources.

---

## Architecture Overview

```text
AI Agent / IDE (stdio :9464 or Streamable HTTP :3000)
   │
   ▼
postgres-mcp Server
 ├── MetricsRegistry (35 Prometheus v0.0.4 families + @opentelemetry/api gen_ai.server.*)
 │    ├── Tools, Errors (12 categories), Latency P50/P95/P99, Split Prompt/Completion Tokens
 │    ├── Resource Reads & UTF-8 Bytes (URI ?query/#fragment normalized)
 │    ├── Schema Metadata Cache (hits, misses, items, evictions)
 │    ├── Live pg.Pool Stats (total, active, idle, waiting, utilization, queries, errors)
 │    └── Wire-accurate HTTP RX/TX Bytes, Status Errors, Server Info & Node.js Runtime
 ├── SystemDb v2 SQLite Sidecar (same-OS WAL + watermark syncFromDb)
 │    └── Split-Path Read-Only JSONL Delta Loader (AUDIT_READ_PATH over :ro mounts)
 └── MCP Diagnostic Resources (postgres://metrics, postgres://audit, postgres://health, postgres://pool)
        │
        ▼
Prometheus / Grafana (3 Dashboards) / Loki + Alloy (9p hardened) / Datadog (5 Dashboards + PG 18 DBM + HA Ecosystem)
```

---

## Transport & Collection Modes

| Mode | Endpoint | Behavior |
|---|---|---|
| **Streamable HTTP `/metrics`** | `GET\|HEAD http://<host>:3000/metrics` | Mounted natively when `--metrics-export prometheus` (`MCP_METRICS_EXPORT=prometheus`) is enabled. Requires `read` OAuth scope when OAuth 2.1 is active; bypasses per-IP rate limiting on `GET`/`HEAD`. |
| **Stdio Standalone `/metrics`** | `GET\|HEAD http://127.0.0.1:9464/metrics` | Spawned automatically in `stdio` mode with `--metrics-export prometheus` (`--metrics-port` / `MCP_METRICS_PORT`, default `9464`). Honors `MCP_ALLOWED_HOSTS`/`ALLOWED_HOSTS`, optional `--auth-token`, and degrades gracefully on `EADDRINUSE`. |
| **Containerized `postgres-mcp-exporter` (Split-Path)** | `http://postgres-mcp-exporter:3000/metrics` | Mounts host `logs/` **read-only (`:ro`)**, tails `AUDIT_READ_PATH=/var/log/postgres-mcp/mcp-audit.jsonl` via `O_NOFOLLOW` JSONL delta loading (never sharing SQLite WAL `-shm` files across Windows/WSL2 `9p`), and writes its own log to `/tmp/exporter-audit.jsonl`. |
| **MCP Diagnostic Resources** | `postgres://metrics`, `postgres://audit`, `postgres://health`, `postgres://pool` | Available over any transport (`postgres://audit` requires `admin` scope; `postgres://metrics` requires `read` scope; all emit SEP-2549 `cacheHint: { ttlMs: 0, cacheScope: "private" }`). |

---

## Prometheus Metrics Reference (`35` Metric Families)

All 35 metric families rendered by `formatPrometheus()` (`src/observability/prometheus.ts`, `Content-Type: text/plain; version=0.0.4; charset=utf-8`):

### Tools, Errors, Latency & AI Tokens (`12`)

| Metric | Type | Labels | Description |
|---|---|---|---|
| `postgres_mcp_tool_calls_total` | counter | `tool` | Total tool calls per MCP tool |
| `postgres_mcp_tool_errors_total` | counter | `tool` | Total tool errors per MCP tool |
| `postgres_mcp_tool_errors_by_category_total` | counter | `tool`, `category` | Tool errors grouped by canonical category (empty-header suppressed) |
| `postgres_mcp_tool_duration_seconds_total` | counter | `tool` | Cumulative tool execution duration in seconds |
| `postgres_mcp_tool_tokens_total` | counter | `tool` | Total estimated tokens (input + output combined) |
| `postgres_mcp_tool_latency_ms_p50` | gauge | `tool` | P50 execution latency in milliseconds |
| `postgres_mcp_tool_latency_ms_p95` | gauge | `tool` | P95 execution latency in milliseconds |
| `postgres_mcp_tool_latency_ms_p99` | gauge | `tool` | P99 execution latency in milliseconds |
| `gen_ai_usage_prompt_tokens_total` | counter | `tool` | Approximate input/prompt token count (0 for zero-arg `{}` calls) |
| `gen_ai_usage_completion_tokens_total` | counter | `tool` | Approximate output/completion token count |
| `gen_ai_usage_prompt_tokens_per_call` | gauge | `tool` | Average input tokens per tool call |
| `gen_ai_usage_completion_tokens_per_call` | gauge | `tool` | Average output tokens per tool call |

### Resources & Schema Metadata Cache (`6`)

| Metric | Type | Labels | Description |
|---|---|---|---|
| `postgres_mcp_resource_reads_total` | counter | `resource` | Total read count per normalized `postgres://*` URI |
| `postgres_mcp_resource_read_bytes_total` | counter | `resource` | Cumulative UTF-8 bytes served per resource URI |
| `postgres_mcp_cache_hits_total` | counter | — | Total schema metadata cache hits |
| `postgres_mcp_cache_misses_total` | counter | — | Total schema metadata cache misses (including TTL expiry) |
| `postgres_mcp_cache_items` | gauge | — | Current cached schema metadata entries |
| `postgres_mcp_cache_evictions_total` | counter | — | Total cache evictions (TTL, LRU, and DDL invalidations) |

### PostgreSQL `pg.Pool` Connection Pool (`7` — Conditional)

Emitted whenever `total > 0 || totalQueries > 0`:

| Metric | Type | Labels | Description |
|---|---|---|---|
| `postgres_mcp_pool_connections_total` | gauge | — | Total PostgreSQL connections in pool |
| `postgres_mcp_pool_utilization_ratio` | gauge | — | Pool utilization ratio (`0.0` to `1.0`) |
| `postgres_mcp_pool_connections_active` | gauge | — | Currently active pool connections |
| `postgres_mcp_pool_connections_idle` | gauge | — | Available idle pool connections |
| `postgres_mcp_pool_connections_waiting` | gauge | — | Queries waiting for a pool connection |
| `postgres_mcp_pool_queries_total` | counter | — | Cumulative queries executed through the pool |
| `postgres_mcp_pool_connection_errors_total` | counter | — | Cumulative pool/connection errors |

### HTTP Transport & Node.js Runtime (`10`)

| Metric | Type | Labels | Description |
|---|---|---|---|
| `postgres_mcp_http_errors_total` | counter | `status_code` | HTTP 4xx/5xx responses (empty-header suppressed) |
| `postgres_mcp_http_rx_bytes_total` | counter | — | Cumulative HTTP request bytes received |
| `postgres_mcp_http_tx_bytes_total` | counter | — | Cumulative HTTP response bytes transmitted (including chunked/SSE) |
| `postgres_mcp_server_info` | gauge | `version`, `adapter`, `node_version`, `platform` | Static server build & runtime metadata (`1`) |
| `postgres_mcp_uptime_seconds` | gauge | — | Server uptime in seconds |
| `nodejs_heap_size_used_bytes` | gauge | — | V8 heap used bytes |
| `nodejs_heap_size_total_bytes` | gauge | — | V8 heap total bytes |
| `nodejs_rss_bytes` | gauge | — | Resident set size bytes |
| `nodejs_active_handles_total` | gauge | — | Active libuv handles |
| `nodejs_active_requests_total` | gauge | — | Active libuv requests |

---

## OpenTelemetry (`@opentelemetry/api` & Opt-In MCP SDK)

- **`@opentelemetry/api` `gen_ai.server.*` Meter** (`src/observability/tracing.ts`, `otel-instruments.ts`): Registers `gen_ai.server.request.duration` (`s`), `gen_ai.server.request.count` (`{ tool, success }`), and `gen_ai.server.token.usage` (`{ tool, "gen_ai.token.type": "input" | "output" }`) under scope `"postgres-mcp"`. With no SDK registered, all calls are zero-overhead no-ops.
- **External OTel SDK Preload**: `postgres-mcp` intentionally ships only `@opentelemetry/api` (no bundled `@opentelemetry/sdk-node`). To export OTLP metrics/traces to a collector (`OTEL_EXPORTER_OTLP_ENDPOINT`), preload your own OTel SDK via `NODE_OPTIONS="--import ./otel-register.mjs"` and optionally enable `--opentelemetry` (`MCP_OPENTELEMETRY=true`, default `false`) for experimental `@modelcontextprotocol/server` spans and `_meta` trace context propagation.

---

## Turnkey Examples & Portable Dashboards

- **Basic PostgreSQL + Datadog**: [`examples/basic-postgres-datadog/`](https://github.com/neverinfamous/postgres-mcp/tree/main/examples/basic-postgres-datadog)
- **Enterprise HA & Ecosystem Stack**: [`examples/enterprise-ha-postgres/`](https://github.com/neverinfamous/postgres-mcp/tree/main/examples/enterprise-ha-postgres) (PG 18 streaming replication + PgBouncer AD v2 + `postgres-mcp-exporter`)
- **Full Observability Ecosystem** (Prometheus `:9092`, Grafana `:3003`, Loki `:3103`, Alloy, Dozzle `:8083`, Adminer `:8084`, Datadog): [`examples/full-observability-ecosystem/`](https://github.com/neverinfamous/postgres-mcp/tree/main/examples/full-observability-ecosystem)
- **Portable Datadog Dashboards (`5`)**: [`examples/dashboards/`](https://github.com/neverinfamous/postgres-mcp/tree/main/examples/dashboards) (`datadog-tool-performance.json`, `datadog-ai-efficiency.json`, `datadog-postgresql.json`, `datadog-logs.json`, `datadog-ha-ecosystem.json`). Note: OpenMetrics v2 translates Prometheus `_total` counters to `.count` in Datadog, while gauges keep their base name.

See also: [Configuration](Configuration) · [Audit Trail](Audit-Trail) · [HTTP Transport](HTTP-Transport) · [Resources and Prompts](Resources-and-Prompts)
