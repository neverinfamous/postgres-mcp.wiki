# PostgreSQL MCP Server Wiki

_Status: Production/Stable_

[![GitHub](https://img.shields.io/badge/GitHub-neverinfamous/postgres--mcp-blue?logo=github)](https://github.com/neverinfamous/postgres-mcp)
![GitHub Release](https://img.shields.io/github/v/release/neverinfamous/postgres-mcp)
[![Docker Pulls](https://img.shields.io/docker/pulls/writenotenow/postgres-mcp)](https://hub.docker.com/r/writenotenow/postgres-mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
![Status](https://img.shields.io/badge/status-Production%2FStable-brightgreen)

---

> 🤖 **Can't find what you're looking for?** Try our [**AI-Powered Wiki Search**](https://search.adamic.tech) - Ask questions in natural language and get instant answers with source attribution.

---

## 🔍 Overview

The **PostgreSQL MCP Server** enables AI assistants (AntiGravity, Claude, Cursor, etc.) to interact with PostgreSQL databases through the Model Context Protocol (MCP SDK v2.5.0). It features schema introspection and migration tracking, deterministic error handling, connection pooling, Streamable HTTP transport (stateful & stateless), OAuth 2.1 authentication, `isolated-vm` Code Mode for token efficiency, flexible tool filtering with workload meta-groups, Prometheus & `SystemDb` SQLite observability, and support for 8 PostgreSQL extensions.

**320 specialized tools** · **25 resources + templates & bundled skills** · **25 AI-powered prompts**

---

## 📋 Wiki Navigation

### 🚀 Getting Started

- **[Quick-Start](Quick-Start)** - Installation, configuration, and first queries
- **[HTTP-Transport](HTTP-Transport)** - Streamable HTTP endpoints for remote access
- **[Tool-Filtering](Tool-Filtering)** - Stay within AI IDE tool limits and build filter lists
- **[Code-Mode](Code-Mode)** - 70-90% token reduction for multi-step operations
- **[Performance](Performance)** - Benchmarks, token estimation, streaming, and metrics
- **[Tool-Reference](Tool-Reference)** - Complete reference of all 320 tools by group

### 🔌 PostgreSQL Extensions

- **[Extension-Overview](Extension-Overview)** - Supported extensions and detection
- **[Vector-and-AI-Extensions](Vector-and-AI-Extensions)** - pgvector (16 tools) + pgcrypto (9 tools)
- **[Spatial-and-Hierarchy-Extensions](Spatial-and-Hierarchy-Extensions)** - PostGIS (15 tools) + ltree (8 tools)
- **[Scheduling-and-Partitioning-Extensions](Scheduling-and-Partitioning-Extensions)** - pg_cron, pg_partman, pg_stat_kcache, citext

### 🤖 AI Integration

- **[Resources-and-Prompts](Resources-and-Prompts)** - 25 MCP resources + 25 guided prompts

### 🔐 Enterprise Features

- **[OAuth-and-Security](OAuth-and-Security)** - OAuth 2.1, scopes, supply chain security
- **[Audit-Trail](Audit-Trail)** - SystemDb SQLite sidecar, pg_audit_search, JSONL logs, and DDL/data snapshots
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions

---

## 🎯 What Sets Us Apart

| Feature                                | Description                                                                                                                                                                                                                                                                                                  |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Code Mode (V8 Isolate)**             | **Massive Token Savings:** Execute complex, multi-step operations inside a hardware-isolated V8 isolate (`isolated-vm`). Stop burning tokens on back-and-forth tool calls and reduce your AI overhead by up to 90%.                                                                                                       |
| **Deterministic Error Handling**       | No more cryptic database errors causing AI hallucinations. We intercept and translate raw SQL exceptions into clear, actionable advice so your agent knows exactly how to recover without guessing.                                                                                                                                            |
| **284 Token-Optimized Tools**          | The largest PostgreSQL toolset on the MCP registry. Every query uses content-type-aware token estimation, cursor pagination, and smart dataset truncation, ensuring agents always see the big picture without blowing their context windows.                                                                                                            |
| **OAuth 2.1 + Granular Control**       | Real enterprise security. Authenticate via OAuth 2.1, isolate host paths via `ALLOWED_IO_ROOTS`, and control exactly who can read, write, or administer your database with precision scopes mapped down to the specific tool layer.                                                                                                                                                           |
| **Audit Trails & Semantic Diffing**    | Total accountability. Track what your AI does in a `SystemDb` SQLite sidecar (`pg_audit_search`) + JSONL logs, automatically snapshot schemas before mutations, and review semantic diffs before restoring data.                                                                                                                                                         |
| **25 Resources & 21 Prompts**          | Instant database meta-awareness. Agents read real-time health, performance, replication, and `postgres://metrics` telemetry, and invoke built-in prompt workflows for query tuning and schema design.                                                                                                                                                                               |
| **Introspection & Migrations**         | Prevent costly mistakes. Let your AI simulate the cascade impact of schema changes, safely order foreign-key updates, and track migration history automatically.                                                                                                                                                                        |
| **8 Extension Ecosystems**             | Ready for advanced workloads. First-class API support for **pgvector** (AI search), **PostGIS** (geospatial), **pg_cron**, **pgcrypto**, and more—all strictly typed and validated out of the box.                                                                                                                                                                              |
| **Smart Tool Filtering**               | Give your agent exactly what it needs without overflowing IDE limits. Dynamically compile your server with any combination of our 25 distinct tool groups.                                                                                                                                                                           |
| **Enterprise Infrastructure**          | Built for production. Blazing fast (millions of ops/sec), protected against SQL injection, features high-performance connection pooling, and supports Streamable HTTP (`MCP 2025-11-25`, stateful & stateless), Prometheus `/metrics`, and OpenTelemetry.                                                                                                                                      |

### Tool Groups (29)

> **Native Group Counts (320 tools total):** Raw group whitelists (e.g., `--tool-filter core`) include only that group's native tools — append `,codemode` for `+1` (`pg_execute_code`), or use a curated [Workload Meta-Group](Tool-Filtering#workload-meta-groups).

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

## 🎛️ Quick Start: Tool Filtering

AI IDEs have tool limits. Ensure Code Mode is enabled to bypass limits entirely:

```bash
# Recommended starting point (access all tools via sandbox)
--tool-filter codemode

# Combine specific groups
--tool-filter core,jsonb,performance
```

See **[Tool-Filtering](Tool-Filtering)** for all customization options.

---

## 🛠️ Development

After cloning the repository:

```bash
npm install                        # Install dependencies
npm run lint && npm run typecheck  # Run checks
npm run bench                      # Run performance benchmarks
npm test                           # Run full test suite (3000+ tests)
```

### Benchmarks

The project includes a performance benchmark suite (10 files, 93+ scenarios) powered by [Vitest Bench](https://vitest.dev/guide/features.html#benchmarking). Benchmarks cover schema parsing, handler dispatch, identifier sanitization, auth middleware, connection pooling, Code Mode, logging, introspection/migration parsing, and more.

```bash
npm run bench            # Standard output
npm run bench:verbose    # Detailed table output
```

---

## 📚 Additional Resources

- **[GitHub Repository](https://github.com/neverinfamous/postgres-mcp)** - Source code & issues
- **[Docker Hub](https://hub.docker.com/r/writenotenow/postgres-mcp)** - Container images
- **[npm Package](https://www.npmjs.com/package/@neverinfamous/postgres-mcp)** - Node.js distribution
- **[MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.neverinfamous/postgres-mcp)** - Official listing
- **[🔍 AI-Powered Wiki Search](https://search.adamic.tech)** - Natural language documentation search
