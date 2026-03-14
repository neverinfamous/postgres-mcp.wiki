# Tool Filtering

AI IDEs like Cursor have tool limits. With 232 tools available, you **must** use tool filtering to stay within your IDE's limits.

---

## How It Works

The `--tool-filter` argument accepts **shortcuts**, **groups**, or **tool names**. Mix and match freely.

```bash
# Use a preset
--tool-filter starter

# Combine groups
--tool-filter core,jsonb,transactions

# Extend a preset
--tool-filter starter,+text

# Remove specific tools
--tool-filter starter,-pg_drop_table
```

---

## Shortcuts (Predefined Bundles)

All shortcuts include **Code Mode** (`pg_execute_code`) by default. You can also run with **only Code Mode** via `--tool-filter codemode` — see [Code-Mode](Code-Mode) for details.

| Shortcut        | Tools  | Use Case                 | Includes                                               |
| --------------- | ------ | ------------------------ | ------------------------------------------------------ |
| `starter`       | **60** | 🌟 **Recommended**       | Core, transactions, JSONB, schema                      |
| `essential`     | 48     | Minimal footprint        | Core, transactions, JSONB                              |
| `dev-schema`    | 53     | Dev Schema & Migrations  | Core, transactions, schema, introspection, migration   |
| `dev-analytics` | 43     | Dev Analytics            | Core, transactions, stats, partitioning                |
| `ai-data`       | 61     | AI Data Analyst          | Core, JSONB, text, transactions                        |
| `ai-vector`     | 51     | AI/ML with pgvector      | Core, vector, transactions, partitioning               |
| `dba-monitor`   | 64     | DBA Monitoring           | Core, monitoring, performance, transactions            |
| `dba-schema`    | 45     | DBA Schema & Migrations  | Core, schema, introspection, migration                 |
| `dba-infra`     | 46     | DBA Infrastructure       | Core, admin, backup, partitioning                      |
| `dba-stats`     | 58     | DBA Stats                | Core, admin, monitoring, transactions, stats           |
| `geo`           | 44     | Geospatial Workloads     | Core, PostGIS, transactions                            |
| `base-ops`      | 51     | Operations Block         | Admin, monitoring, backup, partitioning, stats, citext |
| `ext-ai`        | 26     | Extension: AI/Security   | pgvector, pgcrypto                                     |
| `ext-geo`       | 24     | Extension: Spatial       | PostGIS, ltree                                         |
| `ext-schedule`  | 19     | Extension: Scheduling    | pg_cron, pg_partman                                    |
| `ext-perf`      | 32     | Extension: Perf/Analysis | pg_stat_kcache, performance                            |
| `codemode`      | 1      | Code Mode Only           | codemode (single tool, full API access)                |

---

## Tool Groups (22 Available)

All groups include Code Mode by default.

| Group           | Tools | Description                                                 |
| --------------- | ----- | ----------------------------------------------------------- |
| `core`          | 21    | Read/write queries, tables, indexes, convenience/drop tools |
| `transactions`  | 8     | BEGIN, COMMIT, ROLLBACK, savepoints                         |
| `jsonb`         | 20    | JSONB manipulation and queries                              |
| `text`          | 14    | Full-text search, fuzzy matching                            |
| `performance`   | 25    | EXPLAIN, query analysis, optimization, diagnostics, anomaly detection |
| `admin`         | 11    | VACUUM, ANALYZE, REINDEX                                    |
| `monitoring`    | 12    | Database sizes, connections, status                         |
| `backup`        | 10    | pg_dump, COPY, restore                                      |
| `schema`        | 13    | Schemas, views, sequences, functions, triggers              |
| `introspection` | 7     | Dependency graphs, cascade simulation, schema snapshots     |
| `migration`     | 7     | Schema migration tracking, deployment, status               |
| `partitioning`  | 7     | Native partition management                                 |
| `stats`         | 9     | Statistical analysis                                        |
| `vector`        | 17    | pgvector (AI/ML similarity search)                          |
| `postgis`       | 16    | PostGIS (geospatial)                                        |
| `cron`          | 9     | pg_cron (job scheduling)                                    |
| `partman`       | 11    | pg_partman (auto-partitioning)                              |
| `kcache`        | 8     | pg_stat_kcache (OS-level stats)                             |
| `citext`        | 7     | citext (case-insensitive text)                              |
| `ltree`         | 9     | ltree (hierarchical data)                                   |
| `pgcrypto`      | 10    | pgcrypto (encryption, UUIDs)                                |
| `codemode`      | 1     | Code Mode (sandboxed code execution)                        |

---

## Syntax Reference

| Prefix   | Target   | Example          | Effect                                        |
| -------- | -------- | ---------------- | --------------------------------------------- |
| _(none)_ | Shortcut | `starter`        | **Whitelist Mode:** Enable ONLY this shortcut |
| _(none)_ | Group    | `core`           | **Whitelist Mode:** Enable ONLY this group    |
| _(none)_ | Tool     | `pg_read_query`  | **Whitelist Mode:** Enable ONLY this tool     |
| `+`      | Group    | `+vector`        | Add tools from this group to current set      |
| `-`      | Group    | `-admin`         | Remove tools in this group from current set   |
| `+`      | Tool     | `+pg_explain`    | Add one specific tool                         |
| `-`      | Tool     | `-pg_drop_table` | Remove one specific tool                      |

### Custom Tool Selection

You can list individual tool names (without `+` prefix) to create a fully custom whitelist — only the tools you specify will be enabled:

```bash
# Enable exactly 3 tools (whitelist mode)
--tool-filter "pg_read_query,pg_write_query,pg_list_tables"

# Mix tools from different groups
--tool-filter "pg_read_query,pg_explain,pg_vector_search"

# Combine with a shortcut or group
--tool-filter "starter,+pg_vector_search,+pg_fuzzy_match"
```

This is useful for scripted or automated clients that need a minimal, precise set of capabilities.

---

## Common Configurations

### General Purpose (60 tools)

```json
{
  "args": ["--tool-filter", "starter"]
}
```

### AI/ML with Vector Search (51 tools)

```json
{
  "args": ["--tool-filter", "ai-vector"]
}
```

### Geospatial Workloads (44 tools)

```json
{
  "args": ["--tool-filter", "geo"]
}
```

### Starter + Full-Text Search (73 tools)

```json
{
  "args": ["--tool-filter", "starter,+text"]
}
```

### Non-Admin Users (No Code Mode)

If you don't have admin access or prefer individual tool calls:

```json
{
  "args": ["--tool-filter", "starter,-codemode"]
}
```

### Extension-Only (pg_cron + pgcrypto)

```json
{
  "args": ["--tool-filter", "cron,pgcrypto"]
}
```

---

## Excluding Code Mode

Code Mode requires the `admin` OAuth scope. To exclude it from any configuration:

```bash
--tool-filter starter,-codemode
--tool-filter cron,pgcrypto,-codemode
```

---

## Legacy Syntax

If you start with a negative filter (e.g., `-base,-extensions`), the system assumes you want all tools enabled first, then subtracts. This is still supported but not recommended.

---

## Related

- **[Code-Mode](Code-Mode)** - Full Code Mode documentation
- **[Quick-Start](Quick-Start)** - Installation and first steps
