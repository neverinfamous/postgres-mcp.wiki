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

The **PostgreSQL MCP Server** enables AI assistants (AntiGravity, Claude, Cursor, etc.) to interact with PostgreSQL databases through the Model Context Protocol. It features schema introspection and migration tracking, deterministic error handling, connection pooling, dual HTTP transport (Streamable HTTP + legacy SSE), OAuth 2.1 authentication, Code Mode for token efficiency, flexible tool filtering, and support for 8 PostgreSQL extensions.

**248 specialized tools** · **21 resources** · **19 AI-powered prompts**

---

## 📋 Wiki Navigation

### 🚀 Getting Started

- **[Quick-Start](Quick-Start)** - Installation, configuration, and first queries
- **[HTTP-Transport](HTTP-Transport)** - Streamable HTTP and legacy SSE endpoints for remote access
- **[Tool-Filtering](Tool-Filtering)** - Stay within AI IDE tool limits with 16 presets
- **[Code-Mode](Code-Mode)** - 70-90% token reduction for multi-step operations
- **[Tool-Reference](Tool-Reference)** - Complete reference of all 248 tools by group

### 🔌 PostgreSQL Extensions

- **[Extension-Overview](Extension-Overview)** - Supported extensions and detection
- **[Vector-and-AI-Extensions](Vector-and-AI-Extensions)** - pgvector (16 tools) + pgcrypto (9 tools)
- **[Spatial-and-Hierarchy-Extensions](Spatial-and-Hierarchy-Extensions)** - PostGIS (15 tools) + ltree (8 tools)
- **[Scheduling-and-Partitioning-Extensions](Scheduling-and-Partitioning-Extensions)** - pg_cron, pg_partman, pg_stat_kcache, citext

### 🤖 AI Integration

- **[Resources-and-Prompts](Resources-and-Prompts)** - 21 MCP resources + 19 guided prompts

### 🔐 Enterprise Features

- **[OAuth-and-Security](OAuth-and-Security)** - OAuth 2.1, scopes, supply chain security
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions

---

## ⭐ Key Capabilities

| Category          | Count | Highlights                                           |
| ----------------- | ----- | ---------------------------------------------------- |
| **Tools**         | 248   | Full SQL, JSONB, transactions, performance analysis  |
| **Resources**     | 22    | Real-time database state snapshots                   |
| **Prompts**       | 19    | Guided workflows for complex DBA tasks               |
| **Extensions**    | 8     | pgvector, PostGIS, pg_cron, pg_partman, and more     |
| **Introspection** | 6     | Cascade simulation, DDL ordering, schema snapshots   |
| **Migration**     | 6     | Schema migration tracking and deployment             |
| **Error Model**   | —     | Structured `{success, error, code, category, suggestion}` on every tool |
| **Token Estimates** | —   | `_meta.tokenEstimate` on every response; `metrics.tokenEstimate` in Code Mode |

### Tool Groups (22)

| Group           | Tools | Description                           |
| --------------- | ----- | ------------------------------------- |
| `core`          | 21    | Read/write queries, tables, indexes   |
| `transactions`  | 9     | BEGIN, COMMIT, ROLLBACK, savepoints   |
| `jsonb`         | 21    | JSONB manipulation, queries, pretty-print |
| `text`          | 14    | Full-text search, fuzzy matching      |
| `performance`   | 25    | EXPLAIN, query analysis, optimization, anomaly detection |
| `admin`         | 12    | VACUUM, ANALYZE, REINDEX, insights    |
| `monitoring`    | 12    | Database sizes, connections, status   |
| `backup`        | 12    | pg_dump, COPY, audit backup & restore |
| `schema`        | 13    | Schemas, views, sequences, functions  |
| `introspection` | 7     | Dependency graphs, cascade simulation |
| `migration`     | 7     | Schema migration tracking             |
| `partitioning`  | 7     | Native partition management           |
| `stats`         | 20    | Statistical analysis                  |
| `vector`        | 17    | pgvector (AI/ML similarity search)    |
| `postgis`       | 16    | PostGIS (geospatial)                  |
| `cron`          | 9     | pg_cron (job scheduling)              |
| `partman`       | 11    | pg_partman (auto-partitioning)        |
| `kcache`        | 8     | pg_stat_kcache (OS-level stats)       |
| `citext`        | 7     | citext (case-insensitive text)        |
| `ltree`         | 9     | ltree (hierarchical data)             |
| `pgcrypto`      | 10    | pgcrypto (encryption, UUIDs)          |
| `codemode`      | 1     | Code Mode (sandboxed execution)       |

---

## 🎛️ Quick Start: Tool Filtering

AI IDEs have tool limits. Use presets to stay within bounds:

```bash
# Recommended starting point (61 tools)
--tool-filter starter

# AI/ML workloads with pgvector (51 tools)
--tool-filter ai-vector

# Geospatial workloads (44 tools)
--tool-filter geo

# Maximum token savings: Code Mode only (1 tool)
--tool-filter codemode
```

See **[Tool-Filtering](Tool-Filtering)** for all 16 presets and customization options.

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
