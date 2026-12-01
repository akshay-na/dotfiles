---
name: how
description: "Use for \"how does X work\", runtime / subsystem walkthroughs before changing something, and placement / ownership / layering questions (\"where should this live\", \"which package owns this\", \"is this the right layer\"). Builds an onboarding mental model from local code. Pair with /why for motivation."
disable-model-invocation: true
---

> **Org intake (tech-team):** Upstream pstack pin `2f87c85` / skill `how` (MIT © Lauren Tan / pstack; URL in NOTICE). Pack: `ai/cursor/tech-team/skills/how/`. Id: `how`. **User invoke only** (`/how` or ask); does **not** replace named org systems. **Org gates win.** Keep `disable-model-invocation: true`. Adapt: `skills/pstack-intake/references/` (no matrix paste).
> **Hard scope:** slash/local walkthrough only. Product mutations → `cto` → CRO → `tech-lead` → implementers. Review → `code-reviewer`. Bug hunt → user-only `bug-bot`. No main-chat product edits.

# How

Org-native DotMate / tech-team workflow for **runtime / subsystem walkthrough** and **placement / ownership / layering** ("where should this live"). Explains how code runs and where new pieces belong. Pair with `/why` for motivation / decision rationale — this skill does **not** dig git/PR history for "why".

**Orchestration context (do not re-route):** Planning entrypoint `cto` → CRO → `tech-lead` → implementers (`staff-engineer` / project `dev-*`). Review → `code-reviewer`. Bug hunt → user-invoked `bug-bot` only. Main chat orchestrates; product mutations only via `Task` implementers. This skill is **read-only explain** — never implement, patch, or "just fix it" from `/how`.

## Phase 1 — Frame

- Separate **how** (runtime flow, ownership, layering) from **why** (rationale → `/why`).
- If the ask is ambiguous, state your interpretation in one short line and proceed; user can redirect.
- Scope the walkthrough: entrypoints, packages, modules, or a placement question. Prefer one subsystem per run.
- If the ask is clearly redesign / phased architecture / security-sensitive reshape → stop and hand off to `cto` (or `/architect` consult under `cto` / `vp-architecture`). Do **not** sketch-and-implement from `/how`.

## Phase 2 — Local explore (`Task`, read-only)

Spawn one `Task` with `subagent_type: staff-engineer` (or project `dev-*` / `explore` when that role exists and owns the tree) in **read-only** posture. No product mutations in the child. Prefer a single walkthrough agent; fan-out only when subsystems are disjoint.

Give the child the user's question plus this brief:

> You are writing an architectural explanation for a senior engineer. Explore the local codebase (in-repo files, call graphs on disk). Write an explanation that a senior engineer unfamiliar with this area could read and walk away with a solid mental model — architecture, runtime flow, ownership, and layering clear enough to start work confidently. Cover placement if asked ("where should this live"). Read-only. If external docs / HTTP / library manuals are required, do **not** fetch them — report the need so the parent can `Task` `vp-research`. Emit a single fenced `subagent-response-protocol` YAML envelope as your only parent-visible output.

Child **must** emit a single fenced `subagent-response-protocol` YAML envelope. Parent parses per that protocol (one reformat retry on malformed; strip `_marker` before any user-facing text).

Task rewrite: `skills/pstack-intake/references/adapter-task-rewrite.md` (named org agents; local; envelopes; no peer lateral; agent-task-spec + REF).

**Parallelism:** if fan-out is needed, use named org agents + `parallel-dispatch` / subagent caps with disjoint `touches[]` — **not** upstream cloud generic workers or marketplace stand-ins.

## Phase 3 — Broker gate (external only)

**Local OK:** in-repo files, call graphs on disk, workspace tools that stay on-tree.

**External docs / HTTP / library manuals** → `Task` `vp-research` only. No leaf-side HTTP/docs MCP retrieval from this skill or its walkthrough child.

Broker: `skills/pstack-intake/references/adapter-broker-vp-research.md` (Task `vp-research` only).

## Phase 4 — Present

- Present the walkthrough to the user in **caveman full + ADHD-scannable** shape (operator readability).
- Strip `_marker`. Do **not** dump the raw child YAML envelope.
- Light edits for clarity / conversation context OK; do not substantially rewrite the child's substance.
- Merge any `vp-research` citations when external docs were needed.
- Answer placement/ownership/layering explicitly when that was in scope.

## Stop conditions (hard)

- **No** product edits, patches, refactors, or silent "I'll just fix it" from `/how`.
- **No** main-chat mutations teaching — orchestrate via `Task` only when work continues elsewhere.
- Walkthrough reveals redesign / multi-phase / security-arch work → hand off to `cto` / `/architect`; do not implement here.
- Review requests → `code-reviewer`. Bug hunts → user-only `bug-bot`. Do not auto-dispatch those from this skill.

## Pointers

- Broker: `skills/pstack-intake/references/adapter-broker-vp-research.md`
- Task rewrite: `skills/pstack-intake/references/adapter-task-rewrite.md`
- Conflicts: `skills/pstack-intake/references/conflict-matrix.md`
