---
name: principles
description: "User-invoked index of vendored pstack engineering principles. Invoke /principles or name a principle id; load only needed references/. Does not replace org gates."
disable-model-invocation: true
---

> **Org intake (tech-team):** Upstream https://github.com/cursor/plugins/tree/2f87c854fe3e2fcda44ca86b46ede35aad3c46b7/pstack/skills (MIT © Lauren Tan / pstack). Pack: `ai/cursor/tech-team/skills/principles/`. Id: `principles`. **User invoke only** (`/principles` or ask); does **not** replace named org systems. **Org gates win.** Keep `disable-model-invocation: true`. Adapt: `skills/pstack-intake/references/` (no matrix paste).

# Principles

Merged index of 24 vendored `principle-*` skills. **Do not** force-load all bodies into always-on context.

## How to invoke

- `/principles` — this index (orient + pick ids).
- Name a principle id (e.g. `/principle-fix-root-causes` or ask for that id) — read **only** `references/<id>.md`.
- Details live under `skills/principles/references/`. Load on demand; one file per principle.
- Conflicts / dual-load / adapters: `skills/pstack-intake/references/` (full SoT). See `skills/pstack-intake/`.

## Index

| id | title | reference |
|----|-------|-----------|
| `principle-attack-the-premise` | Attack the Premise | `principle-attack-the-premise.md` |
| `principle-boundary-discipline` | Boundary Discipline | `principle-boundary-discipline.md` |
| `principle-build-the-lever` | Build the Lever | `principle-build-the-lever.md` |
| `principle-encode-lessons-in-structure` | Encode Lessons in Structure | `principle-encode-lessons-in-structure.md` |
| `principle-exhaust-the-design-space` | Exhaust the Design Space | `principle-exhaust-the-design-space.md` |
| `principle-experience-first` | Experience First | `principle-experience-first.md` |
| `principle-explain-the-number` | Explain the Number | `principle-explain-the-number.md` |
| `principle-fix-root-causes` | Fix Root Causes | `principle-fix-root-causes.md` |
| `principle-foundational-thinking` | Foundational Thinking | `principle-foundational-thinking.md` |
| `principle-guard-the-context-window` | Guard the Context Window | `principle-guard-the-context-window.md` |
| `principle-laziness-protocol` | Laziness Protocol | `principle-laziness-protocol.md` |
| `principle-make-operations-idempotent` | Make Operations Idempotent | `principle-make-operations-idempotent.md` |
| `principle-migrate-callers-then-delete-legacy-apis` | Migrate Callers Then Delete Legacy APIs | `principle-migrate-callers-then-delete-legacy-apis.md` |
| `principle-minimize-reader-load` | Minimize Reader Load | `principle-minimize-reader-load.md` |
| `principle-model-the-domain` | Model the Domain | `principle-model-the-domain.md` |
| `principle-never-block-on-the-human` | Never Block on the Human (org-gated) | `principle-never-block-on-the-human.md` |
| `principle-outcome-oriented-execution` | Outcome-Oriented Execution | `principle-outcome-oriented-execution.md` |
| `principle-prove-it-works` | Prove It Works | `principle-prove-it-works.md` |
| `principle-redesign-from-first-principles` | Redesign From First Principles | `principle-redesign-from-first-principles.md` |
| `principle-separate-before-serializing-shared-state` | Separate Before Serializing Shared State | `principle-separate-before-serializing-shared-state.md` |
| `principle-sequence-verifiable-units` | Sequence work into verifiable units | `principle-sequence-verifiable-units.md` |
| `principle-subtract-before-you-add` | Subtract Before You Add | `principle-subtract-before-you-add.md` |
| `principle-test-behavior-not-implementation` | Test Behavior, Not Implementation | `principle-test-behavior-not-implementation.md` |
| `principle-type-system-discipline` | Type System Discipline | `principle-type-system-discipline.md` |

## Load rule

When applying a principle: open its `references/` file, follow that body, then stop. Do not preload sibling principles unless the user names them.
