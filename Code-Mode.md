# Code Mode

Code Mode (`pg_execute_code`) enables 70-90% token reduction by executing JavaScript code in a sandboxed environment with direct database access.

---

## Overview

Instead of making multiple individual tool calls, Code Mode lets you write a single JavaScript snippet that:

- Executes multiple queries in sequence
- Processes and transforms results
- Returns structured output

This dramatically reduces token usage in multi-step database operations.

---

## Basic Usage

Code Mode is included in all tool filtering presets by default. To use it, call `pg_execute_code` with your JavaScript code:

```javascript
// Example: Get table stats with row counts
const tables = await pg.query(`
  SELECT tablename FROM pg_tables 
  WHERE schemaname = 'public'
`);

const results = [];
for (const t of tables.rows) {
  const count = await pg.query(
    `SELECT COUNT(*) as cnt FROM ${t.tablename}`
  );
  results.push({
    table: t.tablename,
    rows: count.rows[0].cnt
  });
}

return results;
```

---

## Available API

Inside Code Mode, you have access to:

### `pg.query(sql, params?)`

Execute a parameterized query:

```javascript
const result = await pg.query(
  'SELECT * FROM users WHERE id = $1',
  [userId]
);
return result.rows;
```

### `pg.execute(sql, params?)`

Execute a statement (INSERT, UPDATE, DELETE):

```javascript
await pg.execute(
  'UPDATE users SET last_login = NOW() WHERE id = $1',
  [userId]
);
return { success: true };
```

---

## Isolation Modes

| Mode | Isolation | Recommendation |
|------|-----------|----------------|
| `vm` | Same process | ✅ **Default, recommended** |
| `worker` | Separate V8 thread | ⚠️ Not recommended (incomplete) |

The `vm` mode is fully functional and requires no configuration.

---

## Security Constraints

Code Mode enforces strict security:

### Blocked Operations

- `require()` - No module imports
- `process` - No process access
- `eval()` - No dynamic code execution
- Filesystem access - No file operations
- Network requests - No external HTTP calls

### Access Control

- Requires `admin` OAuth scope
- Rate limited: **60 executions/minute**

---

## Disabling Code Mode

If you don't have admin access or prefer individual tool calls:

```json
{
  "args": ["--tool-filter", "starter,-codemode"]
}
```

---

## AntiGravity Users

> **Important:** AntiGravity does not currently support automatic MCP server instructions.

For optimal Code Mode usage in AntiGravity, manually provide the contents of [`src/constants/ServerInstructions.ts`](https://github.com/neverinfamous/postgresql-mcp/blob/master/src/constants/ServerInstructions.ts) to the agent in your prompt or user rules.

This ensures the AI understands the `pg.query()` and `pg.execute()` APIs available in Code Mode.

---

## Example: Complex Analysis

```javascript
// Analyze query performance across all tables
const stats = await pg.query(`
  SELECT relname, n_live_tup, n_dead_tup, 
         last_vacuum, last_analyze
  FROM pg_stat_user_tables
  ORDER BY n_dead_tup DESC
  LIMIT 10
`);

const analysis = stats.rows.map(row => ({
  table: row.relname,
  liveRows: row.n_live_tup,
  deadRows: row.n_dead_tup,
  bloatRatio: row.n_dead_tup / (row.n_live_tup + row.n_dead_tup + 1),
  needsVacuum: row.n_dead_tup > 1000,
  lastVacuum: row.last_vacuum,
  lastAnalyze: row.last_analyze
}));

return {
  summary: `Found ${analysis.filter(a => a.needsVacuum).length} tables needing vacuum`,
  tables: analysis
};
```

---

## Related

- **[Tool-Filtering](Tool-Filtering)** - Configure tool presets
- **[OAuth-and-Security](OAuth-and-Security)** - Admin scope requirements
