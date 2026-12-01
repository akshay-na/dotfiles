---
name: correct
description: "Stop agents repeating the same repo mistakes by routing fixes into lint, tests, hooks, or rule-enforcement — not a free-form rewrite bot. Use for /correct, 'encode this correction', 'make that mistake fail CI'."
disable-model-invocation: true
---

> **Org intake (tech-team):** Upstream https://github.com/cursor/plugins/tree/2f87c854fe3e2fcda44ca86b46ede35aad3c46b7/pstack/skills/correct (MIT © Lauren Tan / pstack). Pack: `ai/cursor/tech-team/skills/correct/`. Id: `correct`. **User invoke only** (`/correct` or ask); does **not** replace named org systems. **Org gates win.** Keep `disable-model-invocation: true`. Adapt: `skills/pstack-intake/references/` (no matrix paste).
> **Hard scope:** enforcement route only (lint/test/hook/rule). Not free-form product rewrite. Pack skill edits need `approve pack skill edit: <id>`.

# Correct

**Make the recurring mistake fail locally** (lint, test, hook, or `rule-enforcement`) so agents stop repeating it. This skill **routes**; it does not become an unsupervised rewrite bot.

## What this is / is not

| Do | Do not |
|----|--------|
| Name the failure mode + evidence (chat, CI, review finding) | Silent broad refactors |
| Prefer repo checks already in tree (ESLint, pytest, make targets, githooks) | Invent marketplace plugins or `~/.cursor/plugins/` deps |
| Use `skills/rule-enforcement` patterns for glob/priority gates | Spawn `generalPurpose` / `poteto-agent` |
| Hand product mutations to `Task` `staff-engineer` / `dev-*` after user intent | Bypass `cto` / CRO for phased / arch / security work |

## Steps

1. **Pin the mistake.** One sentence: what agents keep doing wrong; cite path/test/log if known.
2. **Choose the cheapest durable gate.** Order: existing lint rule → new focused test → hook/preflight → project rule under `<project>/.cursor/rules/` → project-local skill. Prefer structure over more prose (`/principles` → `principle-encode-lessons-in-structure`).
3. **Propose.** Show the proposed check + `touches[]`. If the fix is “edit pack skill X”, stop for `approve pack skill edit: <id>`. Prefer project-local generated skills when a skill is the right shape.
4. **Implement via org path.** Localized check → `Task` `staff-engineer`. Multi-phase / policy → hand off `cto`. Review of the gate → `code-reviewer` when asked.
5. **Verify.** Run the named lint/test/make target once; report pass/fail. No claim of “corrected” without a runnable check.

Conflicts: `skills/pstack-intake/references/conflict-matrix.md` (full SoT).
