---
name: tdd
description: "Use only when the user explicitly asks for TDD, a failing test, or a regression test, OR when the bug has an obvious cheap local test target. Skip when the test path is unclear, expensive, integration-heavy, or not requested."
disable-model-invocation: true
---

> **Org intake (tech-team):** Upstream pstack pin `2f87c85` / skill `tdd` (MIT © Lauren Tan / pstack; URL in NOTICE). Pack: `ai/cursor/tech-team/skills/tdd/`. Id: `tdd`. **User invoke only** (`/tdd` or ask); does **not** replace named org systems. **Org gates win.** Keep `disable-model-invocation: true`. Adapt: `skills/pstack-intake/references/` (no matrix paste).
> **Hard scope:** red/green via named implementer `Task`. Phased work stays under `tech-lead` — no bypass. No `generalPurpose`.

# TDD

DotMate / tech-team **test-first bug fix** helper. Aligns with org `testing.mdc`: focused regression that fails before the fix and passes after. Cheap local path only. Prefer no new test over a bad test.

**Orchestration (do not re-route):**

- Localized red → green → verify: `Task` → `staff-engineer` (or project `dev-*` when present). Child emits `subagent-response-protocol` envelope.
- Phased / plan-bound / multi-root / architecture work already under `cto` plan or orchestration signals → route through **`tech-lead`** (or continue existing tech-lead episode). **Never** bypass `tech-lead` with inline `/tdd` product mutations.
- Main chat orchestrates only; product mutations via `Task` implementers (`main-chat-orchestration-boundary`).
- **Forbid live spawn of** `generalPurpose`, `poteto-agent`, `comment-sicko`, or `environment: cloud`. Named org agents + local default only — `skills/pstack-intake/references/adapter-task-rewrite.md`.

## When to skip

Do not force a test when impractical: broad harness setup, brittle mocks, slow E2E-only infra, production-only state, vague reproduction, or large unrelated fixture churn. Use the closest useful verification instead and say why.

## Workflow

1. **Understand the bug.** Intended vs current behavior, affected path, smallest observable reproduction.
2. **Choose the narrowest executable check.** Prefer existing unit / component / integration / regression patterns for that codepath. If no practical path is obvious, do not invent a heavy harness just for this skill.
3. **Red (failing test first).** `Task` `staff-engineer` / `dev-*` to add the smallest focused test that encodes intended behavior (not the current wrong implementation). Confirm it fails for the intended reason before production edits.
4. **Green (fix).** Same implementer lane (or tech-lead-routed implementer when phased): smallest production change that satisfies the test while preserving nearby contracts.
5. **Rerun.** Confirm the regression now passes. Run nearby project test commands already used for that path (`testing.mdc` verification before claiming done).

Parent parses child envelopes (one reformat retry; strip `_marker` before user-facing summary). Do not dump raw YAML to the operator.

## Guardrails

- Do not change tests merely to match a wrong implementation.
- Do not weaken existing assertions unless expected behavior genuinely changed and the reason is clear.
- Keep the regression focused on the bug — no broad fixture churn.
- Flaky bugs: make the check deterministic where possible; document the signal locked down.
- Broader failure class: land focused regression first, then consider sibling coverage.
- Silence ≠ approval at plan checkpoints; `/tdd` does not authorize skipping CRO / tech-lead gates.

## Final response

Report evidence, not just outcome:

- Failing-before test/check name + failure signal.
- Passing-after run + nearby validation.
- If failing-before could not be shown: why + closest regression check used instead.

## Pointers

- Task rewrite: `skills/pstack-intake/references/adapter-task-rewrite.md`
- Conflicts: `skills/pstack-intake/references/conflict-matrix.md`
