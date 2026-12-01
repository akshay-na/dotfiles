---
name: caveman
description: >
  Level switcher for caveman communication. Invoke /caveman lite|full|ultra
  or stop phrases. Source of truth is rules/caveman.mdc — do not duplicate.
disable-model-invocation: true
---

# Caveman (level switcher)

**SoT:** `rules/caveman.mdc` (always-on). This skill only switches intensity.

## Switch

- `/caveman lite` — tight prose; keep articles + full sentences
- `/caveman full` — classic caveman (main-chat default)
- `/caveman ultra` — max compression (subagent / envelope default)

## Stop

- `stop caveman`
- `normal mode`

Level persists until changed or session end. Code/commits/PRs stay normal.
Do not restate rule body here.
