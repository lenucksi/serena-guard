---
id: 002
status: accepted
title: Normalize tool names case-insensitively in serena-guard
context: >
  opencode's `tool.execute.before` plugin hook passes tool names in lowercase
  (e.g., `"read"`, `"edit"`, `"write"`), but the guard compared against uppercase
  strings (`"Read"`, `"Edit"`, `"Write"`). This caused the guard to silently
  pass through all tool calls without blocking.
decision: >
  Normalize the tool name with `rawTool.toLowerCase()` once at the entry points
  of both `evaluate()` and `buildErrorMessage()`. Comparisons use the normalized
  lowercase value; the error message header preserves the original casing from
  the hook input for display.
consequences:
  - Positive: Accepts any casing — lowercase, uppercase, mixed (e.g., "Read", "read", "READ")
  - Positive: Single normalization point, no risk of missed comparisons
  - Positive: Error messages show the tool name as opencode sent it (transparent debugging)
  - Neutral: Tests cover both lowercase and uppercase inputs
