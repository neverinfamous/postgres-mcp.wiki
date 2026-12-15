# HTTP Transport

postgres-mcp supports Streamable HTTP transport (`MCP 2025-11-25`) in both stateful and stateless modes for remote access, web-based clients, and multi-client deployments, with built-in OAuth 2.1 / bearer authentication, Prometheus `/metrics`, and OpenTelemetry support.

---

## When to Use HTTP Transport

| Scenario                                              | Transport                       |
| ----------------------------------------------------- | ------------------------------- |
| IDE integration (Cursor, Claude Desktop, AntiGravity) | `--transport stdio` (default)   |
| Remote/networked access                               | `--transport http`              |
| Web-based MCP clients                                 | `--transport http`              |
| Multiple concurrent clients                           | `--transport http`              |
| Serverless/stateless deployments                      | `--transport http --stateless`  |

---

## Starting the Server

> **v4.0.0 Startup Invariants:** `--transport http` requires `--allowed-io-roots` (or `ALLOWED_IO_ROOTS`) at startup. Binding to a non-loopback host (such as `MCP_HOST=0.0.0.0` in Docker) also requires authentication (`--oauth-enabled` or `--auth-token` / `MCP_AUTH_TOKEN`) unless `--allow-unauthenticated-network` is explicitly passed for local development.

### CLI

```bash
node dist/cli.js \
  --transport http \
  --port 3000 \
  --allowed-io-roots /tmp/postgres-mcp \
  --postgres "postgres://user:pass@localhost:5432/db"
```

### Docker (Local Development Without Auth)

```bash
docker run --rm -p 3000:3000 \
  -e POSTGRES_URL=postgres://user:pass@host.docker.internal:5432/db \
  -e ALLOWED_IO_ROOTS=/tmp \
  -e MCP_HOST=0.0.0.0 \
  writenotenow/postgres-mcp:latest \
  --transport http --port 3000 --allow-unauthenticated-network
```

### With Simple Bearer Auth

```bash
docker run --rm -p 3000:3000 \
  -e POSTGRES_URL=postgres://user:pass@host.docker.internal:5432/db \
  -e ALLOWED_IO_ROOTS=/tmp \
  -e MCP_HOST=0.0.0.0 \
  -e MCP_AUTH_TOKEN=my-secret-token \
  writenotenow/postgres-mcp:latest \
  --transport http --port 3000
```

### Stateless Mode

```bash
node dist/cli.js \
  --transport http \
  --port 3000 \
  --stateless \
  --allowed-io-roots /tmp/postgres-mcp \
  --postgres "postgres://user:pass@localhost:5432/db"
```

> **Docker Note:** Use `host.docker.internal` to connect to PostgreSQL running on your host machine.

---

## Streamable HTTP (`MCP 2025-11-25`)

Single-endpoint protocol using the `Mcp-Session-Id` header for session management.

### Endpoints

| Method   | Endpoint | Purpose                                                      |
| -------- | -------- | ------------------------------------------------------------ |
| `POST`   | `/mcp`   | JSON-RPC requests (initialize, tools/list, tools/call, etc.) |
| `GET`    | `/mcp`   | SSE stream for server-initiated notifications                |
| `DELETE` | `/mcp`   | Session termination                                          |

In **stateless mode** (`--stateless`): `GET /mcp` returns 405 and `DELETE /mcp` returns 204. Each `POST /mcp` creates a fresh transport with no session persistence.

### Session Lifecycle

1. **Initialize** — `POST /mcp` with `initialize` request (no session header)
2. **Receive Session ID** — Server responds with `Mcp-Session-Id` header
3. **Send Notification** — `POST /mcp` with `notifications/initialized` (include session header)
4. **Use Tools** — `POST /mcp` with `tools/list`, `tools/call`, etc. (include session header)
5. **Terminate** — `DELETE /mcp` (include session header)

### Session Management (`StreamableSessionManager`)

Stateful sessions are managed by `StreamableSessionManager`, which isolates an independent `PostgresMcpServer` instance per session over a shared `PostgresAdapter` connection pool:

- **Principal-bound `Mcp-Session-Id`:** Every initialized session is bound to the caller's authenticated principal (OAuth `sub`/`client_id` or bearer identity). Cross-principal session reuse is rejected with `403 Forbidden`.
- **Session quotas:** Enforces a global cap of **`1,000` active sessions** and a **`50` per-principal** session quota to prevent session-exhaustion DoS.
- **Timeouts & background eviction:** Sessions expire after a **`30-minute` idle timeout** or a **`24-hour` absolute TTL**, enforced by a **`1-minute` background sweep**.
- **In-flight streaming guard (`inFlightRequests`):** Active requests increment an `inFlightRequests` reference counter so long-running queries or SSE notifications are never prematurely evicted mid-stream during idle sweeps.

### Example: Initialize

```bash
curl -X POST http://localhost:3000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
      "protocolVersion": "2025-11-25",
      "capabilities": {},
      "clientInfo": {"name": "my-client", "version": "1.0"}
    }
  }'
```

---

## Health Endpoint

| Method | Endpoint  | Purpose                                          |
| ------ | --------- | ------------------------------------------------ |
| `GET`  | `/health` | Health check (bypasses rate limiting, always available for monitoring) |

```bash
curl http://localhost:3000/health
```

```json
{
  "status": "healthy",
  "timestamp": "2026-04-17T12:00:00.000Z",
  "oauthEnabled": false
}
```

**Docker HEALTHCHECK:** When running with `--transport http`, the Docker image uses native `node -e "fetch(...)"` to verify the `/health` endpoint. In stdio mode, it falls back to a Node.js process check.

---

## Prometheus `/metrics` & OpenTelemetry

- **Prometheus `/metrics` (`--metrics-export prometheus` / `MCP_METRICS_EXPORT=prometheus`):**
  - In **HTTP mode** (`--transport http`), exposes `GET|HEAD /metrics` in Prometheus v0.0.4 text exposition format (`35` metric families) on the main HTTP server port (protected by bearer token or OAuth 2.1 `read` scope when authentication is configured; exempt from per-IP rate limiting).
  - In **stdio mode** (`--transport stdio`), starts a dedicated metrics HTTP listener bound to `--server-host` / `MCP_HOST` (default `127.0.0.1`) on `--metrics-port` / `MCP_METRICS_PORT` (default `9464`), honoring `MCP_ALLOWED_HOSTS` / `ALLOWED_HOSTS`.
- **OpenTelemetry (`--opentelemetry` / `MCP_OPENTELEMETRY=true`):** Enables `@modelcontextprotocol/server` v2.5.0 OTel spans/metrics alongside `@opentelemetry/api` `gen_ai.server.*` instruments (`src/observability/otel-instruments.ts`). Because `postgres-mcp` ships only `@opentelemetry/api`, preload your own OTel Node SDK via `NODE_OPTIONS="--import ./otel-register.mjs"` to export via OTLP. See [Observability](Observability).

---

## Configuration

### Environment Variables

| Variable                            | Default     | Description                                                                                                                   |
| ----------------------------------- | ----------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `ALLOWED_IO_ROOTS`                  | —           | **Required** (`--allowed-io-roots`). Comma- or path-delimiter-separated host directories permitted for audit/backup/COPY I/O  |
| `MCP_HOST`                          | `127.0.0.1` | Server bind host (`--server-host`; use `0.0.0.0` for containers; also binds stdio `/metrics`)                                 |
| `PORT`                              | `3000`      | HTTP server listen port (`--port`)                                                                                            |
| `LOG_LEVEL`                         | `info`      | RFC 5424 log level (`debug`, `info`, `notice`, `warning`, `error`, `critical`, `alert`, `emergency`)                          |
| `MCP_CONFIG_FILE`                   | —           | Declarative `.yaml`/`.yml`/`.json` config file (`--config <path>`, `CLI > env > file > defaults`; inspect via `--dump-config`) |
| `MCP_AUTH_TOKEN`                    | —           | Simple bearer authentication token (`--auth-token`) when OAuth 2.1 is not enabled                                             |
| `MCP_ALLOW_UNAUTHENTICATED_NETWORK` | `false`     | Explicit opt-in (`--allow-unauthenticated-network`) required to bind non-loopback `MCP_HOST` without OAuth or bearer auth     |
| `MCP_ALLOWED_HOSTS`                 | Loopback    | Comma-separated `Host` header allowlist (`--allowed-hosts`) for DNS rebinding protection                                      |
| `MCP_ENABLE_HSTS`                   | `false`     | Enable `Strict-Transport-Security` header (`--enable-hsts`) when running behind HTTPS                                         |
| `TRUST_PROXY`                       | `false`     | Trust `X-Forwarded-For` client IP (`--trust-proxy`, walks right-to-left choosing rightmost non-private IP)                    |
| `MCP_METRICS_EXPORT`                | —           | Set to `prometheus` (`--metrics-export prometheus`) to expose Prometheus `/metrics`                                           |
| `MCP_METRICS_PORT`                  | `9464`      | Prometheus `/metrics` listener port in `stdio` mode (`--metrics-port`, binds to `MCP_HOST`)                                   |
| `MCP_OPENTELEMETRY`                 | `false`     | Enable OpenTelemetry tracing and metrics instrumentation (`--opentelemetry`)                                                  |
| `MCP_RATE_LIMIT_MAX`                | `100`       | Maximum HTTP requests per 1-minute window per client IP                                                                       |
| `MCP_REQUEST_TIMEOUT`               | `120000`    | HTTP request timeout in milliseconds (120s)                                                                                   |
| `MCP_HEADERS_TIMEOUT`               | `66000`     | HTTP headers timeout in milliseconds (66s Slowloris protection)                                                               |

### Security Options

| Feature              | Default  | Description                                                     |
| -------------------- | -------- | --------------------------------------------------------------- |
| Rate limiting        | Enabled  | Per-IP request throttling with Retry-After header on 429        |
| Body size limit      | 1 MB     | Maximum request body size                                       |
| CORS                 | Enabled  | Cross-origin request headers (supports wildcard subdomains)     |
| HSTS                 | Disabled | HTTP Strict Transport Security (opt-in via `enableHSTS`)        |
| Trust proxy          | Disabled | X-Forwarded-For client IP extraction (opt-in via `trustProxy`)  |
| Server timeouts      | Enabled  | Request (120s), keep-alive (65s), and headers (66s) timeouts    |
| Security headers     | Enabled  | 7 headers: X-Content-Type-Options, X-Frame-Options, CSP, Cache-Control, Referrer-Policy (no-referrer), Permissions-Policy, opt-in HSTS |
| Health check bypass  | Enabled  | `/health` always serves regardless of rate-limit state          |

See [OAuth-and-Security](OAuth-and-Security) for OAuth 2.1 authentication configuration.

## Testing & Coverage

The HTTP transport is verified through a dual-testing model to ensure complete protocol compliance without sacrificing test stability:

1. **Unit Testing (Vitest)**: Core adapter logic, input validation, schemas, and routing are rigorously unit-tested, generating the repository's primary `LCOV` coverage metrics (>90%).
2. **E2E Validation (Playwright)**: End-to-end integration is verified using Playwright. This suite launches a standalone `dist/cli.js` background process and uses `@modelcontextprotocol/server` and `@modelcontextprotocol/client` v2.5.0 to connect to it acting as a live client.

Because the E2E server runs in an isolated Node process, its execution paths do not artificially inflate the Vitest line coverage numbers. However, the E2E suite provides absolute **pass/fail functional guarantees** over the server's network boundaries, including:

- CORS and security header injection (7 headers)
- Body parsing limit enforcement (413 Payload Too Large)
- Streamable HTTP (`2025-11-25`) principal-bound session tracking, idle/TTL eviction, and quotas
- Rate limiting with Retry-After and health-check bypass
- HSTS opt-in behavior
- Referrer-Policy enforcement (no-referrer)
- trustProxy X-Forwarded-For handling
- Live tool dispatching through the active socket
- Payload contract validation (response shapes for all 25 tool groups)
- Bearer token authentication (`--auth-token`) with public path exemptions
- Stateless mode (`--stateless`) endpoint restrictions

This yields an effective `~100%` functional coverage safety net for the HTTP transport layer in real-world conditions.

---

## Related

- **[Quick-Start](Quick-Start)** — Installation and stdio configuration
- **[OAuth-and-Security](OAuth-and-Security)** — Protecting HTTP endpoints with OAuth 2.1
- **[Troubleshooting](Troubleshooting)** — HTTP transport connection issues
