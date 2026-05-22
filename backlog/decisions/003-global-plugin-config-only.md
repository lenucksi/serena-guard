---
id: 003
status: accepted
title: Keep opencode plugin config only in global config, not per-project
context: >
  Backlog.md's project-level `opencode.json` had `plugin: ["./hooks/backlog-guard/opencode-plugin.js"]`
  which replaced the entire global plugin array (snip, serena-guard, backlog-guard, agentmemory)
  when working from that project. JSON config merging treats arrays as atomic values —
  the project array does not concatenate with the global array.
decision: >
  Remove the `plugin` key from Backlog.md's project-level `opencode.json`.
  All plugins are configured exclusively in `~/.config/opencode/opencode.json`
  (global config). No project should define its own `plugin` array unless it
  intentionally wants to isolate itself from global plugins.
consequences:
  - Positive: All plugins load regardless of which project opencode is started from
  - Positive: Single source of truth for plugin configuration
  - Negative: A project that genuinely needs different plugins must explicitly
    list all desired plugins (cannot just add one)
  - Note: This applies to opencode's array merging behavior; object keys (like MCP servers)
    do merge correctly by key name
