---
name: arena
description: "Spawn N parallel candidates at the same task, pick a base, graft the strongest parts of the losers into it. Use for /arena, 'arena this', 'throw it in the arena', or when one attempt at a non-trivial artifact would lock in the wrong shape."
disable-model-invocation: true
---

> **Org intake (tech-team):** Upstream pstack `arena` (MIT © Lauren Tan; pin + URL in NOTICE). Pack: `ai/cursor/tech-team/skills/arena/`. Id: `arena`. **User invoke only** (`/arena` or ask). **Org gates win.** Keep `disable-model-invocation: true`. Shared adapters: `skills/pstack-intake/references/` (no matrix paste).
> **Hard scope:** slash/local candidate race + graft. Phased / arch / security / product mutations → `cto` → cro-loop → `tech-lead` / implementers. This skill is **not** a mandatory-delegation floor coordinator and does **not** replace `tech-lead`, `cto`, or org `parallel-dispatch`.

# Arena

DotMate helper: race **N** candidates on one brief, pick a base, graft winners' parts. **Named org `Task` agents** only. Local default. Child answers = protocol envelopes. Graft mutations = implementer `Task` into the base seat — never main-chat product writes.

**Org wiring (mandatory):**

- Task rewrite: `skills/pstack-intake/references/adapter-task-rewrite.md` (named org agents; local; envelopes; no peer lateral; agent-task-spec + REF).
- Caps / waves: `configurations/orchestration-policies/subagent-caps.yml` — `N_eff = min(N, max_concurrent_subagents, instance_cap)` (+ brief `instance_cap` when set). Batch leftover seats in waves; log `parallelism: partial` when narrowed.
- Dispatch discipline: `skills/parallel-dispatch/SKILL.md` + antidup `hooks/subagent-task-antidup-preflight.sh` before overlapping waves.
- Merge helpers (optional): `skills/swarm-deterministic-merge/SKILL.md` — this leaf does not own floor math.
- Conflicts / class routing: `skills/pstack-intake/references/conflict-matrix.md` (pointer only — do not paste).

**Partition (hard):** `partition_basis=worktree|readonly` only. **Never** N writers on one working tree. Mutating seats = one git worktree (or isolated output dir) each. Judge seats = **readonly** only.

Open a todolist with one entry per phase before any spawn:

1. Frame
2. Fan out
3. Cross-judge
4. Pick
5. Graft
6. Verify

## Phase A — Frame

Every candidate gets the same prompt; the prompt is the contract.

1. **Artifact.** Name what each candidate must produce (path / shape / acceptance bar).
2. **Rubric.** Derive 3–6 concrete, gradeable criteria for *this* task. Picker uses them in Phase D. Candidates see the task only — not the rubric.
3. **Runners.** Choose **named org** `Task` `subagent_type` values only (examples: `staff-engineer`, project `dev-*`, `explore` for research-shaped seats). **Local** runtime default. Omit model override unless the user names one; if a slug is rejected, say so and drop that seat. Forbidden marketplace / cloud / foreign-persona Task targets → rewrite table in `adapter-task-rewrite.md` (do not invent live targets here). Prefer ≥2 seats; spawn more for distinct design directions; repeat one agent id when the work is generation-bound, not judgment-sensitive.
4. **Seats.** Give each mutating candidate its own output location: preferred = git worktree (`partition_basis=worktree`); else `/tmp/arena-<slug>/candidate-<n>/`. Confirm mutating `touches[]` do not overlap across seats. Readonly seats may share a tree when the brief forbids writes.
5. **Clamp.** Compute `N_eff` from caps YAML; schedule waves for the rest.
6. **Briefs.** Shape each seat after `templates/agent-task-spec-v1.yml.tmpl`. Large shared grounding → ASCII REF tokens only (`<REF:path#sha256:…#size:…>`).

## Phase B — Fan out

Spawn up to `N_eff` seats per wave in **one** assistant message: named `subagent_type`, local default, `run_in_background: true` when the platform supports it. Each brief: same task, REF to shared grounding, own worktree / output path, produce the artifact plus a short rationale (alternatives considered and rejected).

Every child **must** emit a single fenced `subagent-response-protocol` YAML envelope as last non-whitespace.

Run antidup preflight before any wave that could overlap prior mutating `touches[]`. If a seat drops out or returns empty / non-recoverable, continue with N−1 and note the dropout.

## Phase C — Cross-judge

After Phase B seats complete, spawn **one readonly** judge via named org `Task` (prefer `code-reviewer` or `staff-engineer` in read-only posture — never a mutating implementer on shared trees). Judge brief: score each candidate by path label on each rubric criterion; recommend a base. Judge **must** return a protocol envelope.

Parent parse per `subagent-response-protocol`: last fenced YAML → required keys → `schema_version: 1` → one reformat-only retry on malformed → reject judge on persistent malformed (skip Phase C verdict; say so). Strip `_marker` from every user-facing copy.

## Phase D — Pick

Parse every seat envelope before picking. Malformed after one reformat retry → **reject** that seat (do **not** graft from it).

Score remaining candidates criterion-by-criterion against the Phase A rubric — not holistic feel. Compare with the cross-judge when Phase C produced a valid envelope. Agreement confirms the base. Disagreement → read both rationales; bias or ambiguous rubric likely.

Pick the base a future maintainer can extend without breaking invariants. Ties → cleaner boundary / smaller API.

## Phase E — Graft

Walk each **protocol-valid** losing candidate for what is worth porting (usually one or two parts per loser — not most of it). Judgment only at the parent: what to port and how to redesign under one mental model. **Not** parent / main-chat filesystem writes.

Apply each accepted graft via named org `Task` into the **base seat** worktree (`staff-engineer` or project `dev-*`). No mechanical paste. No graft from malformed / rejected seats.

If candidates converge on one shape: note consensus, **select** it, then hand off to the implementer `Task` already owning the base seat — or, when the artifact is a product-tree mutation under a phased plan, route `cto` → cro-loop → `tech-lead` / implementers. No graft needed. Wild divergence → Phase A under-specified; reframe and re-run rather than averaging.

## Phase F — Verify

Verify the synthesized artifact like any other output (project verify skill / tests / review). If verification finds a miss: either Phase A was wrong (re-frame and re-run) or a candidate caught it and the graft missed it (return to Phase E). Do not paper over failures.

## Outputs

One synthesized artifact plus a short ADHD-scannable synthesis note:

- **Base** — which seat and why
- **Cross-judge** — verdict, or that Phase C skipped / rejected the judge
- **Grafts** — each ported part + source candidate
- **Rejected** — what was left behind and why (including malformed-seat rejects)
- **Clamp / waves / dropouts** — `N` vs `N_eff`, `partial` when narrowed
- **Verify** — pass / fail / gaps

No raw envelope dump. No `_marker` in the operator note.
