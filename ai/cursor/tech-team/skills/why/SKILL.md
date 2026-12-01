---
name: why
description: "Use for 'why does X work this way', 'why we picked Y', design rationale, regressions, postmortems, or data-backed thresholds. Returns a cited read on decisions and tradeoffs. Use how for runtime behavior."
disable-model-invocation: true
---

> **Org intake (tech-team):** Upstream https://github.com/cursor/plugins/tree/2f87c854fe3e2fcda44ca86b46ede35aad3c46b7/pstack/skills/why (MIT © Lauren Tan / pstack). Pack: `ai/cursor/tech-team/skills/why/`. Id: `why`. **User invoke only** (`/why` or ask); does **not** replace named org systems. **Org gates win.** Keep `disable-model-invocation: true`. Adapt: `skills/pstack-intake/references/` (no matrix paste).

# Why — decision archaeology

**Read/explain only.** Cite the record (commits, ADRs, brain decisions, PR/issue text on disk). Never implement, never mutate product files, never plan/execute as a substitute for `cto` / CRO / `tech-lead`.

**Org path (context only):** `cto` (plan) → CRO/`cro-loop` → `tech-lead` (exec) → implementers (`staff-engineer` / `dev-*`); `code-reviewer` for review; `bug-bot` = user-only hunt. Main chat does **not** mutate product files — `Task` implementers. Silence ≠ approval; named checkpoints only.

## 1. Frame

- Decision / tradeoff / postmortem / threshold → stay on `/why`.
- Runtime “how does this execute / where does X live?” → hand off to `/how`; do not dual-run.
- State the question in one sentence (what was chosen, when, against what alternatives).

## 2. Local sources first

Search in order; stop when the record answers:

1. **Git** — `git log` / `blame` / introducing + follow-up commits; commit messages and on-disk PR/issue text.
2. **Project docs** — `<project>/.cursor/docs/` ADRs, plans, reviews, runbooks.
3. **Brain** — `~/ai-brain/projects/<slug>/` decisions/constraints via `brain-memory-kb` (`mode: memory`); also relevant `org/global/` if cross-cutting.
4. **In-repo** — README/ARCHITECTURE/comments that state intent (cite; do not invent).

## 3. Optional large-scope archaeology

If the trail spans many modules/history: parent may `Task` `staff-engineer` **read-only** with the framed question + paths. Child **must** emit one fenced `subagent-response-protocol` YAML envelope (caveman ultra). Parent strips `_marker`, presents ADHD-scannable answer (caveman full). No product mutations from that child.

Task rewrite if spawning: `skills/pstack-intake/references/adapter-task-rewrite.md`.

## 4. External docs

Vendor manuals, RFCs, blogs, out-of-tree pages → parent `Task` `vp-research` only. Never leaf-side HTTP/docs MCP/browser fetch or plugin docs paths.

External → `skills/pstack-intake/references/adapter-broker-vp-research.md`.

## 5. Answer shape

- Cite sources (commit SHA, ADR path, brain node, PR/issue id).
- Mark inferences as **inference**; separate from quoted author intent.
- Say what the record does **not** answer.
- User-facing: caveman full + ADHD-scannable. Envelopes stay ultra.

## 6. Stop before change

If the answer implies a phased / arch / security / product change → **explain only**, then tell the operator to invoke `cto` (plan → CRO → `tech-lead`). Do not draft an execution plan or implement from this skill.

Conflicts: `skills/pstack-intake/references/conflict-matrix.md`.
