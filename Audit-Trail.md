# Audit Trail

postgres-mcp includes a built-in JSONL audit trail that logs every write and admin tool invocation with timing, identity, and outcome. Designed for compliance, observability, and debugging.

---

## Enabling

**CLI flags:**

```bash
node dist/cli.js --audit-log /var/log/audit.jsonl --postgres "postgres://..."

# Omit tool arguments from entries
node dist/cli.js --audit-log /var/log/audit.jsonl --audit-redact --postgres "postgres://..."
```

**Environment variables:**

| Variable         | Default | Description                                       |
| ---------------- | ------- | ------------------------------------------------- |
| `AUDIT_LOG_PATH` | —       | File path or `stderr` to enable audit logging     |
| `AUDIT_REDACT`   | `false` | Omit tool arguments from entries (privacy/compliance) |

**Docker:**

```bash
docker run --rm -p 3000:3000 \
  -e POSTGRES_URL=postgres://user:pass@host:5432/db \
  -e AUDIT_LOG_PATH=/var/log/audit.jsonl \
  -v /host/logs:/var/log \
  writenotenow/postgres-mcp:latest \
  --transport http --port 3000
```

---

## Container Mode (stderr)

For Docker, Kubernetes, and any orchestrated environment, route audit entries directly to the container log stream:

```bash
--audit-log stderr
# or
AUDIT_LOG_PATH=stderr
```

The orchestrator (Docker log driver, Kubernetes Fluentd/Fluentbit, CloudWatch Logs, etc.) captures stderr natively—no volume mounts or log rotation needed. Entries are JSON-per-line, compatible with structured log parsers.

---

## JSONL Format

Each line is a self-contained JSON object:

```json
{
  "timestamp": "2026-03-23T05:21:50.760Z",
  "requestId": "75e9f60f-aad0-4519-81db-e0a79a57dd0e",
  "tool": "pg_transaction_begin",
  "category": "write",
  "scope": "write",
  "user": "jane@example.com",
  "scopes": ["read", "write"],
  "durationMs": 3,
  "success": true,
  "args": {}
}
```

### Field Reference

| Field       | Type            | Description                                        |
| ----------- | --------------- | -------------------------------------------------- |
| `timestamp` | ISO 8601 string | UTC timestamp of the invocation                    |
| `requestId` | UUID string     | Correlation ID for the MCP request                 |
| `tool`      | string          | MCP tool name (e.g., `pg_transaction_begin`)       |
| `category`  | `write`/`admin` | Derived from the tool's OAuth scope group          |
| `scope`     | string          | Required OAuth scope for this tool                 |
| `user`      | string or null  | OAuth `sub` claim (null if no OAuth)               |
| `scopes`    | string[]        | OAuth scopes granted to the caller                 |
| `durationMs`| number          | Execution time in milliseconds                     |
| `success`   | boolean         | Whether the tool completed without error           |
| `error`     | string?         | Error message (present only on failure)            |
| `args`      | object?         | Tool input arguments (omitted when `--audit-redact`) |

---

## Which Tools Are Logged?

The audit interceptor uses the OAuth **scope map** to determine which tools to log. Only tools mapped to `write` or `admin` scope are logged—read-scope tools are skipped for log manageability.

| Scope   | Groups / Tools                     | Logged? |
| ------- | ---------------------------------- | ------- |
| `read`  | core (read-only tools), schema, jsonb, text, stats, monitoring, performance, vector, postgis, introspection, kcache, citext, ltree, pgcrypto | ❌ No  |
| `write` | transactions, migration, **core write tools** (`pg_write_query`, `pg_create_table`, `pg_create_index`, `pg_upsert`, `pg_batch_insert`) | ✅ Yes  |
| `admin` | admin, backup, cron, partman, partitioning, codemode, **core destructive tools** (`pg_drop_table`, `pg_drop_index`, `pg_truncate`) | ✅ Yes  |

> **Per-tool scope overrides:** 8 core group tools have individual scope overrides (5 → write, 3 → admin) so they are properly audited and OAuth-protected despite being in the `read`-scope core group. See `TOOL_SCOPE_OVERRIDES` in `src/auth/scopes.ts`.

---

## Agent Access

The `postgres://audit` [resource](Resources-and-Prompts) exposes recent audit entries to AI agents:

```
postgres://audit → { "entries": [...], "total": 6 }
```

When audit logging is disabled, the resource returns an empty array with a status message. This enables agents to reason about recent database mutations and correlate tool outcomes with observed state changes.

---

## Log Shipping

JSONL format is directly compatible with log aggregation platforms:

| Platform               | Method                                            |
| ---------------------- | ------------------------------------------------- |
| **Datadog**            | File tailing agent or stderr → Docker log driver  |
| **Grafana Loki**       | Promtail file/journal source                      |
| **Elastic/ELK**        | Filebeat JSONL input                              |
| **Splunk**             | Universal Forwarder or HEC (JSON)                 |
| **CloudWatch Logs**    | `awslogs` Docker log driver (stderr mode)         |
| **Fluentd/Fluentbit**  | `tail` plugin with JSON parser                    |

For container deployments, `--audit-log stderr` is the recommended approach—the orchestrator handles shipping, rotation, and retention.

---

## Implementation Details

The audit system is implemented in `src/audit/` with three components:

- **`types.ts`** — `AuditEntry` and `AuditConfig` interfaces
- **`logger.ts`** — `AuditLogger` class with async-buffered writes (100ms flush interval, 50-entry high water mark) for zero performance impact on tool execution
- **`interceptor.ts`** — `createAuditInterceptor()` wraps `DatabaseAdapter.registerTool()` to intercept all tool handlers without per-handler changes

The interceptor reads OAuth identity from `AsyncLocalStorage` and determines the tool's required scope via the scope map at `src/auth/scope-map.ts`.

---

## Related

- **[OAuth & Security](OAuth-and-Security)** — Scope definitions and access control
- **[Resources & Prompts](Resources-and-Prompts)** — `postgres://audit` resource
- **[Code Mode](Code-Mode)** — Admin scope requirements
- **[Tool Reference](Tool-Reference)** — Full tool list with scope groups
