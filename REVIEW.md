# Code Review Guide (`woodpecker-ci-mcp`)

## What failure means in this repo
- **Secret leaks**: logging tokens or request bodies (CI secret values pass through this server).
- **Woodpecker 3.x schema drift**: inventing API field names from memory instead of checking Woodpecker 3.18 source, or adding strict typed structs without defaults where `serde_json::Value` pass-through belongs.
- **Router / path-encoding bugs**: dropping `#[tool_handler(router = self.tool_router)]`, omitting `encode_segment`, or renaming release asset filenames expected by the plugin bootstrap.

## Review rules
- **Evidence required**: cite a specific `file:line` for every behavioral claim or defect.
- **Nit cap (max 5, non-blocking)**: style, naming, and minor cleanups are nits — report at most 5 and never return `changes_requested` for nits alone.
- **Blocking vs non-blocking**: request changes only for concrete correctness, security/safety, protocol/ABI compatibility, or missing-test issues.
