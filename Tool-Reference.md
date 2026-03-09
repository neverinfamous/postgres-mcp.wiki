# Tool Reference

Complete reference of all **231 tools** organized by their 22 tool groups. Each group automatically includes Code Mode (`pg_execute_code`) for token-efficient operations.

> Use [Tool Filtering](Tool-Filtering) to select the groups you need. See [Code Mode](Code-Mode) for the `pg.*` API that exposes every tool below through sandboxed JavaScript.

---

## codemode (1 tool)

Sandboxed JavaScript execution that exposes all 22 tool groups through the `pg.*` API.

| Tool | Description |
| ---- | ----------- |
| `pg_execute_code` | Execute JavaScript in a sandboxed environment with access to all tools via the `pg.*` API. Enables complex multi-step operations in a single call with 70–90% token savings. |

---

## core (20 tools + Code Mode)

Read/write queries, table and index management, object discovery, health analysis, and convenience operations.

| Tool | Description |
| ---- | ----------- |
| `pg_read_query` | Execute a read-only SQL query (SELECT, WITH). Returns rows as JSON. Supports `transactionId`. |
| `pg_write_query` | Execute a write SQL query (INSERT, UPDATE, DELETE). Returns affected row count. Supports `transactionId`. |
| `pg_list_tables` | List all tables, views, and materialized views with metadata. Use `limit` to restrict results. |
| `pg_describe_table` | Get detailed table structure including columns, types, and constraints. For tables/views only. |
| `pg_create_table` | Create a new table with specified columns and constraints. Supports composite primary keys. |
| `pg_drop_table` | Drop a table from the database. Supports `IF EXISTS` and `CASCADE`. |
| `pg_get_indexes` | List indexes with usage statistics. When table is omitted, lists all database indexes. |
| `pg_create_index` | Create an index on a table. Supports btree, hash, gin, gist, brin index types. |
| `pg_drop_index` | Drop an index. Supports `IF EXISTS`, `CASCADE`, and `CONCURRENTLY` options. |
| `pg_list_objects` | List database objects filtered by type (table, view, function, sequence, index, trigger). |
| `pg_object_details` | Get detailed metadata for a specific database object (table, view, function, sequence, index). |
| `pg_list_extensions` | List installed PostgreSQL extensions with versions. |
| `pg_analyze_db_health` | Comprehensive database health analysis including cache hit ratio, bloat, replication, and connection stats. |
| `pg_analyze_workload_indexes` | Analyze database workload using `pg_stat_statements` to recommend missing indexes. |
| `pg_analyze_query_indexes` | Analyze a specific query for index recommendations using EXPLAIN ANALYZE. |
| `pg_upsert` | Insert a row or update if it already exists (INSERT … ON CONFLICT DO UPDATE). |
| `pg_batch_insert` | Insert multiple rows in a single statement. More efficient than individual inserts. |
| `pg_count` | Count rows in a table, optionally filtered by a WHERE clause. |
| `pg_exists` | Check whether rows exist in a table, optionally filtered by a WHERE clause. |
| `pg_truncate` | Truncate a table. Supports `CASCADE` and `RESTART IDENTITY`. |

---

## transactions (7 tools + Code Mode)

Transaction control for multi-statement operations with savepoint support.

| Tool | Description |
| ---- | ----------- |
| `pg_transaction_begin` | Begin a new transaction and return a `transactionId` for subsequent operations. |
| `pg_transaction_commit` | Commit a transaction, making all changes permanent. |
| `pg_transaction_rollback` | Rollback a transaction, undoing all changes. |
| `pg_transaction_savepoint` | Create a savepoint within a transaction for partial rollback. |
| `pg_transaction_release` | Release (remove) a savepoint, keeping its changes. |
| `pg_transaction_rollback_to` | Rollback to a savepoint, undoing changes made after it. |
| `pg_transaction_execute` | Execute multiple SQL statements atomically within a single transaction. |

---

## jsonb (19 tools + Code Mode)

Comprehensive JSONB manipulation — read, write, transform, and analyze JSON documents stored in PostgreSQL.

| Tool | Description |
| ---- | ----------- |
| `pg_jsonb_extract` | Extract a value from a JSONB column using dot-notation or JSONPath. |
| `pg_jsonb_set` | Set a value at a path within a JSONB column. |
| `pg_jsonb_insert` | Insert a value at a path within a JSONB column. |
| `pg_jsonb_delete` | Delete a key or array element from a JSONB column. |
| `pg_jsonb_contains` | Check if a JSONB column contains specified key-value pairs. |
| `pg_jsonb_path_query` | Query JSONB data using SQL/JSON Path expressions. |
| `pg_jsonb_agg` | Aggregate rows into a JSONB array or object. |
| `pg_jsonb_object` | Build a JSONB object from column values. |
| `pg_jsonb_array` | Build a JSONB array from column values. |
| `pg_jsonb_keys` | Get top-level keys from a JSONB column. |
| `pg_jsonb_strip_nulls` | Remove null values from a JSONB document. |
| `pg_jsonb_typeof` | Get the JSON type of a JSONB value (object, array, string, number, boolean, null). |
| `pg_jsonb_validate_path` | Validate a JSONPath expression for syntax correctness. |
| `pg_jsonb_stats` | Analyze JSONB column statistics — key frequency, type distribution, nesting depth. |
| `pg_jsonb_merge` | Deep-merge two JSONB documents. |
| `pg_jsonb_normalize` | Normalize a JSONB document (sort keys, flatten, deduplicate). |
| `pg_jsonb_diff` | Compare two JSONB documents and return their differences. |
| `pg_jsonb_index_suggest` | Suggest optimal indexes for JSONB query patterns. |
| `pg_jsonb_security_scan` | Scan JSONB data for potential security issues (PII, credentials, injection patterns). |

---

## text (13 tools + Code Mode)

Full-text search, trigram similarity, fuzzy matching, and text normalization.

| Tool | Description |
| ---- | ----------- |
| `pg_text_search` | Full-text search using tsvector and tsquery. |
| `pg_text_rank` | Rank full-text search results by relevance. |
| `pg_trigram_similarity` | Find similar text using pg_trgm trigram similarity (requires `pg_trgm`). |
| `pg_fuzzy_match` | Find approximate matches using Levenshtein distance or Soundex (requires `fuzzystrmatch`). |
| `pg_regexp_match` | Match text using POSIX regular expressions. |
| `pg_like_search` | Search text using LIKE/ILIKE pattern matching. |
| `pg_text_headline` | Generate search result headlines with highlighted matching terms. |
| `pg_create_fts_index` | Create a GIN index for full-text search on a column. |
| `pg_text_normalize` | Normalize text — remove accents, standardize whitespace and casing. |
| `pg_text_sentiment` | Analyze text sentiment using keyword-based heuristics. |
| `pg_text_to_vector` | Convert text to a tsvector representation. |
| `pg_text_to_query` | Convert text to a tsquery representation for full-text search. |
| `pg_text_search_config` | List available full-text search configurations (e.g., `english`, `simple`). |

---

## performance (24 tools + Code Mode)

Query analysis, execution plans, statistics, index recommendations, diagnostics, and anomaly detection.

| Tool | Description |
| ---- | ----------- |
| `pg_explain` | Show query execution plan without running the query. |
| `pg_explain_analyze` | Run query and show actual execution plan with timing. |
| `pg_explain_buffers` | Show query plan with buffer usage statistics. |
| `pg_index_stats` | Get index usage statistics across the database. |
| `pg_table_stats` | Get table access statistics (seq scans, index scans, dead tuples). |
| `pg_stat_statements` | Get query performance metrics from `pg_stat_statements`. |
| `pg_stat_activity` | Get currently running queries and connections. |
| `pg_locks` | View current lock information and contention. |
| `pg_bloat_check` | Check tables and indexes for bloat. |
| `pg_cache_hit_ratio` | Get buffer cache hit ratio statistics. |
| `pg_seq_scan_tables` | Find tables with high sequential scan counts. |
| `pg_index_recommendations` | Get index recommendations using HypoPG hypothetical indexes. |
| `pg_query_plan_compare` | Compare execution plans for two queries. |
| `pg_performance_baseline` | Capture or compare performance baselines. |
| `pg_connection_pool_optimize` | Analyze connection pool usage and suggest optimizations. |
| `pg_partition_strategy_suggest` | Analyze a table and suggest optimal partitioning strategy. |
| `pg_unused_indexes` | Find indexes with zero or very low usage. |
| `pg_duplicate_indexes` | Detect duplicate or redundant indexes. |
| `pg_vacuum_stats` | Get vacuum statistics and dead tuple counts. |
| `pg_query_plan_stats` | Get aggregated query plan statistics. |
| `pg_diagnose_database_performance` | Comprehensive performance diagnostics with scoring across multiple dimensions. |
| `pg_detect_query_anomalies` | Detect statistical anomalies in query performance using `pg_stat_statements`. |
| `pg_detect_bloat_risk` | Identify tables at risk of excessive bloat based on dead tuple ratios. |
| `pg_detect_connection_spike` | Detect unusual connection patterns and resource concentration. |

---

## admin (10 tools + Code Mode)

Database maintenance — vacuum, analyze, reindex, and configuration management.

| Tool | Description |
| ---- | ----------- |
| `pg_vacuum` | Run VACUUM on a table to reclaim dead tuple space. |
| `pg_vacuum_analyze` | Run VACUUM ANALYZE to reclaim space and update statistics. |
| `pg_analyze` | Update planner statistics for a table. |
| `pg_reindex` | Rebuild indexes on a table, index, schema, or database. |
| `pg_terminate_backend` | Terminate a backend connection by PID. |
| `pg_cancel_backend` | Cancel a running query by backend PID. |
| `pg_reload_conf` | Reload PostgreSQL configuration without restart. |
| `pg_set_config` | Set a runtime configuration parameter for the session. |
| `pg_reset_stats` | Reset cumulative statistics counters. |
| `pg_cluster` | Physically reorder table rows to match an index. |

---

## monitoring (11 tools + Code Mode)

Real-time database monitoring — sizes, connections, replication, capacity, and alerting.

| Tool | Description |
| ---- | ----------- |
| `pg_database_size` | Get the total size of the current database. |
| `pg_table_sizes` | List tables sorted by size with row estimates. |
| `pg_connection_stats` | Get current connection counts by state. |
| `pg_replication_status` | Check replication status, lag, and slot health. |
| `pg_server_version` | Get the PostgreSQL server version. |
| `pg_show_settings` | Show PostgreSQL configuration settings — all or filtered by name. |
| `pg_uptime` | Get server uptime since last restart. |
| `pg_recovery_status` | Check if the server is in recovery mode (replica). |
| `pg_capacity_planning` | Analyze storage growth trends and project future capacity needs. |
| `pg_resource_usage_analyze` | Analyze CPU, memory, and I/O resource utilization patterns. |
| `pg_alert_threshold_set` | Configure alert thresholds for metrics (connection usage, replication lag, etc.). |

---

## backup (9 tools + Code Mode)

Backup and restore — pg_dump, COPY, backup planning, and restore validation.

| Tool | Description |
| ---- | ----------- |
| `pg_dump_table` | Generate DDL and optionally INSERT statements for a table. |
| `pg_dump_schema` | Generate DDL for all objects in a schema. |
| `pg_copy_export` | Export table data using COPY TO (CSV or text format). |
| `pg_copy_import` | Import data using COPY FROM. |
| `pg_create_backup_plan` | Generate an enterprise backup strategy with RTO/RPO targets. |
| `pg_restore_command` | Generate a `pg_restore` command for a backup file. |
| `pg_backup_physical` | Generate a `pg_basebackup` command for physical backups. |
| `pg_restore_validate` | Validate a backup file and preview its contents. |
| `pg_backup_schedule_optimize` | Optimize backup schedules based on database activity patterns. |

---

## schema (12 tools + Code Mode)

DDL management for schemas, views, sequences, functions, triggers, and constraints.

| Tool | Description |
| ---- | ----------- |
| `pg_list_schemas` | List all database schemas with object counts. |
| `pg_create_schema` | Create a new schema. |
| `pg_drop_schema` | Drop a schema. Supports `IF EXISTS` and `CASCADE`. |
| `pg_list_sequences` | List all sequences with current values. |
| `pg_create_sequence` | Create a new sequence with configurable start, increment, and bounds. |
| `pg_drop_sequence` | Drop a sequence. |
| `pg_list_views` | List all views and materialized views with definitions. |
| `pg_create_view` | Create a view or materialized view. |
| `pg_drop_view` | Drop a view or materialized view. |
| `pg_list_functions` | List user-defined functions with signatures. |
| `pg_list_triggers` | List triggers on tables. |
| `pg_list_constraints` | List constraints (PK, FK, UNIQUE, CHECK) on a table. |

---

## introspection (6 tools + Code Mode)

Read-only schema analysis — dependency graphs, cascade simulation, snapshots, and migration risk assessment.

| Tool | Description |
| ---- | ----------- |
| `pg_dependency_graph` | Build a foreign key dependency graph across tables with cascade/restrict annotations. |
| `pg_topological_sort` | Generate safe DDL ordering (create or drop direction) based on dependency analysis. |
| `pg_cascade_simulator` | Simulate the impact of DELETE or DROP operations through foreign key chains. |
| `pg_schema_snapshot` | Capture a comprehensive schema snapshot (tables, views, indexes, constraints, functions). |
| `pg_constraint_analysis` | Analyze constraint health — find missing PKs, unindexed FKs, and orphaned constraints. |
| `pg_migration_risks` | Assess risk levels of DDL statements (data loss, locks, cascade impacts). |

---

## migration (6 tools + Code Mode)

Schema migration tracking — initialize, record, apply, rollback, and audit migrations with SHA-256 deduplication.

| Tool | Description |
| ---- | ----------- |
| `pg_migration_init` | Initialize the migration tracking table (`_schema_migrations`). |
| `pg_migration_record` | Record a migration entry without executing it (metadata-only tracking). |
| `pg_migration_apply` | Apply a migration — execute SQL and record it atomically. |
| `pg_migration_rollback` | Rollback the most recent migration or a specific version. |
| `pg_migration_history` | View migration history with execution details and checksums. |
| `pg_migration_status` | Get current migration status — latest version, pending count, health. |

---

## partitioning (6 tools + Code Mode)

Native PostgreSQL partition management (RANGE, LIST, HASH).

| Tool | Description |
| ---- | ----------- |
| `pg_list_partitions` | List child partitions of a partitioned table with sizes and row counts. |
| `pg_create_partition` | Create a new child partition with specified bounds. |
| `pg_attach_partition` | Attach an existing table as a partition. |
| `pg_detach_partition` | Detach a partition from its parent table. |
| `pg_partition_info` | Get detailed partition information including strategy, bounds, and total size. |
| `pg_create_partitioned_table` | Create a new partitioned table with partition key and strategy. |

---

## stats (8 tools + Code Mode)

Statistical analysis — descriptive stats, percentiles, correlation, regression, distributions, and sampling.

| Tool | Description |
| ---- | ----------- |
| `pg_stats_descriptive` | Calculate descriptive statistics (mean, median, stddev, min, max, skewness, kurtosis). |
| `pg_stats_percentiles` | Calculate custom percentiles for a numeric column. |
| `pg_stats_correlation` | Calculate Pearson correlation coefficient between two numeric columns. |
| `pg_stats_regression` | Perform linear regression between two numeric columns. |
| `pg_stats_time_series` | Aggregate time series data by interval (minute, hour, day, week, month). |
| `pg_stats_distribution` | Generate a histogram distribution with configurable bucket count. |
| `pg_stats_hypothesis` | Perform a one-sample t-test against a hypothesized mean. |
| `pg_stats_sampling` | Sample rows using TABLESAMPLE (system or bernoulli methods). |

---

## vector (16 tools + Code Mode)

pgvector extension — vector similarity search, indexing, clustering, and AI/ML operations.

| Tool | Description |
| ---- | ----------- |
| `pg_vector_create_extension` | Install or verify the pgvector extension. |
| `pg_vector_add_column` | Add a vector column to a table with specified dimensions. |
| `pg_vector_insert` | Insert a single vector into a table. |
| `pg_vector_batch_insert` | Insert multiple vectors in a single statement. |
| `pg_vector_search` | Perform similarity search using cosine, L2, or inner product distance. |
| `pg_vector_create_index` | Create an IVFFlat or HNSW index for vector search. |
| `pg_vector_distance` | Calculate distance between two vectors (cosine, L2, inner product). |
| `pg_vector_normalize` | Normalize a vector to unit length. |
| `pg_vector_aggregate` | Compute aggregate statistics (average, count) over vector columns. |
| `pg_vector_validate` | Validate a vector's format and dimensionality. |
| `pg_vector_cluster` | Cluster vectors using k-means. |
| `pg_vector_index_optimize` | Analyze and optimize vector index parameters (lists, ef_construction, m). |
| `pg_hybrid_search` | Combine vector similarity with keyword/metadata filtering. |
| `pg_vector_performance` | Benchmark vector search performance (latency, recall). |
| `pg_vector_dimension_reduce` | Reduce vector dimensionality using PCA or random projection. |
| `pg_vector_embed` | Generate text embeddings using a configurable provider. |

---

## postgis (15 tools + Code Mode)

PostGIS extension — geospatial queries, distance calculations, spatial indexing, and geometry operations.

| Tool | Description |
| ---- | ----------- |
| `pg_postgis_create_extension` | Install or verify the PostGIS extension. |
| `pg_geometry_column` | Add a geometry or geography column to a table. |
| `pg_point_in_polygon` | Test whether points fall within a polygon geometry. |
| `pg_distance` | Find rows within a distance radius from a point (ST_DWithin). |
| `pg_buffer` | Create buffer zones around geometries. |
| `pg_intersection` | Compute the intersection of two geometry sets. |
| `pg_bounding_box` | Find geometries within a bounding box. |
| `pg_spatial_index` | Create a GiST spatial index on a geometry column. |
| `pg_geocode` | Convert lat/lng coordinates to GeoJSON and WKT. |
| `pg_geo_transform` | Transform geometries between coordinate reference systems (SRID). |
| `pg_geo_index_optimize` | Analyze spatial index efficiency and suggest optimizations. |
| `pg_geo_cluster` | Cluster spatial data using ST_ClusterDBSCAN or ST_ClusterKMeans. |
| `pg_geometry_buffer` | Compute buffered geometry and return as GeoJSON. |
| `pg_geometry_intersection` | Compute geometry intersection and return as GeoJSON. |
| `pg_geometry_transform` | Transform a single geometry between SRIDs. |

---

## cron (8 tools + Code Mode)

pg_cron extension — job scheduling, management, and execution history.

| Tool | Description |
| ---- | ----------- |
| `pg_cron_create_extension` | Install or verify the pg_cron extension. |
| `pg_cron_schedule` | Schedule a recurring SQL job using cron syntax. |
| `pg_cron_schedule_in_database` | Schedule a job that runs in a specific database. |
| `pg_cron_unschedule` | Remove a scheduled job by name or ID. |
| `pg_cron_alter_job` | Modify a scheduled job's schedule, command, or database. |
| `pg_cron_list_jobs` | List all scheduled cron jobs with status. |
| `pg_cron_job_run_details` | Get execution history and run details for a job. |
| `pg_cron_cleanup_history` | Clean up old job run history records. |

---

## partman (10 tools + Code Mode)

pg_partman extension — automated partition lifecycle management.

| Tool | Description |
| ---- | ----------- |
| `pg_partman_create_extension` | Install or verify the pg_partman extension. |
| `pg_partman_create_parent` | Configure automated partitioning for a table (time or serial-based). |
| `pg_partman_run_maintenance` | Run partition maintenance (create new partitions, apply retention). |
| `pg_partman_show_partitions` | List partitions managed by pg_partman for a parent table. |
| `pg_partman_show_config` | Show pg_partman configuration for a partitioned table. |
| `pg_partman_check_default` | Check the default partition for data that should be migrated. |
| `pg_partman_partition_data` | Migrate rows from the default partition to their correct child partitions. |
| `pg_partman_set_retention` | Configure partition retention policy (automatic dropping of old partitions). |
| `pg_partman_undo_partition` | Remove pg_partman management from a table (undo partitioning). |
| `pg_partman_analyze_partition_health` | Analyze partition health across all managed tables. |

---

## kcache (7 tools + Code Mode)

pg_stat_kcache extension — OS-level CPU and I/O performance metrics.

| Tool | Description |
| ---- | ----------- |
| `pg_kcache_create_extension` | Install or verify the pg_stat_kcache extension. |
| `pg_kcache_query_stats` | Get per-query OS-level resource statistics (CPU time, I/O bytes). |
| `pg_kcache_top_cpu` | Find queries consuming the most CPU time. |
| `pg_kcache_top_io` | Find queries with the highest I/O (reads, writes, or both). |
| `pg_kcache_database_stats` | Get aggregated OS-level statistics per database. |
| `pg_kcache_resource_analysis` | Comprehensive resource analysis combining CPU, I/O, and query patterns. |
| `pg_kcache_reset` | Reset pg_stat_kcache statistics counters. |

---

## citext (6 tools + Code Mode)

citext extension — case-insensitive text data type helpers.

| Tool | Description |
| ---- | ----------- |
| `pg_citext_create_extension` | Install or verify the citext extension. |
| `pg_citext_convert_column` | Convert a text column to citext for case-insensitive storage. |
| `pg_citext_list_columns` | List all citext columns across the database. |
| `pg_citext_analyze_candidates` | Find text columns that would benefit from citext conversion. |
| `pg_citext_compare` | Compare two values with citext vs text semantics. |
| `pg_citext_schema_advisor` | Get citext conversion recommendations for a table. |

---

## ltree (8 tools + Code Mode)

ltree extension — hierarchical tree label queries and management.

| Tool | Description |
| ---- | ----------- |
| `pg_ltree_create_extension` | Install or verify the ltree extension. |
| `pg_ltree_query` | Query hierarchical data using ltree path expressions (descendants, ancestors, exact). |
| `pg_ltree_subpath` | Extract a subpath from an ltree value by offset and length. |
| `pg_ltree_lca` | Find the lowest common ancestor (LCA) of multiple ltree paths. |
| `pg_ltree_match` | Match ltree values against lquery patterns with wildcards. |
| `pg_ltree_list_columns` | List all ltree columns across the database. |
| `pg_ltree_convert_column` | Convert a text column to ltree data type. |
| `pg_ltree_create_index` | Create a GiST index on an ltree column for efficient queries. |

---

## pgcrypto (9 tools + Code Mode)

pgcrypto extension — cryptographic hashing, encryption, UUIDs, and salt generation.

| Tool | Description |
| ---- | ----------- |
| `pg_pgcrypto_create_extension` | Install or verify the pgcrypto extension. |
| `pg_pgcrypto_hash` | Generate a cryptographic hash (SHA-256, SHA-512, MD5, etc.). |
| `pg_pgcrypto_hmac` | Generate an HMAC (Hash-based Message Authentication Code). |
| `pg_pgcrypto_encrypt` | Encrypt data using symmetric encryption (AES, Blowfish). |
| `pg_pgcrypto_decrypt` | Decrypt data that was encrypted with `pg_pgcrypto_encrypt`. |
| `pg_pgcrypto_gen_random_uuid` | Generate one or more cryptographically random UUID v4 values. |
| `pg_pgcrypto_gen_random_bytes` | Generate cryptographically random bytes (hex or base64 encoded). |
| `pg_pgcrypto_gen_salt` | Generate a salt for password hashing (bcrypt, xdes, md5, des). |
| `pg_pgcrypto_crypt` | Hash or verify a password using `crypt()` and a generated salt. |
