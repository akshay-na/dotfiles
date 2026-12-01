---
name: interrogate
description: "Adversarial review: break a change or design; keep findings only when a run proves them; report only — never apply fixes. Use for /interrogate, 'adversarial review', 'challenge this', 'stress test this code', 'find blind spots', or 'tear this apart'."
disable-model-invocation: true
---

> **Org intake (tech-team):** Upstream pstack `interrogate` (MIT © Lauren Tan; pin + URL in NOTICE). Pack: `ai/cursor/tech-team/skills/interrogate/`. Id: `interrogate`. **User invoke only** (`/interrogate` or ask). **Org gates win.** Keep `disable-model-invocation: true`. Adapt: `skills/pstack-intake/references/` (no matrix paste).
> **Hard scope:** slash/local adversarial review. Report findings only — **no** apply fixes, **no** main-chat product mutations. Phased/arch/security fixes → `cto` → cro-loop → implementers. Never bypass `cto`/`cro`. Not `bug-bot` (user-only hunt stays separate).

# Interrogate

DotMate helper: adversaries try to break a named change or design. A finding **survives only** when a run against real code (or a design probe/prototype) proves it. Hand back the report. Do **not** land fixes from this skill.

**Not** a mandatory-delegation floor coordinator. **Not** a substitute for `code-reviewer` PR review, `bug-bot` hunts, or `cto`/cro-loop phased work.

**Org wiring (mandatory):**

- Review routing: prefer `Task` `code-reviewer` as the review entrypoint; specialists (`staff-engineer`, `ciso`, `vp-engineering`, `sre-lead`, …) only through that path. **No** peer lateral `Task`.
- Task rewrite: `skills/pstack-intake/references/adapter-task-rewrite.md` (named org agents; local; envelopes; no peer lateral; agent-task-spec + REF). Forbidden marketplace / cloud / foreign-persona Task targets → rewrite table there — do not invent live targets here.
- Caps / partition: org-adapted **arena** Phase A (steps 3–4) + Phase B patterns — `partition_basis=worktree|readonly`; never N writers on one tree. Clamp via `configurations/orchestration-policies/subagent-caps.yml`; waves + `parallel-dispatch` / antidup when multi-seat.
- Protocol: every child emits one fenced `subagent-response-protocol` YAML envelope. Parent: parse → one reformat-only retry → reject persistent malformed seats.
- Conflicts: `skills/pstack-intake/references/conflict-matrix.md` (full SoT).

Open a short todolist (Frame → Fan out → Verify → Report) before any spawn.

## Frame

Scope = what the user names. Else: branch diff from merge-base with the base branch through the working tree.

Restate intent in your own words (user message + commits + PR description). Ask once when intent is unclear. (**`in-your-own-words` skill deleted** — do this inline.)

## Fan out

Run arena Phase A steps 3–4 and Phase B with these overrides:

1. Seats = **named org** `Task` agents under review routing (`code-reviewer` entrypoint and/or specialists it routes). **Local** default only.
2. Copy the scope's uncommitted changes into each worktree (`partition_basis=worktree|readonly`).
3. Shape briefs after `templates/agent-task-spec-v1.yml.tmpl`; large shared grounding → ASCII REF tokens only.
4. Replace arena task/rationale with: scope, intent, and this brief:

> Break this change. Prove each finding with a run against the real code — failing test, repro script, or command output that shows wrong behavior. For a design or plan, run a prototype or probe the current tree. Keep repros in your own worktree. Report each finding with a title, the exact command, the output it printed, and the output the intent requires. Leave out anything you did not run — including style, naming, structure, and risks that need a future change to matter. No findings is a valid result.

Skip arena Phases C, D, and E. Adversaries surface different failures; the verdict keeps every verified finding, not one seat's list.

## Verify

Rerun each finding's command (arena Phase F). Keep when output shows the failure **and** the failure breaks the stated intent. Drop the rest. Merge findings that share a root cause. Parse child envelopes before merge; one reformat-only retry; reject persistent malformed seats.

## Output

- **Intent**: the restatement.
- **Findings**: for each verified finding — command, output, how it breaks intent, which adversaries found it. Say "no verified findings" when none survive.
- **Dropped**: per adversary, count of dropped findings and why.

User-facing synthesis: caveman full + ADHD-scannable. Strip `_marker`; no raw child YAML dump. Report only — route any fix work through org entrypoints (`cto` / cro-loop / implementers), never from this leaf.
