---
name: no-comments
description: "User-invoke comment hygiene: Task staff-engineer (implement) or code-reviewer (read-only report) to cull comments, apply accepted kills, and offer encodings for claimed constraints. Does not vendor comment-sicko."
disable-model-invocation: true
---

> **Org intake (tech-team):** Upstream https://github.com/cursor/plugins/tree/2f87c854fe3e2fcda44ca86b46ede35aad3c46b7/pstack/skills/no-comments (MIT © Lauren Tan / pstack). Pack: `ai/cursor/tech-team/skills/no-comments/`. Id: `no-comments`. **User invoke only** (`/no-comments` or ask); does **not** replace named org systems. **Org gates win.** Keep `disable-model-invocation: true`. Adapt: `skills/pstack-intake/references/` (no matrix paste).
> **Hard scope:** slash/local only. Never auto-run inside `code-reviewer` / review pipelines. Product mutations → `Task` implementers only.

# No comments — comment hygiene

**User-invoke helper.** Cull noise comments; keep the exception leash; flag reshape debt as `MUST KILL`. Orchestrate like a thin `tech-lead` slice — main chat frames and gates; **never** mutates product trees.

**Spawn lanes (only):**
- `Task` `staff-engineer` — hygiene implement (kills, accepted fixes, encodings after approval)
- `Task` `code-reviewer` — read-only cull report (`MUST KILL` flags; **no** application-code edits)

**Forbid live spawn of:** `comment-sicko` (deprecated persona — **not** shipped), `poteto-agent`, `generalPurpose`, or `environment: cloud`. Rewrite notes → adapter below. Do **not** create a `comment-sicko` agent.

Task rewrite: `skills/pstack-intake/references/adapter-task-rewrite.md` (named org agents; local; envelopes; no peer lateral; agent-task-spec + REF).

## Keep exceptions (only leash)

- Legal or license headers.
- Non-obvious behavior forced by an external dependency, platform, vendor, or protocol we cannot reshape (**foreign** constraints). Surprises in **our** code are **not** keeps — flag reshape (`MUST KILL`).
- `// prettier-ignore`. Lint suppressions survive only when the rule is faulty, pedantic, or style-only.
- Doc comments that define a public API contract.
- Issue or RFC links that explain a constraint code cannot express.

When unsure a keep applies, the comment dies. Everything else is meat.

## Scope

Caller-named files or diff. Else: current diff vs base branch (default `main`), including working tree.

## Workflow

Open a short todolist (Frame → Cull → Gate → Shape → Implement → Encode → Report) before spawning.

### 1. Frame

State scope, keep-exception list, and lane (`staff-engineer` implement vs `code-reviewer` report-only). Shape the child brief after `templates/agent-task-spec-v1.yml.tmpl`. Child **must** emit one fenced `subagent-response-protocol` YAML envelope.

### 2. Cull

Dispatch the chosen lane. Pass scope + keep exceptions. Report-only lane: comments + `MUST KILL` reasons only — reject any application-code edits from that seat.

### 3. Gate (parent / main chat)

Parse the envelope (one reformat retry → reject merge on persistent malformed). Reject: scope escapes, exception-protected deletions, misstated `MUST KILL` reasons, flags that treat kept intentional code as guilty. Our-code surprise → reshape flags stay actionable; do **not** restore those comments. A keep survives only with proof it is about something we **cannot** change. Audit missed scoped lint / TypeScript suppressions. Correctness or safety suppressions stay actionable `MUST KILL`s. Restore deletions only with exact exceptions + scoped proof. Thin `IMPORTANT` / `do not remove` kills or keeps → trace the symbol or run `/why` before accepting. Ambiguous kill → do not restore. Ambiguous or refuted keep → delete. One rejected report: name the failure, revert, rerun once. Second reject → leave open; fail `/no-comments`.

### 4. Shape (optional)

Trivial accepted deletes/edits (dead path, unused parameter, real API) skip to Implement. If any accepted fix needs a new shape: invoke `/architect` once for the accepted set + surrounding code — **sketch only**. Architect shapes; Implement applies. No silent main-chat product edits.

### 5. Implement

`Task` `staff-engineer` only for product-tree mutations (kills, root-cause fixes in scope). Main chat does **not** mutate product trees. Smallest in-scope root-cause fix; remove named workarounds. Out-of-scope root cause → land smallest in-scope fix; report the rest open. `/principles` → **principle-fix-root-causes** / **principle-redesign-from-first-principles** guide intent only — neither widens the fence. Never bolt on symptom guards.

### 6. Encode constraints

Constraint comments (`do not remove`, `do not change wording`, `talk to X before changing`): leave keeps about things we cannot change. Offer cheapest in-scope type / runtime / test / CI lint. Wait for interactive approval (unattended/eval need caller pre-approval). Approved → encode then delete. Else delete, report constraint open, sketch out-of-scope work. Ambiguous constraint archaeology → `/why`.

### 7. Report

Deletion count, restored comments, reruns, architect sketch (if any), fixes, encoding offers/encodings, unenforced constraints, other open work. User-facing: caveman full + ADHD-scannable. Strip `_marker`; no raw child YAML dump.

Conflicts: `skills/pstack-intake/references/conflict-matrix.md` (full SoT).
