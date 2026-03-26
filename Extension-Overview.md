# Extension Overview

postgres-mcp supports 8 PostgreSQL extensions, providing 79 specialized tools for advanced database operations.

> **Note:** Extension tool counts include `create_extension` helpers but exclude Code Mode; the Tool Groups table adds +1 per group for Code Mode.

---

## Supported Extensions

| Extension          | Tools | Purpose                        | Documentation                                                                  |
| ------------------ | ----- | ------------------------------ | ------------------------------------------------------------------------------ |
| **pgvector**       | 16    | AI/ML vector similarity search | [Vector & AI Extensions](Vector-and-AI-Extensions)                             |
| **pgcrypto**       | 9     | Encryption, hashing, UUIDs     | [Vector & AI Extensions](Vector-and-AI-Extensions)                             |
| **PostGIS**        | 15    | Geospatial operations          | [Spatial & Hierarchy Extensions](Spatial-and-Hierarchy-Extensions)             |
| **ltree**          | 8     | Hierarchical tree data         | [Spatial & Hierarchy Extensions](Spatial-and-Hierarchy-Extensions)             |
| **pg_cron**        | 8     | Job scheduling                 | [Scheduling & Partitioning Extensions](Scheduling-and-Partitioning-Extensions) |
| **pg_partman**     | 10    | Automated partition management | [Scheduling & Partitioning Extensions](Scheduling-and-Partitioning-Extensions) |
| **pg_stat_kcache** | 7     | OS-level CPU/memory/IO stats   | [Scheduling & Partitioning Extensions](Scheduling-and-Partitioning-Extensions) |
| **citext**         | 6     | Case-insensitive text          | [Scheduling & Partitioning Extensions](Scheduling-and-Partitioning-Extensions) |

---

## Extension Detection

postgres-mcp automatically detects installed extensions. Tools for missing extensions will:

1. **Return structured errors** — `{success: false, error: "...", suggestion: "..."}` with clear context
2. **Suggest installation** — Actionable guidance on how to install the extension
3. **Never throw exceptions** — Graceful degradation; agents always receive a parseable response

---

## Quick Reference by Use Case

### AI/ML Workloads

Combine the vector and crypto groups:

```bash
--tool-filter vector,pgcrypto
```

### Geospatial Applications

Combine the postgis and ltree groups:

```bash
--tool-filter postgis,ltree
```

### Scheduled Jobs & Partitioning

Combine the cron and partman groups:

```bash
--tool-filter cron,partman
```

### Performance Monitoring

Combine the kcache and performance groups:

```bash
--tool-filter kcache,performance
```

---

## Installing Extensions

Most extensions require superuser privileges:

```sql
-- AI/ML
CREATE EXTENSION IF NOT EXISTS vector;
CREATE EXTENSION IF NOT EXISTS pgcrypto;

-- Geospatial
CREATE EXTENSION IF NOT EXISTS postgis;
CREATE EXTENSION IF NOT EXISTS ltree;

-- Scheduling
CREATE EXTENSION IF NOT EXISTS pg_cron;
CREATE EXTENSION IF NOT EXISTS pg_partman;

-- Performance
CREATE EXTENSION IF NOT EXISTS pg_stat_kcache;
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

-- Text
CREATE EXTENSION IF NOT EXISTS citext;
```

> **Note:** Some extensions (pg_cron, pg_stat_kcache) require `shared_preload_libraries` configuration and a server restart.

---

## Related Resources

Each extension has an associated MCP Resource for real-time status:

| Resource URI         | Description                                     |
| -------------------- | ----------------------------------------------- |
| `postgres://vector`  | pgvector columns, indexes, recommendations      |
| `postgres://postgis` | PostGIS spatial columns, index status           |
| `postgres://cron`    | pg_cron job status, execution history           |
| `postgres://partman` | pg_partman partition configuration, health      |
| `postgres://kcache`  | pg_stat_kcache CPU/IO metrics summary           |
| `postgres://crypto`  | pgcrypto availability, security recommendations |

See [Resources-and-Prompts](Resources-and-Prompts) for the complete resource list.

---

## Extension Documentation

- **[Vector-and-AI-Extensions](Vector-and-AI-Extensions)** - pgvector + pgcrypto
- **[Spatial-and-Hierarchy-Extensions](Spatial-and-Hierarchy-Extensions)** - PostGIS + ltree
- **[Scheduling-and-Partitioning-Extensions](Scheduling-and-Partitioning-Extensions)** - pg_cron, pg_partman, pg_stat_kcache, citext
