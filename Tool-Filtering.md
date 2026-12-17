# Tool Filtering

AI IDEs like Cursor have tool limits. With 320 tools available, you **must** use tool filtering to stay within your IDE's limits.

> **⭐ Code Mode** (`--tool-filter codemode`) is the recommended configuration — it exposes `pg_execute_code`, a secure `isolated-vm` V8 isolate providing access to all 320 tools' worth of capability with up to 90% token savings. See [Workload Meta-Groups](#workload-meta-groups) for curated bundles.

---

## How It Works

The `--tool-filter` argument accepts **groups** or **tool names**. Mix and match freely.

```bash
# Recommended
--tool-filter codemode

# Combine groups
--tool-filter core,jsonb,transactions

# Extend a group with specific tools
--tool-filter core,+pg_stat_statements

# Remove specific tools from a group
--tool-filter core,-pg_drop_table
```

---

## Tool Groups (29 Available)

> [!IMPORTANT]
> **Fail-Closed Whitelist Behavior (v4.0.0+):** Raw group whitelists (e.g., `--tool-filter core` or `--tool-filter core,jsonb`) include **only** their native member tools — append `,codemode` explicitly to include `pg_execute_code`. All 13 [Workload Meta-Groups](#workload-meta-groups) and negative blacklist filters (e.g., `--tool-filter -vector`) include `codemode` by default (append `,-codemode` to exclude it).

| Group           | Tools | Description                                                           |
| --------------- | ----- | --------------------------------------------------------------------- |
| `codemode`      | 1     | Code Mode (sandboxed code execution) 🌟 **Recommended**               |
| `core`          | 24    | Read/write queries, cursor/streaming, OCC versioning, tables, indexes |
| `transactions`  | 8     | BEGIN, COMMIT, ROLLBACK, savepoints, status                           |
| `jsonb`         | 20    | JSONB manipulation, queries, and pretty-print                         |
| `text`          | 13    | Full-text search, fuzzy matching                                      |
| `performance`   | 24    | EXPLAIN, query analysis, optimization, diagnostics, anomaly detection |
| `admin`         | 13    | VACUUM, ANALYZE, REINDEX, insights, server_config, audit_search       |
| `monitoring`    | 9     | Database sizes, connections, settings, health, capacity planning      |
| `replication`   | 7     | Physical & logical replication status, lag, slots, WAL, WAL receiver  |
| `backup`        | 12    | pg_dump, COPY, restore, audit backups                                 |
| `schema`        | 12    | Schemas, views, sequences, functions, triggers                        |
| `introspection` | 6     | Dependency graphs, cascade simulation, schema analysis                |
| `migration`     | 6     | Schema migration tracking and management                              |
| `partitioning`  | 6     | Native partition management                                           |
| `stats`         | 19    | Statistical analysis, window functions, outlier detection             |
| `vector`        | 16    | pgvector (AI/ML similarity search)                                    |
| `postgis`       | 15    | PostGIS (geospatial)                                                  |
| `cron`          | 8     | pg_cron (job scheduling)                                              |
| `partman`       | 10    | pg_partman (auto-partitioning)                                        |
| `kcache`        | 7     | pg_stat_kcache (OS-level stats)                                       |
| `citext`        | 6     | citext (case-insensitive text)                                        |
| `ltree`         | 8     | ltree (hierarchical data)                                             |
| `pgcrypto`      | 9     | pgcrypto (encryption, UUIDs)                                          |
| `security`      | 9     | Security auditing, SSL, firewall, data masking, privilege analysis    |
| `roles`         | 12    | Role management, privileges, membership, RLS                         |
| `docstore`      | 9     | JSONB document collections (NoSQL-style CRUD, indexing)               |
| `pgbouncer`     | 11    | Opt-in PgBouncer admin console inspection & graceful pool control     |
| `patroni`       | 10    | Opt-in Patroni HA REST API status, health, switchover & failover      |
| `pgbackrest`    | 10    | Opt-in pgBackRest CLI backup info, check, verify & guarded restore    |

---

## Workload Meta-Groups

Meta-groups expand into curated multi-group bundles (each `<= 70` tools including `codemode`) tailored to common workflows:

| Meta-Group | Included Groups | Tools |
| :--- | :--- | :--- |
| `starter` | `core`, `transactions`, `jsonb`, `schema`, `codemode` | 65 |
| `essential` | `core`, `transactions`, `codemode` | 33 |
| `dev-power` | `core`, `schema`, `transactions`, `text`, `introspection`, `codemode` | 64 |
| `dev-analytics` | `core`, `stats`, `performance`, `codemode` | 68 |
| `ai-data` | `core`, `jsonb`, `docstore`, `text`, `codemode` | 67 |
| `ai-vector` | `core`, `vector`, `text`, `codemode` | 54 |
| `ai-spatial` | `core`, `postgis`, `transactions`, `codemode` | 48 |
| `dba-monitor` | `core`, `monitoring`, `performance`, `kcache`, `codemode` | 65 |
| `dba-manage` | `core`, `admin`, `backup`, `partitioning`, `cron`, `codemode` | 64 |
| `dba-secure` | `core`, `security`, `roles`, `pgcrypto`, `codemode` | 55 |
| `dba-schema` | `core`, `schema`, `introspection`, `migration`, `partman`, `codemode` | 59 |
| `extensions` | `vector`, `postgis`, `kcache`, `citext`, `ltree`, `pgcrypto`, `codemode` | 62 |
| `ecosystem` | `pgbouncer`, `patroni`, `pgbackrest`, `replication`, `codemode` | 39 |

```bash
# Example: enable DBA security bundle without pgcrypto
--tool-filter dba-secure,-pgcrypto
```

---

## Syntax Reference

| Prefix   | Target     | Example          | Effect                                                                                                  |
| -------- | ---------- | ---------------- | ------------------------------------------------------------------------------------------------------- |
| _(none)_ | Group      | `core`           | **Whitelist Mode:** Enable ONLY this group's native tools (append `,codemode` to include Code Mode)     |
| _(none)_ | Meta-Group | `starter`        | **Meta-Group Mode:** Enable all groups in the bundle (includes `codemode` automatically)                |
| _(none)_ | Preset     | `readonly`       | **Built-in Preset (`190` tools):** Enable all read-scoped tools (forces `readonly: true` in Code Mode if paired with `+codemode`) |
| _(none)_ | Preset     | `all`            | **Built-in Preset (`320` tools):** Enable all 320 tools across all 29 groups                            |
| _(none)_ | Tool       | `pg_read_query`  | **Whitelist Mode:** Enable ONLY this tool                                                               |
| `+`      | Group      | `+vector`        | Add tools from this group to current set                                                                |
| `-`      | Group      | `-admin`         | Remove tools in this group from current set                                                             |
| `+`      | Tool       | `+pg_explain`    | Add one specific tool                                                                                   |
| `-`      | Tool       | `-pg_drop_table` | Remove one specific tool                                                                                |

### Custom Tool Selection

You can list individual tool names (without `+` prefix) to create a fully custom whitelist — only the tools you specify will be enabled:

```bash
# Enable exactly 3 tools (whitelist mode)
--tool-filter "pg_read_query,pg_write_query,pg_list_tables"

# Mix tools from different groups
--tool-filter "pg_read_query,pg_explain,pg_vector_search"

# Combine a group with specific tools
--tool-filter "core,+pg_vector_search,+pg_fuzzy_match"
```

This is useful for scripted or automated clients that need a minimal, precise set of capabilities.

---

## Common Configurations

### Recommended (1 tool)

Code Mode connects securely to an `isolated-vm` V8 isolate and lets the AI use all 284 API boundaries context-free:

```json
{
  "args": ["--tool-filter", "codemode"]
}
```

### Granular AI Data Analysis (34 tools)

Use JSONB and text groups exclusively along with Code Mode:

```json
{
  "args": ["--tool-filter", "jsonb,text,codemode"]
}
```

### Non-Admin Users (No Code Mode)

If you don't have admin access or prefer individual tool calls (Code Mode requires `admin` scope unless paired with `readonly,+codemode`):

```json
{
  "args": ["--tool-filter", "starter,-codemode"]
}
```

---

## Architecture Note

If you start with a negative filter (e.g., `-extensions`), the system assumes you want all tools enabled first (including `codemode`), then subtracts. This is permitted but exposes a much larger tool surface than whitelisting or using a workload meta-group, and is generally not recommended for LLMs with IDE tool limits.

---

## Related

- **[Code-Mode](Code-Mode)** - Full Code Mode documentation
- **[Quick-Start](Quick-Start)** - Installation and first steps
