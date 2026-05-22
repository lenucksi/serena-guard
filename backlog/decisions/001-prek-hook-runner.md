---
id: 001
status: accepted
title: Use prek as git hook runner instead of pre-commit
context: >
  serena-guard needed a git hook runner for code quality checks (lint, format,
  type-check, tests). The Rust-based pre-commit ecosystem was the default choice
  but prek offers faster execution, workspace-aware multi-repo support, built-in
  hooks without external repos, and native TOML configuration.
decision: >
  Use prek as the hook runner. The TOML config follows the same pattern as
  `/home/jo/kit/homeass/rig-for-red/prek.toml` but adapted for TypeScript/Bun:
  biome instead of ruff, tsc instead of mypy, and guard-core tests.
consequences:
  - Positive: Faster hook execution, no Python/venv required, workspace mode,
    consistent config pattern across projects (rig-for-red, serena-guard)
  - Positive: CI runs the same hooks via `prek-action`
  - Neutral: Team must install prek (Rust binary) — already standard tool
