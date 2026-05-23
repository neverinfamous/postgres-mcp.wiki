# Code Mode

**Code Mode** (`pg_execute_code`) is a revolutionary approach that provides access to all 278 tools through a secure, true V8 isolate (`worker_threads`), eliminating the massive token overhead of multi-step tool calls. It dramatically reduces token usage (up to 90%) and is included by default in all presets.

Instead of spending thousands of tokens on back-and-forth tool calls, AI agents use a single execution to reason faster. Code executes in a **production-ready V8 isolate sandbox** (worker thread) using MessagePort RPC with multiple layers of security. All `pg.*` API calls execute against the database within the sandbox, providing:

- **Static & Runtime Isolation** — blocked patterns include `require()`, `process`, `eval()`, and filesystem access
- **Resource Limits** — strict V8 heap allocations and isolated event loops
- **Rate limiting** — 60 executions per minute per client
- **Hard timeouts** — configurable execution limit (default 30s)
- **Full API access** — all 25 tool groups are available via `pg.*` (e.g., `pg.core.readQuery()`, `pg.jsonb.extract()`, `pg.introspection.dependencyGraph()`)
- **Requires `admin` OAuth scope** — execution is logged for audit

---

## When to Use

Prefer Code Mode when a task requires:

- **3+ sequential tool calls** — batch them into one execution
- **Conditional branching** — make decisions based on query results
- **Data transformation** — process and aggregate across multiple tables
- **Complex orchestrations** — loops, error handling, and multi-step workflows

---

## Basic Usage

Code Mode is included in all tool filtering presets by default. To use it, call `pg_execute_code` with your JavaScript code:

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
| `pg.monitoring`    | `databaseSize`, `tableSizes`, `connectionStats`, etc.                                                                                  | `pg.monitoring.databaseSize()`                   |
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

Code Mode enforces strict, defense-in-depth security across multiple layers:

### V8 Engine Restrictions

- **`codeGeneration: { strings: false, wasm: false }`** — V8 engine-level flag that prevents `eval()` and `Function()` construction from strings, blocking dynamic code generation entirely
- **Frozen prototypes** — all built-in prototypes (Object, Function, Array, Error, Map, Set, Promise, Date, ArrayBuffer, DataView, typed arrays, JSON, Math) frozen inside the vm context to prevent dynamic constructor chain escapes (e.g., `Error()['con'+'structor']['con'+'structor']('return process')()`)
- **Proxy nullified** — `Proxy` constructor set to `undefined` in the sandbox to prevent meta-object protocol abuse

### Blocked Operations (18 Static Patterns)

- `require()`, `import()` — No module imports
- `eval()`, `Function()` — No dynamic code execution (also blocked at V8 level)
- `process`, `global`, `globalThis` — No runtime access
- `constructor.constructor`, `['constructor']` — No constructor chain traversal
- `__proto__` — No prototype pollution
- `Reflect.*`, `Symbol.*`, `new Proxy()` — No meta-programming
- `child_process`, `fs.*`, `net.*`, `http.*`, `https.*` — No filesystem/network access

### Egress Boundary

- **Streaming enforcement** — result serialization is aborted mid-flight when the output exceeds the configurable `CODE_MODE_MAX_RESULT_SIZE` (default 100KB, max 50MB), preventing OOM from materializing oversized payloads before checking their size
- Configure via `CODE_MODE_MAX_RESULT_SIZE` env var (bytes)

### RPC Allowlist

- **Host-side validation** — every RPC call from the worker is validated against the serialized method bindings, rejecting any `group.method` that wasn't in the original API surface

### Access Control

- Requires `admin` OAuth scope
- Rate limited: **60 executions/minute**
- Hard timeout: **30s** (configurable)

### Configuration

| Variable                    | Default    | Description                                          |
| --------------------------- | ---------- | ---------------------------------------------------- |
| `CODEMODE_ISOLATION`        | `worker`   | Isolation mode: `worker` (V8 isolate) or `vm`       |
| `CODE_MODE_MAX_RESULT_SIZE` | `102400`   | Max result payload in bytes (cap: 50MB)              |

Set `CODEMODE_ISOLATION=vm` to fall back to the in-process `vm` module sandbox if needed.

---

## Massive Token Savings

Code Mode replaces multiple sequential tool calls with a single execution:

| Approach         | Tool Calls  | Typical Tokens |
| ---------------- | ----------- | -------------- |
| Individual tools | 5-10+ calls | ~5,000-15,000  |
| Code Mode        | 1 call      | ~500-1,500     |

> **Burn-rate visibility**: Every tool response includes `_meta.tokenEstimate` in its `content[].text` payload (byte length ÷ 4, rounded). Code Mode responses include `metrics.tokenEstimate` in the returned object instead. Both are injected automatically — zero configuration required.

> [!TIP]
> **Maximize Token Savings:** Instruct your AI agent to prefer Code Mode over individual tool calls:
>
> _"When using postgres-mcp, prefer `pg_execute_code` (Code Mode) for multi-step database operations to minimize token usage."_
>
> For maximum savings, use `--tool-filter codemode` to run with Code Mode as your only tool. See the section below for configuration.

> [!NOTE]
> **AntiGravity Users:** Server instructions are automatically sent to MCP clients during initialization. However, AntiGravity does not currently support MCP server instructions. For optimal Code Mode usage in AntiGravity, manually provide the contents of [`ServerInstructions.ts`](https://github.com/neverinfamous/postgres-mcp/blob/main/src/constants/ServerInstructions.ts) to the agent in your prompt or user rules.

---

## Included by Default

Code Mode (`codemode` group) is **automatically included in all tool groups**. You never need to add it manually — it's available whenever you filter by group.

---

## ⚡ Code Mode Only (Maximum Token Savings)

If you control your own setup, you can run with **only Code Mode enabled** — a single tool that provides access to all 278 tools' worth of capability through the `pg.*` API:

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

If you don't have admin access or prefer individual tool calls:

```json
{
  "args": ["--tool-filter", "core,jsonb,-codemode"]
}
```

---

## AntiGravity Users

> **Important:** AntiGravity does not currently support automatic MCP server instructions.

For optimal Code Mode usage in AntiGravity, manually provide the contents of [`src/constants/ServerInstructions.ts`](https://github.com/neverinfamous/postgres-mcp/blob/main/src/constants/ServerInstructions.ts) to the agent in your prompt or user rules.

This ensures the AI understands the full `pg.{group}.{method}()` API, response structures, and tool-specific gotchas available in Code Mode.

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
