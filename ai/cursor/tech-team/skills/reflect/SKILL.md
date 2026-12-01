---
name: reflect
description: "After a finished task or session, turn lessons into durable skill edits the user approves. Prefer project-local generated skills; pack edits need named approve. Use for /reflect, 'encode what we learned', 'don't repeat that mistake next run'."
disable-model-invocation: true
---

> **Org intake (tech-team):** Upstream https://github.com/cursor/plugins/tree/2f87c854fe3e2fcda44ca86b46ede35aad3c46b7/pstack/skills/reflect (MIT © Lauren Tan / pstack). Pack: `ai/cursor/tech-team/skills/reflect/`. Id: `reflect`. **User invoke only** (`/reflect` or ask); does **not** replace named org systems. **Org gates win.** Keep `disable-model-invocation: true`. Adapt: `skills/pstack-intake/references/` (no matrix paste).
> **Hard scope:** encode lessons → skill draft / PR. Pack leaf under `ai/cursor/tech-team/skills/` only after exact `approve pack skill edit: <id>`. Prefer `<project>/.cursor/skills/`.

# Reflect

**Encode what this session taught so the next run does not relearn it.** Not a free rewrite of product code. Not a substitute for `cto` / CRO / `tech-lead`.

## Org write quarantine

1. Prefer **project-local** skills under `<project>/.cursor/skills/` (new or patch).
2. Pack skills under `ai/cursor/tech-team/skills/` (or stowed `~/.cursor/skills/` that map to this pack) → **stop** until the user says exactly `approve pack skill edit: <id>`.
3. Implementation of approved skill edits → `Task` `staff-engineer` (or project `dev-*` via `tech-lead` when orchestration applies). Authoring shape may follow Cursor **create-skill** conventions (frontmatter `name` + `description`, lean body).
4. Never spawn `generalPurpose` / `poteto-agent`. No marketplace plugin paths as live deps.

## Steps

1. **Extract.** From this chat (and cited prior threads only if the user named them): recurring corrections, gates that should have fired, naming/structure lessons that change a future decision. Drop one-off noise.
2. **Classify.** Structural fix (lint/test/check/script) → point at `/correct` or `/principles` → `principle-encode-lessons-in-structure` instead of more prose. Judgment-only rule → skill text.
3. **Draft.** Propose ≤3 concrete skill edits (path + why + before/after intent). Prefer one project-local skill id.
4. **Gate.** Show the draft. Wait for approve. Pack path → require `approve pack skill edit: <id>` before any write.
5. **Ship.** After approve: `Task` `staff-engineer` with disjoint `touches[]`. One PR / scoped change. No silent pack mutation.

Conflicts: `skills/pstack-intake/references/conflict-matrix.md` (full SoT).
