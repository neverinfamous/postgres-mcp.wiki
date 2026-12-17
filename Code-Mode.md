# Code Mode

**Code Mode** (`pg_execute_code`) provides access to all 320 tools through a single-use, hardware-isolated **`isolated-vm` C++ V8 isolate**, eliminating the massive token overhead of multi-step tool calls. It reduces token usage by up to 90% and is included automatically in all 13 workload meta-groups and negative blacklist filters (append `,codemode` to raw group whitelists, or run `--tool-filter codemode`).

Instead of spending thousands of tokens on back-and-forth tool calls, AI agents use a single execution to compose queries and reason faster. Every invocation compiles and runs inside a fresh **single-use C++ V8 isolate** (`ivm.Isolate`) gated by an **Acorn strict-mode AST validator** and strict RPC quotas:

- **AST & V8 Hardware Isolation** — Acorn strict-mode AST validation + fresh `isolated-vm` V8 isolate (`128 MB` heap, zero Node.js globals, frozen prototypes, `isolate.dispose()` on exit)
- **Resource & RPC Quotas** — `128 MB` V8 heap limit, `200` max RPC calls (`16` concurrent), and `2 MiB` max serialized RPC arguments
- **Rate limiting** — 60 executions per minute per client
- **Dual timeouts** — 10s CPU timeout and 30s hard wall-clock timeout (`isolate.dispose()`)
- **Full API access with filter & scope parity** — enabled tool groups are exposed via `pg.*` (e.g., `pg.core.readQuery()`, `pg.jsonb.extract()`, `pg.introspection.dependencyGraph()`), honoring `--tool-filter` and caller OAuth scopes
- **Requires `admin` OAuth scope** (or `readonly,+codemode` with `readonly: true` enforced) — executions and inner calls are logged for audit

---

## When to Use

Prefer Code Mode when a task requires:

- **3+ sequential tool calls** — batch them into one execution
- **Conditional branching** — make decisions based on query results
- **Data transformation** — process and aggregate across multiple tables
- **Complex orchestrations** — loops, error handling, and multi-step workflows

---

## Basic Usage

Code Mode is included automatically in all 13 [Workload Meta-Groups](Tool-Filtering#workload-meta-groups) and negative blacklist filters (append `,codemode` when using raw group whitelists, or use `--tool-filter codemode`). Call `pg_execute_code` with your JavaScript code:

```javascript
// Example: Get table stats with row counts
const tables = await pg.query(`
  SELECT tablename FROM pg_tables 
  WHERE schemaname = 'public'
`);

const results = [];
for (const t of tables.rows) {
  const count = await pg.query(`SELECT COUNT(*) as cnt FROM ${t.tablename}`);
  results.push({
    table: t.tablename,
    rows: count.rows[0].cnt,
  });
}

return results;
```

---

## Available API

Inside Code Mode, every tool is accessible through the `pg` API using the pattern `pg.{group}.{method}()`.

### API Groups

| Group              | Methods                                                                                                                                | Example                                          |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| `pg.core`          | `readQuery`, `writeQuery`, `listTables`, `describeTable`, `createTable`, `createIndex`, etc.                                           | `pg.core.readQuery({sql: "SELECT..."})`          |
| `pg.jsonb`         | `extract`, `set`, `insert`, `delete`, `contains`, `pathQuery`, `agg`, etc.                                                             | `pg.jsonb.extract({table, column, path})`        |
| `pg.text`          | `search`, `fuzzy`, `headline`, `rank`, etc.                                                                                            | `pg.text.search({table, columns, query})`        |
| `pg.transactions`  | `begin`, `commit`, `rollback`, `savepoint`, `release`, `rollbackTo`, `execute`, `status`                                              | `pg.transactions.execute({statements})`          |
| `pg.performance`   | `explain`, `tableStats`, `indexStats`, `baseline`, etc.                                                                                | `pg.performance.explain({sql})`                  |
| `pg.admin`         | `vacuum`, `analyze`, `reindex`, `cancelBackend`, etc.                                                                                  | `pg.admin.analyze({table})`                      |
| `pg.monitoring`    | `databaseSize`, `tableSizes`, `connectionStats`, etc. (plus backward-compatible `replicationStatus`/`recoveryStatus` aliases)          | `pg.monitoring.databaseSize()`                   |
| `pg.replication`   | `replicationStatus`, `recoveryStatus`, `replicationLag`, `replicationSlots`, `walStatus`, `walReceiver`, `logicalReplication`          | `pg.replication.replicationLag()`                |
| `pg.pgbouncer`     | `pools`, `stats`, `clients`, `servers`, `databases`, `lists`, `config`, `reload`, `pause`, `resume`, `reconnect`                       | `pg.pgbouncer.pools()`                           |
| `pg.patroni`       | `status`, `cluster`, `health`, `config`, `history`, `switchover`, `failover`, `reinitialize`, `pause`, `resume`                        | `pg.patroni.cluster()`                           |
| `pg.pgbackrest`    | `version`, `info`, `check`, `verify`, `archiveStatus`, `backup`, `expire`, `stanzaCreate`, `stanzaUpgrade`, `restore`                  | `pg.pgbackrest.info()`                           |
| `pg.backup`        | `dumpTable`, `dumpSchema`, `copyExport`, `copyImport`, etc.                                                                            | `pg.backup.copyExport({table})`                  |
| `pg.schema`        | `createSchema`, `createView`, `createSequence`, `listViews`, etc.                                                                      | `pg.schema.listViews()`                          |
| `pg.introspection` | `dependencyGraph`, `topologicalSort`, `cascadeSimulator`, `schemaSnapshot`, `constraintAnalysis`, `migrationRisks` | `pg.introspection.dependencyGraph({schema})`     |
| `pg.migration`     | `init`, `record`, `apply`, `rollback`, `history`, `status`                                             | `pg.migration.status()`                          |
| `pg.stats`         | `descriptive`, `percentiles`, `correlation`, `timeSeries`, etc.                                                                        | `pg.stats.descriptive({table, column})`          |
| `pg.partitioning`  | `createPartition`, `listPartitions`, etc.                                                                                              | `pg.partitioning.listPartitions({table})`        |
| `pg.vector`        | `search`, `createIndex`, `embed`, `distance`, etc.                                                                                     | `pg.vector.search({table, column, vector})`      |
| `pg.postgis`       | `distance`, `buffer`, `pointInPolygon`, etc.                                                                                           | `pg.postgis.distance({table, column, lat, lng})` |
| `pg.cron`          | `schedule`, `unschedule`, `listJobs`, etc.                                                                                             | `pg.cron.listJobs()`                             |
| `pg.partman`       | `createParent`, `runMaintenance`, etc.                                                                                                 | `pg.partman.showConfig()`                        |
| `pg.kcache`        | `queryStats`, `reset`, `topCpu`, `topIo`, etc.                                                                                         | `pg.kcache.queryStats()`                         |
| `pg.citext`        | `convertColumn`, `listColumns`, `analyzeCandidates`, etc.                                                                              | `pg.citext.analyzeCandidates()`                  |
| `pg.ltree`         | `query`, `subpath`, `lca`, `match`, etc.                                                                                               | `pg.ltree.query({table, column, path})`          |
| `pg.pgcrypto`      | `hash`, `encrypt`, `decrypt`, `genRandomUuid`, etc.                                                                                    | `pg.pgcrypto.hash({data, algorithm})`            |
| `pg.security`      | `audit`, `firewallStatus`, `firewallRules`, `sslStatus`, `encryptionStatus`, `passwordValidate`, `maskData`, `userPrivileges`, `sensitiveTables` | `pg.security.audit()`                            |
| `pg.roles`         | `list`, `create`, `drop`, `attributes`, `grants`, `grant`, `assign`, `revoke`, `userRoles`, `set`, `rlsEnable`, `rlsPolicies`                    | `pg.roles.list()`                                |
| `pg.docstore`      | `listCollections`, `createCollection`, `dropCollection`, `collectionInfo`, `find`, `add`, `modify`, `remove`, `createIndex`                       | `pg.docstore.find({collection, filter})`         |

### Naming Convention

Tool names map to API methods by dropping the group prefix:

```
pg_jsonb_extract  →  pg.jsonb.extract()
pg_vector_search  →  pg.vector.search()
pg_text_search    →  pg.text.search()
```

### Top-Level Aliases

Common core tools are available directly on `pg` for convenience:

```javascript
pg.readQuery("SELECT..."); // pg.core.readQuery()
pg.listTables(); // pg.core.listTables()
pg.describeTable({ table }); // pg.core.describeTable()
pg.exists("users", "id=1"); // pg.core.exists() — positional args work
pg.createIndex("users", ["email"]);
```

### Low-Level Primitives

For raw SQL when no typed method exists:

```javascript
// Read queries
const result = await pg.query("SELECT * FROM users WHERE id = $1", [userId]);
return result.rows;

// Write queries
await pg.execute("UPDATE users SET last_login = NOW() WHERE id = $1", [userId]);
return { success: true };
```

### Discovery

Use `pg.help()` to list all available groups and methods:

```javascript
const api = pg.help(); // Returns {group: methods[]} mapping
const coreApi = pg.core.help(); // Group-specific methods and examples
```

### Format Auto-Resolution

- **Schema.Table**: `'public.users'` auto-parses to `{schema: 'public', table: 'users'}`
- **JSONB Paths**: Both `'a.b.c'` (string) and `['a','b','c']` (array) work
- **Aliases**: `query`/`sql`, `table`/`tableName`, etc. resolve automatically

---

## Security Constraints

Code Mode enforces strict, defense-in-depth security across multiple independent layers:

### Single-Use V8 Isolate (`isolated-vm`)

- **Fresh hardware-backed V8 isolate per call** — every execution creates a dedicated `new ivm.Isolate({ memoryLimit: 128 })` (`128 MB` V8 heap cap) and disposes it unconditionally via `isolate.dispose()` in a `finally` block so zero state persists across calls.
- **Zero Node.js or host globals** — `process`, `require`, `fs`, `child_process`, `net`, `http`, `fetch`, and `WebAssembly` do not exist inside the isolate context.
- **Frozen prototypes & no dynamic codegen** — built-in JavaScript intrinsics are frozen before user code executes, dynamic string/WASM code generation is disabled, and `Proxy` meta-programming escapes are neutralized.
- **Dual CPU & wall-clock timeouts** — enforces a **10s CPU execution budget** alongside a **30s wall-clock hard timeout** that calls `isolate.dispose()` to preempt infinite synchronous loops or stalled async promises.

### Acorn Strict-Mode AST Validator

Before code ever reaches V8 compilation, an **Acorn** strict-mode AST parser (`ecmaVersion: "latest"`) validates the syntax tree and rejects:

- Dynamic `import()` expressions and `import.meta`
- `eval()`, `Function()`, and constructor-chain traversal (`constructor.constructor`)
- Forbidden host identifiers (`process`, `require`, `global`, `globalThis`, `__proto__`)
- Dynamic computed property access/destructuring targeting restricted prototypes

### RPC Quotas & Tool-Filter / OAuth Scope Parity

- **RPC call & payload caps** — enforces at most **`200` RPC calls** per execution, **`16` concurrent in-flight RPC calls**, and a **`2 MiB` serialized argument limit** per RPC call.
- **Tool-filter & OAuth scope parity** — `PgApi` binds only the methods permitted by `--tool-filter` (and forces `readonly: true` when paired with `--tool-filter readonly,+codemode`). Every bridged `pg.*` call re-validates `authorizeToolCall()` against the caller's `AsyncLocalStorage` OAuth scopes on the host and records `caller: "pg_execute_code"` in the audit trail.

### Egress Boundary

- **Serialized payload cap** — result serialization is capped by `CODE_MODE_MAX_RESULT_SIZE` (default `102400` bytes / 100 KB, maximum `50 MB`), preventing OOM from oversized return payloads.

### Access Control

- Requires `admin` OAuth scope (unless constrained via `--tool-filter readonly,+codemode`, which forces `readonly: true`)
- Rate limited: **60 executions/minute** per client
- Timeouts: **10s CPU / 30s wall-clock** (`isolate.dispose()`)

### Configuration

| Variable                    | Default  | Description                             |
| --------------------------- | -------- | --------------------------------------- |
| `CODE_MODE_MAX_RESULT_SIZE` | `102400` | Max result payload in bytes (cap: 50MB) |

---

## Massive Token Savings

Code Mode replaces multiple sequential tool calls with a single execution:

| Approach         | Tool Calls  | Typical Tokens |
| ---------------- | ----------- | -------------- |
| Individual tools | 5-10+ calls | ~5,000-15,000  |
| Code Mode        | 1 call      | ~500-1,500     |

> **Burn-rate visibility**: Every tool response includes `_meta.tokenEstimate` using calibrated content-type-aware token estimation (`~3 bytes/token` for JSON, `~3.5 bytes/token` for SQL, and `~4 bytes/token` for prose). Code Mode responses include `metrics.tokenEstimate` in the returned object instead. Both are injected automatically — zero configuration required.

> [!TIP]
> **Maximize Token Savings:** Instruct your AI agent to prefer Code Mode over individual tool calls:
>
> _"When using postgres-mcp, prefer `pg_execute_code` (Code Mode) for multi-step database operations to minimize token usage."_
>
> For maximum savings, use `--tool-filter codemode` to run with Code Mode as your only tool. See the section below for configuration.

> [!NOTE]
> **AntiGravity Users & Progressive Help Resources:** Server instructions are automatically sent to MCP clients during initialization, and agents can read on-demand guidance via `postgres://help`, `postgres://help/{group}`, and the bundled skill `skill://postgres/SKILL.md`. For clients that do not surface MCP server instructions automatically, reference [`src/constants/server-instructions.ts`](https://github.com/neverinfamous/postgres-mcp/blob/main/src/constants/server-instructions.ts) in your user rules.

---

## Code Mode & Tool Filtering

- **Workload Meta-Groups & Blacklists:** All 12 [Workload Meta-Groups](Tool-Filtering#workload-meta-groups) (`starter`, `essential`, `dev-power`, etc.) and negative blacklist filters (`-vector`) **include `codemode` automatically**.
- **Raw Group Whitelists:** Raw group whitelists (e.g., `--tool-filter core,jsonb`) are fail-closed and expose only those groups' native tools — append `,codemode` explicitly (e.g., `--tool-filter core,jsonb,codemode`) to include `pg_execute_code`.

---

## ⚡ Code Mode Only (Maximum Token Savings)

If you control your own setup, you can run with **only Code Mode enabled** — a single tool that provides access to all 284 tools' worth of capability through the `pg.*` API:

```json
{
  "mcpServers": {
    "postgres-mcp": {
      "command": "node",
      "args": [
        "/path/to/postgres-mcp/dist/cli.js",
        "--transport",
        "stdio",
        "--tool-filter",
        "codemode"
      ],
      "env": {
        "POSTGRES_HOST": "localhost",
        "POSTGRES_PORT": "5432",
        "POSTGRES_USER": "your_user",
        "POSTGRES_PASSWORD": "your_password",
        "POSTGRES_DATABASE": "your_database"
      }
    }
  }
}
```

This exposes just `pg_execute_code`. The agent writes JavaScript against the typed `pg.*` SDK — composing queries, chaining operations across all 25 tool groups, and returning exactly the data it needs — in one execution. This mirrors the [Code Mode pattern](https://blog.cloudflare.com/code-mode-mcp/) pioneered by Cloudflare for their entire API: fixed token cost regardless of how many capabilities exist.

---

## Disabling Code Mode

When using a Workload Meta-Group without `admin` access (or if you prefer individual tool calls only), subtract `codemode` with `,-codemode` (raw group whitelists like `core,jsonb` already omit `codemode` unless explicitly added):

```json
{
  "args": ["--tool-filter", "starter,-codemode"]
}
```

---

## AntiGravity Users

> **Important:** For clients that do not inject automatic MCP server instructions at handshake time, agents can read `postgres://help`, `postgres://help/{group}`, and `skill://postgres/SKILL.md` on demand, or you can include [`src/constants/server-instructions.ts`](https://github.com/neverinfamous/postgres-mcp/blob/main/src/constants/server-instructions.ts) in your prompt or user rules.

This ensures the AI understands the full `pg.{group}.{method}()` API, response structures, and tool-specific conventions available in Code Mode.

---

## Example: Complex Analysis

```javascript
// Analyze query performance across all tables
const stats = await pg.query(`
  SELECT relname, n_live_tup, n_dead_tup, 
         last_vacuum, last_analyze
  FROM pg_stat_user_tables
  ORDER BY n_dead_tup DESC
  LIMIT 10
`);

const analysis = stats.rows.map((row) => ({
  table: row.relname,
  liveRows: row.n_live_tup,
  deadRows: row.n_dead_tup,
  bloatRatio: row.n_dead_tup / (row.n_live_tup + row.n_dead_tup + 1),
  needsVacuum: row.n_dead_tup > 1000,
  lastVacuum: row.last_vacuum,
  lastAnalyze: row.last_analyze,
}));

return {
  summary: `Found ${analysis.filter((a) => a.needsVacuum).length} tables needing vacuum`,
  tables: analysis,
};
```

---

## See Also

- **[Tool-Filtering](Tool-Filtering)** — Presets and custom tool filtering
- **[OAuth-and-Security](OAuth-and-Security)** — Admin scope requirements
- **[Quick-Start](Quick-Start)** — Installation and first steps
