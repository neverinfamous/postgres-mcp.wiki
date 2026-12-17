# Configuration Reference

`postgres-mcp` resolves settings with strict deterministic precedence:

```text
Explicit CLI flag  >  Environment variable  >  --config file (.yaml/.yml/.json)  >  Default
```

Inspect the effective secret-redacted configuration at any time with:

```bash
postgres-mcp --config ./postgres-mcp.yaml --dump-config
```

---

## Database Connection

| CLI Flag | Environment Variable | Config Key | Default | Description |
|---|---|---|---|---|
| `--postgres <url>` | `POSTGRES_URL` | `postgres` | — | Full PostgreSQL connection string |
| `--host <host>` | `PGHOST` / `POSTGRES_HOST` | `host` | `localhost` | Database hostname |
| `--pg-port <port>` | `PGPORT` / `POSTGRES_PORT` | `pgPort` | `5432` | Database port |
| `--user <user>` | `PGUSER` / `POSTGRES_USER` | `user` | `postgres` | Database user |
| `--password <pass>` | `PGPASSWORD` / `POSTGRES_PASSWORD` | `password` | — | Database password |
| `--database <db>` | `PGDATABASE` / `POSTGRES_DATABASE` | `database` | `postgres` | Database name |
| `--ssl` | — | `ssl` | `false` | Enable TLS (`rejectUnauthorized: true`) |
| `--pool-max <n>` | — | `poolMax` | `10` | Maximum `pg.Pool` connections |

## Transport, Security & Limits

| CLI Flag | Environment Variable | Config Key | Default | Description |
|---|---|---|---|---|
| `--transport <mode>` | `MCP_TRANSPORT` | `transport` | `stdio` | Transport (`stdio` or `http`) |
| `--port <port>` | `PORT` | `port` | `3000` | Streamable HTTP listen port |
| `--server-host <host>` | `MCP_HOST` / `HOST` | `serverHost` | `127.0.0.1` | Bind host (`0.0.0.0` requires auth or `--allow-unauthenticated-network`) |
| `--allowed-hosts <list>` | `MCP_ALLOWED_HOSTS` / `ALLOWED_HOSTS` | `allowedHosts` | loopback | Comma-separated `Host` header allowlist (DNS-rebinding guard) |
| `--allowed-io-roots <dirs>` | `ALLOWED_IO_ROOTS` | `allowedIoRoots` | *required for HTTP* | Comma-separated absolute filesystem root allowlist |
| `--auth-token <tok>` | `MCP_AUTH_TOKEN` | `authToken` | — | Static Bearer token (constant-time SHA-256 comparison) |
| `--trust-proxy` | `TRUST_PROXY` | `trustProxy` | `false` | Trust `X-Forwarded-For` (walks **right-to-left** choosing rightmost non-private IP) |
| — | `MCP_RATE_LIMIT_MAX` | — | `100` | Max requests per IP per **60-second** (`60000` ms) window |
| — | `MCP_REQUEST_TIMEOUT` | — | `120000` | HTTP request timeout in ms (120s) |
| — | `MCP_HEADERS_TIMEOUT` | — | `66000` | HTTP headers timeout in ms (66s) |
| — | `METADATA_CACHE_TTL_MS` | — | `30000` | Schema metadata cache TTL in ms |

## Observability & Audit Trail

| CLI Flag | Environment Variable | Config Key | Default | Description |
|---|---|---|---|---|
| `--metrics-export [prometheus]` | `MCP_METRICS_EXPORT` | `metricsExport` | `false` | Enable Prometheus v0.0.4 `/metrics` endpoint |
| `--metrics-port <port>` | `MCP_METRICS_PORT` | `metricsPort` | `9464` | Standalone `/metrics` port in `stdio` mode |
| `--opentelemetry` | `MCP_OPENTELEMETRY` | `opentelemetry` | `false` | Opt-in MCP SDK v2.5.0 OTel spans/metrics (bring your own OTel SDK via `--import`) |
| `--audit-log <path>` | `AUDIT_LOG_PATH` | `auditLog` | — | JSONL audit output path (`stderr` supported; derives `.sqlite` `SystemDb`) |
| `--audit-read-path <path>` | `AUDIT_READ_PATH` | `auditReadPath` | — | Separate read-only JSONL path for Split-Path exporter delta ingestion |
| `--audit-reads` | `AUDIT_READS` | `auditReads` | `false` | Include compact `read`-scoped tool calls in audit log |
| `--audit-redact` | `AUDIT_REDACT` | `auditRedact` | `false` | Omit tool arguments from audit entries (SQL literals are always scrubbed by default) |
| `--audit-backup` | `AUDIT_BACKUP` | `auditBackup` | `false` | Capture pre-mutation DDL snapshots before destructive tools (auto-pruned on capture) |

## Opt-In Ecosystem Integrations (`pgbouncer`, `patroni`, `pgbackrest`)

| CLI Flag | Environment Variable | Config Key | Default | Description |
|---|---|---|---|---|
| `--pgbouncer <url>` | `PGBOUNCER_URL` | `pgbouncer` | — | PgBouncer admin console URL (`postgres://.../pgbouncer`) |
| `--pgbouncer-host <host>` | `PGBOUNCER_HOST` | `pgbouncerHost` | — | PgBouncer admin host (pairs with `--pgbouncer-port`/`--pgbouncer-user`/`--pgbouncer-password`/`--pgbouncer-ssl`) |
| `--patroni-url <url>` | `PATRONI_URL` | `patroniUrl` | — | Patroni REST API origin (or `--patroni-urls` / `PATRONI_URLS` CSV for multi-node) |
| `--patroni-auth-token <tok>` | `PATRONI_AUTH_TOKEN` | `patroniAuthToken` | — | Bearer token for Patroni REST API (or `--patroni-username`/`--patroni-password` + mTLS `--patroni-tls-{ca,cert,key}`) |
| `--patroni-allow-private-ips` | `PATRONI_ALLOW_PRIVATE_IPS` | `patroniAllowPrivateIps` | `false` | Opt in to RFC1918/ULA cluster IPs (cloud metadata `169.254.0.0/16` is always blocked) |
| `--pgbackrest-stanza <name>` | `PGBACKREST_STANZA` | `pgbackrestStanza` | — | Default pgBackRest stanza (pairs with `--pgbackrest-path`, `--pgbackrest-config`, `--pgbackrest-repo-path`, `--pgbackrest-docker-container`) |
| `--allow-pgbackrest-restore` | `ALLOW_PGBACKREST_RESTORE` | `allowPgbackrestRestore` | `false` | Explicitly permit live (`dryRun: false`) `pg_backrest_restore` into `ALLOWED_IO_ROOTS` |

See also: [Observability](Observability) · [Audit Trail](Audit-Trail) · [HTTP Transport](HTTP-Transport) · [OAuth and Security](OAuth-and-Security)
