# Resources and Prompts

postgres-mcp provides **25 MCP Resources** (plus `ResourceTemplate` URIs and SEP-2640 `skill://` skills) for real-time database and server state, and **25 AI-powered Prompts** for guided workflows.

---

## MCP Resources (25)

Resources provide instant snapshots of database state without writing queries. AI assistants read these automatically to understand your database context.

### Core Resources

| Resource         | URI                       | Description                                        |
| ---------------- | ------------------------- | -------------------------------------------------- |
| **Schema**       | `postgres://schema`       | Full database schema with tables, columns, indexes |
| **Tables**       | `postgres://tables`       | Table listing with sizes and row counts            |
| **Settings**     | `postgres://settings`     | PostgreSQL configuration parameters                |
| **Statistics**   | `postgres://stats`        | Database statistics with stale detection           |
| **Activity**     | `postgres://activity`     | Current connections and active queries             |
| **Pool**         | `postgres://pool`         | Connection pool status                             |
| **Capabilities** | `postgres://capabilities` | Server version, extensions, tool categories        |

### Health & Monitoring

| Resource        | URI                      | Description                           |
| --------------- | ------------------------ | ------------------------------------- |
| **Health**      | `postgres://health`      | Comprehensive database health status  |
| **Performance** | `postgres://performance` | pg_stat_statements query metrics      |
| **Indexes**     | `postgres://indexes`     | Index usage with unused detection     |
| **Replication** | `postgres://replication` | Replication status and lag monitoring |
| **Vacuum**      | `postgres://vacuum`      | Vacuum stats and wraparound warnings  |
| **Locks**       | `postgres://locks`       | Lock contention detection             |

### Extension Resources

| Resource       | URI                     | Description                                   |
| -------------- | ----------------------- | --------------------------------------------- |
| **Cron**       | `postgres://cron`       | pg_cron job status and execution history      |
| **Partman**    | `postgres://partman`    | pg_partman partition configuration and health |
| **Kcache**     | `postgres://kcache`     | pg_stat_kcache CPU/I/O metrics summary        |
| **Vector**     | `postgres://vector`     | pgvector columns, indexes, recommendations    |
| **PostGIS**    | `postgres://postgis`    | PostGIS spatial columns and index status      |
| **Crypto**     | `postgres://crypto`     | pgcrypto availability and security tips       |
| **Extensions** | `postgres://extensions` | Extension inventory with recommendations      |

### Server, Observability & Data Resources

| Resource     | URI                  | Description                                                                             |
| ------------ | -------------------- | --------------------------------------------------------------------------------------- |
| **Insights** | `postgres://insights`| AI-appended business insight memo                                                       |
| **Audit**    | `postgres://audit`   | Audit trail with token summary and top tools                                            |
| **Metrics**  | `postgres://metrics` | Per-tool latency percentiles (p50/p95/p99), error categories, token estimates, and resource read bytes |
| **Help**     | `postgres://help`    | Static filter-aware JSON directory of enabled tool groups, help topics, and workflows   |
| **Docstore** | `postgres://docstore`| JSONB document collection overview                                                      |

---

## Dynamic Resource Templates (2)

Parameterized `ResourceTemplate` URIs allow on-demand inspection of specific tool groups or tables without exposing bulky static payloads up front.

| Template     | URI Template              | Description                                                                                                                                           |
| ------------ | ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Group Help** | `postgres://help/{group}` | Group-specific help, workflow examples, and common pitfalls (including `postgres://help/gotchas` across all enabled groups).                          |
| **Table Info** | `postgres://table/{name}` | On-demand table metadata (`<table>` or `<schema>.<table>`), enforcing the same granular OAuth scopes (`read`, `db:<name>`, `schema:<name>`, `table:<schema>:<table>`) as `pg_describe_table`. |

---

## Bundled Agent Skills (SEP-2640)

postgres-mcp bundles **3 curated agent skills** exposed via MCP `skills/list`, `skills/get`, and `skill://<name>/SKILL.md` resources (requiring OAuth `read` scope when authentication is enabled):

| Skill           | Resource URI                        | Description                                                                 |
| --------------- | ----------------------------------- | --------------------------------------------------------------------------- |
| `postgres`      | `skill://postgres/SKILL.md`         | Production PostgreSQL 17–19 query, indexing, JSONB, pgvector, and safety guidelines |
| `opentelemetry` | `skill://opentelemetry/SKILL.md`    | OpenTelemetry distributed tracing, metrics, and OTLP observability patterns |
| `datadog`       | `skill://datadog/SKILL.md`          | Datadog APM, metrics, log correlation, and PostgreSQL integration workflows |

---

## Resource Subscriptions & Caching Hints (SEP-2549)

### Live Subscriptions (`resources/subscribe`)

Stateful transports (`stdio` and stateful Streamable HTTP `/mcp`) advertise the `resources.subscribe` capability and emit `notifications/resources/updated` on state changes (omitted when running with `--stateless`):

- **Periodic Polling (`60s`):** `postgres://health` polls health state every 60 seconds when subscribed and notifies subscribers when health indicators change.
- **DDL-Triggered Notifications:** `postgres://schema`, `postgres://tables`, and `postgres://table/{name}` emit targeted, debounced update notifications immediately after schema-mutating DDL tool calls (`pg_create_table`, `pg_drop_table`, `pg_create_index`, `pg_migration_apply`, etc.).
- **Insights Notifications:** `postgres://insights` emits event-driven notifications whenever `pg_append_insight` updates the insights memo.

### Resource `cacheHint` Metadata (SEP-2549)

Resource definitions carry a `cacheHint` (`ttlMs`, `cacheScope`) and read results echo `ttlMs` and `cacheScope` so MCP clients can cache responses safely. Scope is fail-closed (`private` unless explicitly `public`):

| Resource / Template                            | `cacheScope` | `ttlMs`        | Rationale                                              |
| ---------------------------------------------- | ------------ | -------------- | ------------------------------------------------------ |
| `postgres://help`, `postgres://help/{group}`   | `public`     | `3600000` (1h) | Static documentation & group workflow guides           |
| `postgres://table/{name}`                      | `private`    | `60000` (60s)  | Schema metadata scoped to caller's OAuth authorization |
| `postgres://audit`, `postgres://metrics`       | `private`    | `0`            | Live telemetry and audit streams — never cache         |

---

## MCP Prompts (25)

Prompts provide step-by-step guidance for complex database tasks. Instead of figuring out which tools to use, invoke a prompt and follow its workflow.

### Query & Schema Design

| Prompt             | Description                                      | Required Groups |
| ------------------ | ------------------------------------------------ | --------------- |
| `pg_query_builder` | Construct queries with CTEs and window functions | core            |
| `pg_schema_design` | Design schemas with constraints and indexes      | core            |
| `pg_quick_query`   | Quick SQL query guidance for common operations   | core            |
| `pg_quick_schema`  | Quick reference for exploring database schema    | core            |
| `pg_migration`     | Generate migration scripts with rollback support | core            |

### Performance & Optimization

| Prompt                     | Description                                   | Required Groups               |
| -------------------------- | --------------------------------------------- | ----------------------------- |
| `pg_performance_analysis`  | Analyze queries with EXPLAIN and optimization | core, performance             |
| `pg_database_health_check` | Comprehensive database health assessment      | core, performance, monitoring |
| `pg_index_tuning`          | Index analysis and optimization workflow      | core, performance             |

### Administration

| Prompt               | Description                                 | Required Groups          |
| -------------------- | ------------------------------------------- | ------------------------ |
| `pg_backup_strategy` | Enterprise backup planning with RTO/RPO     | core, monitoring, backup |
| `pg_safe_restore_workflow` | 6-step safe restore playbook with `restoreAs` | backup                   |
| `pg_tool_index`      | Lazy hydration - compact index of all tools | any                      |

### Extension Setup Guides

| Prompt               | Description                                        | Required Groups |
| -------------------- | -------------------------------------------------- | --------------- |
| `pg_extension_setup` | General extension installation guide               | core            |
| `pg_setup_pgvector`  | Complete pgvector setup for semantic search        | core, vector    |
| `pg_setup_postgis`   | Complete PostGIS setup for geospatial operations   | core, postgis   |
| `pg_setup_pgcron`    | Complete pg_cron setup for job scheduling          | core            |
| `pg_setup_partman`   | Complete pg_partman setup for partition management | core, partman   |
| `pg_setup_kcache`    | Complete pg_stat_kcache setup for OS monitoring    | core, kcache    |
| `pg_setup_citext`    | Complete citext setup for case-insensitive text    | core, citext    |
| `pg_setup_ltree`     | Complete ltree setup for hierarchical data         | core, ltree     |
| `pg_setup_pgcrypto`  | Complete pgcrypto setup for cryptographic funcs    | core, pgcrypto  |
| `pg_setup_docstore`  | Complete docstore setup for document collections   | core, docstore  |
| `pg_setup_replication` | Streaming & logical replication inspection guide | core, replication |
| `pg_setup_pgbouncer` | Opt-in PgBouncer admin console configuration guide | core, pgbouncer |
| `pg_setup_patroni`   | Opt-in Patroni HA REST API configuration guide     | core, patroni   |
| `pg_setup_pgbackrest`| Opt-in pgBackRest CLI backup & PITR setup guide    | core, pgbackrest|

---

## Using Prompts

Prompts are accessed through your MCP client's prompt interface. When invoked:

1. The prompt provides context and asks clarifying questions
2. You answer based on your use case
3. The prompt guides you through the workflow step-by-step
4. Tools are called automatically as needed

### Example: Database Health Check

Invoke `pg_database_health_check` to:

- Analyze table bloat and vacuum status
- Check index usage and missing indexes
- Review connection pool health
- Identify slow queries
- Get actionable recommendations

---



## Related

- **[Extension-Overview](Extension-Overview)** - Extension-specific resources
- **[Tool-Filtering](Tool-Filtering)** - Configure tool presets
