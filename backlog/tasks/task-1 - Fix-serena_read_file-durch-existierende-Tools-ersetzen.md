---
id: TASK-1
title: 'Fix: serena_read_file durch existierende Tools ersetzen'
status: Done
assignee: []
created_date: '2026-05-22 18:37'
updated_date: '2026-05-22 18:37'
labels: []
dependencies: []
modified_files:
  - guard-core.ts
  - opencode-plugin.ts
  - guard-core.test.ts
ordinal: 1000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Der serena guard generierte Hints mit `serena_read_file`, das im opencode-Toolset nicht existiert. AI versucht das Tool wiederholt → "repeated failures" (SG-4a). Zudem war `toRelative` nicht worktree-aware: es nutzte `git rev-parse --show-toplevel` + String-Replace, was bei Symlinks/Worktrees fehlschlägt (SG-4b).
<!-- SECTION:DESCRIPTION:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 `serena_read_file` taucht weder in error hints noch im system prompt auf
- [ ] #2 `toRelative` nutzt `relative(process.cwd())` statt `git rev-parse`
- [ ] #3 Alle 35 Tests passen
- [ ] #4 Build (opencode-plugin.js + claude-hook.js) läuft fehlerfrei
<!-- DOD:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Guard blockt `read` auf .ts → error message enthält `serena_find_symbol` und `serena_search_for_pattern`, nicht `serena_read_file`
- [ ] #2 System prompt listet nur existierende serena tools
- [ ] #3 `toRelative` mit absolutem Pfad im Worktree (z.B. via Symlink) gibt korrekten relativen Pfad zurück
<!-- AC:END -->
