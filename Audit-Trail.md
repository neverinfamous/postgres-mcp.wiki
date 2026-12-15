# Audit Trail

postgres-mcp includes a built-in forensic audit trail combining an append-only **JSONL log**, a hardened **`SystemDb` SQLite sidecar** (`<auditLogPath>.sqlite`, queryable via the `pg_audit_search` tool), and pre-mutation DDL/data snapshots. Entries record calibrated content-type-aware token estimates, OAuth identity, Code Mode `caller` lineage, snapshot `backup` paths, timing, and outcome. Write/admin tools are always logged; read-scoped tools can be opted in via `--audit-reads`. Size-based JSONL rotation and automatic SQLite retention pruning prevent unbounded disk growth.

---

## Enabling

**CLI flags:**

```bash
# Stdio or HTTP (--allowed-io-roots is required for --transport http and recommended for stdio)
node dist/cli.js --transport http --port 3000 --allowed-io-roots /var/log --audit-log /var/log/audit.jsonl --postgres "postgres://..."

# Omit tool arguments from entries
node dist/cli.js --transport http --port 3000 --allowed-io-roots /var/log --audit-log /var/log/audit.jsonl --audit-redact --postgres "postgres://..."
```

**Environment variables:**

| Variable             | Default      | Description                                                                 |
| -------------------- | ------------ | --------------------------------------------------------------------------- |
| `ALLOWED_IO_ROOTS`   | —            | Allowed host directory roots (`--allowed-io-roots`, **required** for HTTP)  |
| `AUDIT_LOG_PATH`     | —            | File path (creates `.jsonl` + `.jsonl.sqlite` sidecar) or `stderr`          |
| `AUDIT_REDACT`       | `false`      | Omit tool arguments from entries (privacy/compliance)                       |
| `AUDIT_READS`        | `false`      | Log read-scoped tool calls (compact entries)                                |
| `AUDIT_LOG_MAX_SIZE` | `10485760`   | Max JSONL log file size in bytes before rotation (10MB)                     |

**Docker (HTTP mode):**

```bash
docker run --rm -p 3000:3000 \
  -e POSTGRES_URL=postgres://user:pass@host.docker.internal:5432/db \
  -e ALLOWED_IO_ROOTS=/var/log \
  -e MCP_HOST=0.0.0.0 \
  -e MCP_AUTH_TOKEN=my-secret-token \
  -e AUDIT_LOG_PATH=/var/log/audit.jsonl \
  -v /host/logs:/var/log \
  writenotenow/postgres-mcp:latest \
  --transport http --port 3000
```

---

## `SystemDb` SQLite Sidecar & `pg_audit_search` Tool

When `--audit-log <path>` points to a file (rather than `stderr`), postgres-mcp automatically maintains a hardened `better-sqlite3` observability database at **`<auditLogPath>.sqlite`** (verified against `ALLOWED_IO_ROOTS`):

- **Hardened SQLite Bootstrap:** Enforces strict PRAGMA ordering on open — `PRAGMA trusted_schema = OFF` first, followed by `busy_timeout = 5000`, `journal_mode = WAL`, and `synchronous = NORMAL`.
- **Atomic `.immediate()` Writes:** Buffered audit entries and telemetry metric rollups are flushed inside `.immediate()` write transactions so concurrent readers never block or encounter partial batches.
- **Background Retention Pruning:** A `setImmediate`-sliced background job prunes every 5 minutes in bounded batches, retaining up to **`100,000` audit log rows** and **`10,000` telemetry metric snapshots** without blocking the Node.js event loop.
- **`pg_audit_search` Tool (`admin` group, `admin` OAuth scope):** Queries `SystemDb` using deferred-join pagination (falling back to JSONL tail scanning in file mode before `SystemDb` initializes; `stderr` mode does not retain searchable history). Supports structured filters:
  - `tool` — exact MCP tool name (e.g., `"pg_write_query"`)
  - `category` — `"read"`, `"write"`, `"admin"`, `"auth"`, or `"error"`
  - `success` — boolean outcome filter (`true` / `false`)
  - `requestId` — correlation UUID
  - `fromTimestamp` / `toTimestamp` — ISO 8601 UTC window bounds
  - `search` — wildcard-safe substring match (`ESCAPE '\'` so literal `%` and `_` in SQL/identifiers cannot cause wildcard injection)
  - `limit` / `offset` — paginated result window, returning `{ success, entries, count, totalCount, source }`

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
  "args": {},
  "tokenEstimate": 42
}
```

### Field Reference

| Field            | Type                                    | Description                                                                                      |
| ---------------- | --------------------------------------- | ------------------------------------------------------------------------------------------------ |
| `timestamp`      | ISO 8601 string                         | UTC timestamp of the invocation                                                                  |
| `requestId`      | UUID string                             | Correlation ID for the MCP request                                                               |
| `tool`           | string                                  | MCP tool name (e.g., `pg_transaction_begin`)                                                     |
| `caller`         | string?                                 | Parent wrapper tool when invoked indirectly (e.g., `pg_execute_code` inside Code Mode)           |
| `category`       | `read`/`write`/`admin`/`auth`/`error`   | Derived from the tool's OAuth scope group or auth/error event                                    |
| `scope`          | string                                  | Required OAuth scope for this tool                                                               |
| `user`           | string or null                          | OAuth `sub` / `client_id` claim (null when OAuth is not configured; omitted for compact reads)   |
| `scopes`         | string[]                                | OAuth scopes granted to the caller (omitted for compact reads)                                   |
| `durationMs`     | number                                  | Execution time in milliseconds                                                                   |
| `success`        | boolean                                 | Whether the tool completed without error                                                         |
| `error`          | string?                                 | Error message (present only on failure)                                                          |
| `args`           | object?                                 | Tool input arguments (omitted for reads and `--audit-redact`)                                    |
| `backup`         | string?                                 | Relative path to the pre-mutation snapshot file when `--audit-backup` captured a snapshot        |
| `tokenEstimate`  | number?                                 | Calibrated content-type-aware token estimate (`~3` bytes/token JSON, `~3.5` SQL, `~4` prose)     |

---

## Which Tools Are Logged?

Write and admin tools are **always** logged. Read-scoped tools are logged only when `--audit-reads` (or `AUDIT_READS=true`) is enabled.

| Scope   | Groups / Tools                     | Logged? |
| ------- | ---------------------------------- | ------- |
| `read`  | core (read-only tools), schema (read tools), jsonb (read tools), text (read tools), stats, monitoring (read tools), performance, vector (read tools), postgis (read tools), introspection, kcache (read tools), citext (read tools), ltree (read tools), pgcrypto (read tools), security (read tools), docstore (read tools) | ⚡ Opt-in (`--audit-reads`) |
| `write` | transactions, migration (`init`, `record`), **core write tools** (`pg_write_query`, `pg_create_table`, `pg_create_index`, `pg_upsert`, `pg_batch_insert`, `pg_enable_versioning`, `pg_conditional_update`), mutating schema/jsonb/text/vector/postgis/citext/ltree/monitoring/docstore tools | ✅ Always |
| `admin` | admin, backup (mutating tools), cron, partman, partitioning, roles (mutating tools), codemode, **core destructive tools** (`pg_drop_table`, `pg_drop_index`, `pg_truncate`, `pg_disable_versioning`), extension DDL, `pg_migration_apply`/`rollback`, `pg_doc_drop_collection`, privileged security tools | ✅ Always |

Read entries are **compact** — `args`, `user`, and `scopes` are omitted to keep per-entry size around ~100 bytes.

> **Per-tool scope overrides:** 11 `core` group tools have individual scope overrides (`7 → write`, `4 → admin`), out of **57 total per-tool overrides** across all groups in `TOOL_SCOPE_OVERRIDES` (`src/auth/scopes.ts`), ensuring every mutating or destructive operation is properly audited and OAuth-protected regardless of its base group default.

---

## Agent Access

The `postgres://audit` [resource](Resources-and-Prompts) exposes recent audit entries with a session summary to AI agents:

```json
{
  "summary": {
    "totalTokenEstimate": 14200,
    "callCount": 47,
    "topToolsByTokens": [
      { "tool": "pg_read_query", "calls": 12, "tokens": 8400 },
      { "tool": "pg_execute_code", "calls": 3, "tokens": 3100 }
    ],
    "note": "Last 47 tool calls consumed ~14,200 tokens"
  },
  "entries": [{ "tool": "pg_read_query", "tokenEstimate": 420, "..." }],
  "total": 47
}
```

The `summary` block gives agents session-level token consumption visibility without parsing individual entries. When audit logging is disabled, the resource returns an empty array with a status message.

## Log Rotation

The audit log rotates automatically when it exceeds `AUDIT_LOG_MAX_SIZE` (default: 10MB). On rotation, the current file cascades down a 5-tiered rotation chain (e.g., `.4` becomes `.5`, and the active log rotates to `.1`). A maximum of 5 rotated archive files are securely kept natively.

For container deployments using `--audit-log stderr`, rotation is unnecessary—the orchestrator handles log management.

---

## Log Shipping

JSONL format is directly compatible with log aggregation platforms:

| Platform               | Method                                            |
| ---------------------- | ------------------------------------------------- |
| **Datadog**            | File tailing agent or stderr → Docker log driver  |
| **Grafana Loki**       | Grafana Alloy file/journal source (`loki.source.file`) |
| **Elastic/ELK**        | Filebeat JSONL input                              |
| **Splunk**             | Universal Forwarder or HEC (JSON)                 |
| **CloudWatch Logs**    | `awslogs` Docker log driver (stderr mode)         |
| **Fluentd/Fluentbit**  | `tail` plugin with JSON parser                    |

For container deployments, `--audit-log stderr` is the recommended approach—the orchestrator handles shipping, rotation, and retention.

---

## Backup Snapshots

Pre-mutation DDL snapshots automatically capture the state of database objects before destructive or write operations. This enables point-in-time recovery and schema drift detection.

### Enabling

```bash
# Enable audit log + backup snapshots (--allowed-io-roots required for --transport http)
node dist/cli.js --transport http --port 3000 --allowed-io-roots /var/log --audit-log /var/log/audit.jsonl --audit-backup --postgres "postgres://..."

# Also capture sample data (up to 100 rows)
node dist/cli.js --transport http --port 3000 --allowed-io-roots /var/log --audit-log /var/log/audit.jsonl --audit-backup --audit-backup-data --postgres "postgres://..."
```

| Variable                     | Default      | Description                                |
| ---------------------------- | ------------ | ------------------------------------------ |
| `AUDIT_BACKUP`               | `false`      | Enable pre-mutation snapshots              |
| `AUDIT_BACKUP_DATA`          | `false`      | Include sample data rows in snapshots      |
| `AUDIT_BACKUP_MAX_AGE`       | `30`         | Maximum snapshot age in days               |
| `AUDIT_BACKUP_MAX_COUNT`     | `1000`       | Maximum number of snapshots to retain      |
| `AUDIT_BACKUP_MAX_DATA_SIZE` | `52428800`   | Max table size for data capture (50MB)     |

### Snapshotted Tools

Snapshots are triggered by these tools (all others are audited but don't produce snapshots):

| Tool                    | Snapshot Type        |
| ----------------------- | -------------------- |
| `pg_drop_table`         | Table DDL (+data)    |
| `pg_drop_index`         | Object DDL           |
| `pg_truncate`           | Table DDL (+data)    |
| `pg_vacuum`             | Table DDL            |
| `pg_reindex`            | Table DDL            |
| `pg_cluster`            | Table DDL            |
| `pg_disable_versioning` | Table DDL (+data)    |
| `pg_drop_schema`        | Schema object list   |
| `pg_drop_view`          | View DDL             |
| `pg_drop_sequence`      | Sequence DDL         |
| `pg_detach_partition`   | Partition DDL        |
| `pg_migration_apply`    | Migration marker     |
| `pg_migration_rollback` | Migration marker     |

### Backup Management Tools

Three MCP tools provide agent access to backup snapshots:

| Tool                       | Scope   | Description                                   |
| -------------------------- | ------- | --------------------------------------------- |
| `pg_audit_list_backups`    | `read`  | List snapshots with optional tool/target filter |
| `pg_audit_restore_backup`  | `admin` | Restore snapshot DDL+data (supports dry run, non-destructive `restoreAs`)  |
| `pg_audit_diff_backup`     | `read`  | Compare snapshot DDL against live schema; includes `volumeDrift`       |

> **v2.3.0+ features:** `pg_audit_restore_backup` supports `restoreAs: "new_table_name"` for non-destructive side-by-side restore — the original table is untouched and the snapshot is restored under a new name. `pg_audit_diff_backup` now returns `volumeDrift: { rowCountSnapshot, rowCountCurrent, sizeBytesSnapshot, sizeBytesCurrent, summary }` for row count and size drift detection alongside schema diff.

### Retention

Snapshots are cleaned up automatically during each snapshot capture cycle based on `maxAgeDays` and `maxCount`. The oldest snapshots exceeding either limit are deleted first.

---

## Implementation Details

The audit system is implemented across `src/audit/` and `src/observability/system-db.ts`:

- **`src/audit/types.ts`** — `AuditEntry` (with `caller`, `backup`, `tokenEstimate`), `AuditConfig` (with `auditReads`, `maxSizeBytes`), `BackupConfig`, `SnapshotMetadata`, `SnapshotContent` interfaces
- **`src/audit/logger.ts`** — `AuditLogger` class with async-buffered JSONL + `SystemDb` dual writes (100ms flush interval, 50-entry high water mark), symlink-safe `ALLOWED_IO_ROOTS` validation, and 5-tier size-based JSONL rotation
- **`src/observability/system-db.ts`** — `SystemDb` SQLite sidecar (`better-sqlite3`, `trusted_schema = OFF`, `WAL`, `.immediate()`, wildcard-escaped `pg_audit_search` queries, and `100,000` audit / `10,000` metric snapshot pruning)
- **`src/audit/interceptor.ts`** — `createAuditInterceptor()` wraps `DatabaseAdapter.registerTool()` to intercept all tool handlers. Computes calibrated content-type-aware `tokenEstimate` (`~3` bytes/token JSON, `~3.5` bytes/token SQL, `~4` bytes/token prose), gates read-scope logging behind `auditReads`, and captures pre-mutation snapshots via `BackupManager`
- **`src/audit/backup-manager.ts`** — `BackupManager` class for pre-mutation DDL/data snapshot capture, retention cleanup (`maxCount: 1000`, `maxAgeDays: 30`), and stats. Non-throwing design ensures snapshot failures never block tool execution

The interceptor reads OAuth identity from `AsyncLocalStorage` and determines the tool's required scope via `src/auth/scopes.ts`.

---

## Related

- **[OAuth & Security](OAuth-and-Security)** — Scope definitions and access control
- **[Resources & Prompts](Resources-and-Prompts)** — `postgres://audit` resource
- **[Code Mode](Code-Mode)** — Admin scope requirements
- **[Tool Reference](Tool-Reference)** — Full tool list with scope groups
