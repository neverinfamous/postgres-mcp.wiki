# Wiki Changelog

## 2026-03-26: Tool Filtering Simplification

The postgres-mcp architecture has fundamentally shifted to a **Code Mode-first** and **groups-centric** model. All legacy predefined "shortcut bundles" (such as `starter`, `dev-schema`, `ai-vector`, etc.) have been completely deprecated and removed from the codebase to reduce maintenance overhead and complexity.

### Key Documentation Changes
- **Shortcuts Removed**: All 16 predefined shortcuts have been eliminated from documentation.
- **Group-Based Filtering**: The `--tool-filter` argument now exclusively accepts specific tool groups (e.g., `core`, `jsonb`, `vector`) or individual tool names.
- **Code Mode Included**: Code Mode (`codemode`) remains the recommended default for maximum token efficiency and is automatically included whenever you filter by group. 
- **Pages Updated**: Refactored examples on *Quick Start*, *Tool Filtering*, *Code Mode*, *Home*, and all four *Extension* pages to utilize the granular group combinations.

For the full list of remaining granular tool groups, see the [Tool Filtering](Tool-Filtering) configuration page.
