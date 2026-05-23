# Wiki Changelog

## 2026-05-23: Fleet-Standard Code Mode Security Hardening

The `postgres-mcp.wiki` documentation has been updated to reflect the fleet-standard security hardening applied to the Code Mode sandbox.

### Key Documentation Changes
- **Code Mode Security** (`Code-Mode.md`): Replaced brief security bullet list with comprehensive defense-in-depth breakdown — V8 `codeGeneration` restrictions, frozen prototypes (30 builtins), Proxy nullification, 18 static blocked patterns (including bracket-notation constructor), streaming egress boundary enforcement (`CODE_MODE_MAX_RESULT_SIZE`), RPC allowlist validation, and `CODEMODE_ISOLATION`/`CODE_MODE_MAX_RESULT_SIZE` configuration table.
- **OAuth & Security** (`OAuth-and-Security.md`): Expanded Code Mode Security section with full fleet-standard protection list matching `Code-Mode.md`.

## 2026-05-14: Documentation Parity & Tool Count Synchronization

The `postgres-mcp.wiki` documentation has been updated to fix an inconsistency in the reported tool counts for specific groups, and to accurately map the new groups to the Audit Trail scopes.

### Key Documentation Changes
- **Tool Count Accuracy**: Synchronized the tool counts for `kcache` (7?8), `security` (9?10), `roles` (12?13), and `docstore` (9?10) in the Tool Groups tables across `Home.md` and `Tool-Filtering.md` to properly include the Code Mode modifier.
- **Audit Trail Updates**: Integrated `security`, `roles`, and `docstore` into the OAuth scopes mapping in `Audit-Trail.md`.

## 2026-05-07: Document Store Tool Group Integration

The `postgres-mcp.wiki` documentation has been updated to reflect the addition of the **Document Store tool group** (9 tools), bringing the total to **278 tools across 25 groups**.

### Key Documentation Changes
- **Tool Count Accuracy**: Synchronized all tool (269→278) and group (24→25) references across `Home.md`, `Tool-Filtering.md`, `Tool-Reference.md`, `Code-Mode.md`, `Quick-Start.md`, `HTTP-Transport.md`, and `Troubleshooting.md`.
- **Document Store Tool Group**: Added the `docstore` row to tool groups tables in `Home.md` and `Tool-Filtering.md`, and appended the full 9-tool reference section to `Tool-Reference.md`.
- **Code Mode API**: Added `pg.docstore` API group documentation to `Code-Mode.md` with all 9 method mappings.
- **Resources & Prompts**: Added `postgres://docstore` resource and `pg_setup_docstore` prompt to `Resources-and-Prompts.md`.

## 2026-05-07: Roles Tool Group Integration

The `postgres-mcp.wiki` documentation has been updated to reflect the addition of the **Roles tool group** (12 tools), bringing the total to **269 tools across 24 groups**.

### Key Documentation Changes
- **Tool Count Accuracy**: Synchronized all tool (257→269) and group (23→24) references across `Home.md`, `Tool-Filtering.md`, `Tool-Reference.md`, `Code-Mode.md`, `Quick-Start.md`, `HTTP-Transport.md`, and `Troubleshooting.md`.
- **Roles Tool Group**: Added the `roles` row to tool groups tables in `Home.md` and `Tool-Filtering.md`, and appended the full 12-tool reference section to `Tool-Reference.md`.
- **Code Mode API**: Added `pg.roles` API group documentation to `Code-Mode.md` with all 12 method mappings.
- **Bug Fix**: Corrected `kcache` tool count from 8 to 7 across all pages.

## 2026-05-07: Security Tool Group Integration

The `postgres-mcp.wiki` documentation has been comprehensively updated to reflect the addition of the **Security tool group** (9 tools), bringing the total to **257 tools across 23 groups**.

### Key Documentation Changes
- **Tool Count Accuracy**: Synchronized all tool (248→257) and group (22→23) references across `Home.md`, `Tool-Filtering.md`, `Tool-Reference.md`, `Code-Mode.md`, `Quick-Start.md`, `HTTP-Transport.md`, and `Troubleshooting.md`.
- **Security Tool Group**: Added the `security` row to tool groups tables in `Home.md` and `Tool-Filtering.md`, and appended the full 9-tool reference section to `Tool-Reference.md`.
- **Code Mode API**: Added `pg.security` API group documentation to `Code-Mode.md` with all 9 method mappings.

## 2026-04-05: Documentation Parity Sync

The `postgres-mcp.wiki` documentation has been thoroughly audited and synchronized to align exactly with the latest `v3.0.0` repository source of truths.

### Key Documentation Changes
- **Tool Group Descriptions**: Synchronized the detailed descriptions within the Tool Groups table across both `Home.md` and `Tool-Filtering.md` to precisely mirror the canonical descriptions in `README.md`.
- **Resource Count Accuracy**: Corrected a trailing typographical error in the introductory paragraph of `Resources-and-Prompts.md`, explicitly clarifying the total count as **23 MCP Resources** rather than 22.

## 2026-03-31: Architectural & Security Parity Sync for v3.0.0

The `postgres-mcp.wiki` documentation has been comprehensively updated to reflect the architectural leap and production-readiness of the upcoming **v3.0.0** release.

### Key Documentation Changes
- **Marketing Matrix Injection**: The `Home.md` page now prominently features the "🎯 What Sets Us Apart" matrix, ensuring immediate visibility of V8 isolate token savings, 248 token-optimized tools, and deterministic error handling.
- **Code Mode V8 Isolate Verification**: Extensively purged outdated generic "JavaScript sandbox" references across `Code-Mode.md` and `Tool-Filtering.md`, explicitly declaring the use of a secure, true V8 isolate (`worker_threads`).
- **Resource Count Parity**: Rectified lagging resource counts across `Home.md` and `Resources-and-Prompts.md`, accurately bumping the total to 23 with the inclusion of the new `postgres://help/{group}` dynamic resource.
- **Advanced HTTP Security Protections**: Documented critical `MCP_REQUEST_TIMEOUT` and `MCP_HEADERS_TIMEOUT` environment configurations inside `OAuth-and-Security.md` for Slowloris DoS mitigation, alongside the implementation of `validateHostHeader()` for strict DNS rebinding defense.
## 2026-03-29: Wiki Parity Sync for v2.3.0

The `postgres-mcp.wiki` documentation has been thoroughly audited and synchronized with the production-ready v2.3.0 architectural baseline and sources of truth. 

### Key Documentation Changes
- **Tool Count Accuracy**: Reconciled tool counts across `Home.md` and `Tool-Filtering.md` (Introspection to 7, Migration to 7, Backup to 13) to correctly reflect their groups.
- **AI Prompts Expansion**: Added the newly implemented `pg_safe_restore_workflow` to `Resources-and-Prompts.md`, increasing the AI-powered prompt count to 20.
- **Code Mode Architecture**: Updated `Code-Mode.md` and `Performance.md` to clarify the transition from a traditional VM context to the true V8 isolate worker thread architecture.
- **Docker Audit Compliance**: Augmented the Docker installation blocks in `Quick-Start.md` to enforce the `--audit-log` parameter, mirroring the main repository's configuration standards.

## 2026-03-29: Audit Log Rotation Archiving

The `AuditLogger` has been seamlessly updated to support a 5-tiered retention chain natively. Previously, when the active JSONL log exceeded its file size limit, it would be rotated to a single `.1` backup, strictly discarding any older data. 

### Key Documentation Changes
- **Log Archiving Supported**: Audit log rotation now automatically cascades `.1` through `.5`, securely preserving up to 5 complete JSONL log files safely before older data is retired.
- **Log Archiving Formal Verification**: Added deterministic Playwright E2E coverage for the `AuditLogger` file rotation boundary testing cross-file thresholds natively.

## 2026-03-26: Tool Filtering Simplification

The postgres-mcp architecture has fundamentally shifted to a **Code Mode-first** and **groups-centric** model. All legacy predefined "shortcut bundles" (such as `starter`, `dev-schema`, `ai-vector`, etc.) have been completely deprecated and removed from the codebase to reduce maintenance overhead and complexity.

### Key Documentation Changes
- **Shortcuts Removed**: All 16 predefined shortcuts have been eliminated from documentation.
- **Group-Based Filtering**: The `--tool-filter` argument now exclusively accepts specific tool groups (e.g., `core`, `jsonb`, `vector`) or individual tool names.
- **Code Mode Included**: Code Mode (`codemode`) remains the recommended default for maximum token efficiency and is automatically included whenever you filter by group. 
- **Pages Updated**: Refactored examples on *Quick Start*, *Tool Filtering*, *Code Mode*, *Home*, and all four *Extension* pages to utilize the granular group combinations.

For the full list of remaining granular tool groups, see the [Tool Filtering](Tool-Filtering) configuration page.
