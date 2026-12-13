# OAuth and Security

postgres-mcp provides enterprise-grade security through simple bearer token authentication, OAuth 2.1 authentication, scope-based access control, and supply chain security.

---

## Simple Bearer Token

Lightweight authentication for development or single-tenant deployments. No external identity provider needed.

```bash
node dist/cli.js --transport http --port 3000 --allowed-io-roots /tmp --auth-token my-secret --postgres "postgres://..."

# Or via environment variable
export MCP_AUTH_TOKEN=my-secret
node dist/cli.js --transport http --port 3000 --allowed-io-roots /tmp --postgres "postgres://..."
```

**Docker:**

```bash
docker run --rm -p 3000:3000 \
  -e POSTGRES_URL=postgres://user:pass@host.docker.internal:5432/db \
  -e ALLOWED_IO_ROOTS=/tmp \
  -e MCP_HOST=0.0.0.0 \
  -e MCP_AUTH_TOKEN=my-secret-token \
  writenotenow/postgres-mcp:latest \
  --transport http --port 3000
```

Clients must include `Authorization: Bearer <token>` on all requests. `/health`, `/`, and `/.well-known/oauth-protected-resource` are public (exempt from authentication). Unauthenticated requests receive `401` with `WWW-Authenticate: Bearer` headers per RFC 6750.

> **Priority:** When both `--auth-token` and `--oauth-enabled` are set, OAuth 2.1 takes precedence. The bearer token middleware is skipped when OAuth is active.

---

## OAuth 2.1 Authentication

When using [HTTP transport](HTTP-Transport), OAuth 2.1 protects your MCP endpoints.

### Configuration

**CLI Options:**

```bash
node dist/cli.js \
  --transport http \
  --port 3000 \
  --allowed-io-roots /tmp \
  --postgres "postgres://user:pass@localhost:5432/db" \
  --oauth-enabled \
  --oauth-issuer http://localhost:8080/realms/postgres-mcp \
  --oauth-audience postgres-mcp-client
```

**Environment Variables (Required):**

| Variable         | Description             |
| ---------------- | ----------------------- |
| `OAUTH_ENABLED`  | Enable OAuth (`true`)   |
| `OAUTH_ISSUER`   | OAuth provider URL      |
| `OAUTH_AUDIENCE` | Expected audience claim |

**Environment Variables (Optional - auto-discovered):**

| Variable                | Description                                                 |
| ----------------------- | ----------------------------------------------------------- |
| `OAUTH_JWKS_URI`        | JSON Web Key Set endpoint (auto-discovered via RFC 8414)    |
| `OAUTH_CLOCK_TOLERANCE` | Token clock skew tolerance in seconds (default: `60`)       |
| `OAUTH_RESOURCE_URI`    | Explicit resource identifier advertised in RFC 9728 metadata |

### OAuth 2.1 Security Invariants (v4.0.0+)

- **Fail-closed startup:** When `OAUTH_ENABLED=true`, the server refuses to start if `OAUTH_ISSUER`, `OAUTH_AUDIENCE`, or a reachable `OAUTH_JWKS_URI` is missing.
- **HTTPS + DNS-pinned SSRF protection:** Outbound RFC 8414 discovery and JWKS fetches reject non-loopback `http://` URLs, redirects, embedded credentials, and private/reserved IP addresses (with 64 KB response caps). Plaintext `http://localhost:...` / `127.0.0.1` / `[::1]` is allowed automatically for local development.
- **Strict JWT validation:** Enforces finite `exp`, allowed `typ` headers (`jwt`, `at+jwt`, `application/at+jwt`), issuer/audience equality, and supports `sub`-less service-account (`client_credentials`) tokens via `client_id` fallback.

---

## OAuth Scopes

Access control is managed through OAuth scopes in the token:

### Access Level Scopes

| Scope   | Access Level                                     |
| ------- | ------------------------------------------------ |
| `read`  | Read-only queries (SELECT, EXPLAIN)              |
| `write` | Read + write operations (INSERT, UPDATE, DELETE) |
| `admin` | Full administrative access (includes Code Mode)  |
| `full`  | Grants all access                                |

### Resource-Level Scopes

| Scope Pattern            | Description                 |
| ------------------------ | --------------------------- |
| `db:{name}`              | Access to specific database |
| `schema:{name}`          | Access to specific schema   |
| `table:{schema}:{table}` | Access to specific table    |

### Example Token Scopes

```json
{
  "scope": "read write db:production schema:public"
}
```

---

## Code Mode Security

Code Mode (`pg_execute_code`) requires the `admin` scope and enforces defense-in-depth security:

- **True V8 Isolate (`isolated-vm`)** — each execution runs in a fresh `ivm.Isolate({ memoryLimit: 128 })` with zero Node.js globals (`process`, `fs`, `child_process`, `fetch`, `WebAssembly` absent)
- **Acorn AST Gate** — parses user scripts before isolate compilation to reject dynamic `import()`, `import.meta`, forbidden identifiers, and dynamic computed destructuring
- **Filter & Scope Parity** — `PgApi` only binds tools enabled by `--tool-filter` and re-runs `authorizeToolCall()` against the caller's `AsyncLocalStorage` OAuth context
- **Rate limiting & hard timeout:** 60 executions/minute, 30s hard timeout (`isolate.dispose()`), 200 RPC call quota, and 100 KB default serialized result cap (`CODE_MODE_MAX_RESULT_SIZE`)

See [Code-Mode](Code-Mode#security-constraints) for full documentation.

---

## Filesystem, Network & Configuration Hardening

- **`ALLOWED_IO_ROOTS` Sandbox:** HTTP transport requires `--allowed-io-roots <dirs>` or `ALLOWED_IO_ROOTS` at startup. All host-side file operations (`--audit-log`, `SystemDb` SQLite sidecar, snapshot `backupDir`, and `pg_copy_import` local `filePath`) enforce symlink-aware `realpath` root containment.
- **Non-Loopback Unauthenticated Bind Guard (`--allow-unauthenticated-network` / `MCP_ALLOW_UNAUTHENTICATED_NETWORK`):** `--server-host` / `MCP_HOST` defaults to loopback (`127.0.0.1`). Binding `--transport http` to a non-loopback address (e.g., `0.0.0.0`) without OAuth 2.1 or `--auth-token` / `MCP_AUTH_TOKEN` fails closed at startup unless `--allow-unauthenticated-network` (`MCP_ALLOW_UNAUTHENTICATED_NETWORK=true`) is explicitly passed.
- **DNS Rebinding Allowlist (`--allowed-hosts` / `MCP_ALLOWED_HOSTS`):** Validates the HTTP `Host` header against loopback addresses and the configured bind host by default, or against an explicit comma-separated allowlist supplied via `--allowed-hosts` / `MCP_ALLOWED_HOSTS`.
- **`COPY ... PROGRAM` Shell Guard (`--allow-copy-program` / `ALLOW_COPY_PROGRAM`):** Server-side `COPY ... PROGRAM` shell execution is disabled by default to prevent OS command execution on the PostgreSQL host; enabling it requires explicit `--allow-copy-program` (`ALLOW_COPY_PROGRAM=true`) startup opt-in alongside `admin` scope.
- **Declarative Config & Redacted Inspection (`--config` / `--dump-config`):** Supports `.yaml`, `.yml`, and `.json` config files via `--config <path>` (`MCP_CONFIG_FILE`) with deterministic `CLI > env > file > defaults` precedence, plus `--dump-config` to print the resolved configuration with credentials and tokens redacted.
- **Session Lifecycle (`StreamableSessionManager`):** Stateful HTTP sessions enforce principal binding (`403` on cross-principal reuse), a `30-minute` idle timeout (`1-minute` sweep), a `24-hour` absolute TTL, `inFlightRequests` eviction protection for long-running streaming calls, and `1,000` global / `50` per-principal caps.

---

## Audit Trail & `SystemDb` SQLite Sidecar

Write and admin tool invocations (plus reads when `--audit-reads` is active) are logged to both a structured JSONL audit trail and a hardened `SystemDb` SQLite sidecar (`<auditLogPath>.sqlite`, queryable via `pg_audit_search` with `admin` scope). Enable with `--audit-log <path>` or `AUDIT_LOG_PATH` (use `stderr` for containers). Use `--audit-redact` to omit tool arguments.

See **[Audit Trail](Audit-Trail)** for full documentation including JSONL format, scope mapping, container mode, and log shipping integrations.

---

## RFC Compliance

This implementation follows current OAuth standards:

| RFC          | Description                             |
| ------------ | --------------------------------------- |
| **RFC 9728** | OAuth 2.1 Protected Resource Metadata   |
| **RFC 8414** | OAuth 2.1 Authorization Server Metadata |
| **RFC 7591** | OAuth 2.1 Dynamic Client Registration   |

The server exposes metadata at `/.well-known/oauth-protected-resource`.

---

## Keycloak Integration

When using Keycloak as your OAuth provider (steps reviewed against Keycloak 26.8.2, the current stable release):

1. Create a realm for postgres-mcp
2. Create a client with the appropriate scopes
3. **Important:** Add an Audience mapper to include the correct `aud` claim

**Adding Audience Mapper:**

1. Go to Client → Client Scopes → Dedicated Scope
2. Add Mapper → Audience
3. Set the audience value to match `OAUTH_AUDIENCE`

> **Note (Keycloak 26.6+ & v4.0.0 Docker networking):** `start-dev` binds to `localhost` by default; add `--http-host=0.0.0.0` when running in a container. Because `postgres-mcp` v4.0.0 enforces HTTPS + SSRF protection on non-loopback OAuth URLs, container-bridge URLs like `http://keycloak:8080/...` are rejected — use TLS (`https://auth.example.com/...`) in production, or share Keycloak's loopback namespace (`network_mode: service:keycloak` with `http://localhost:8080/realms/postgres-mcp`) in local Docker dev. See [`examples/oauth-keycloak/`](https://github.com/neverinfamous/postgres-mcp/tree/main/examples/oauth-keycloak) for a turnkey Keycloak 26.8.2 Compose stack. Keycloak 26.8 also no longer adds disabled clients to the token audience, and compares redirect URI/web-origin hostnames case-insensitively.

---

## HTTP Transport Security

When using [HTTP transport](HTTP-Transport), the server applies multiple layers of protection:

| Feature                     | Description                                                                   |
| --------------------------- | ----------------------------------------------------------------------------- |
| **7 Security Headers**      | X-Content-Type-Options, X-Frame-Options, CSP, Cache-Control, Referrer-Policy (no-referrer), Permissions-Policy, opt-in HSTS |
| **Server Timeouts**         | Configurable timeouts prevent Slowloris DoS (via `MCP_REQUEST_TIMEOUT` and `MCP_HEADERS_TIMEOUT`) |
| **DNS Rebinding**           | Enforces `validateHostHeader` to strictly match permissible client origins    |
| **Rate Limiting**           | 100 requests/minute per IP with Retry-After header on 429 responses           |
| **Health Check Bypass**     | `/health` always serves regardless of rate-limit state (monitoring-safe)      |
| **Trust Proxy**             | Opt-in `trustProxy` for correct X-Forwarded-For IP extraction behind reverse proxies |
| **Wildcard Subdomain CORS** | Pattern-based origin matching (e.g., `*.example.com`)                         |
| **Body Size Limit**         | Configurable max request body size (default: 1 MB)                            |
| **Principal-Bound Sessions & Non-Loopback Guard** | Binds stateful `Mcp-Session-Id` sessions to the caller principal (`403` on cross-principal reuse) and blocks unauthenticated non-loopback binds unless `--allow-unauthenticated-network` is set |

---

## Supply Chain Security

### Docker Image Security

Docker images include security features:

| Feature              | Description                          |
| -------------------- | ------------------------------------ |
| **Build Provenance** | Cryptographic proof of build process |
| **SBOM**             | Software Bill of Materials           |
| **Attestations**     | Verifiable build integrity           |
| **Non-root**         | Runs as non-privileged user          |

### SHA-Pinned Images

For maximum security, use SHA-pinned images:

```bash
# Find SHA tags at Docker Hub
docker pull writenotenow/postgres-mcp:sha256-<manifest-digest>

# Or use direct digest
docker pull writenotenow/postgres-mcp@sha256:<manifest-digest>
```

---

## Best Practices

### Credential Management

- **Never commit credentials** to version control
- Use **environment variables** for secrets
- Consider **secret managers** (Vault, AWS Secrets Manager)

### Network Security

- Use **TLS/SSL** for database connections
- Enable **OAuth** or **`--auth-token`** for HTTP transport
- Restrict network access with firewalls

### Access Control

- Use **minimal scopes** (principle of least privilege)
- Enable **resource-level scopes** for multi-tenant environments
- Audit scope assignments regularly

---

## Related

- **[HTTP-Transport](HTTP-Transport)** - HTTP endpoint details
- **[Code-Mode](Code-Mode)** - Admin scope requirements
- **[Quick-Start](Quick-Start)** - Basic configuration
- **[Troubleshooting](Troubleshooting)** - OAuth issues
