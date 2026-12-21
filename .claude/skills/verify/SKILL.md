---
name: verify
description: Verify a woodpecker-ci-mcp change before committing or tagging.
---

# Verify woodpecker-ci-mcp

1. `cargo fmt --check && cargo clippy --all-targets -- -D warnings`
2. `cargo test`
3. Update `CHANGELOG.md` under `[Unreleased]` for user-visible changes.
