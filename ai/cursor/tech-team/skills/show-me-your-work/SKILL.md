---
name: show-me-your-work
description: "Keep a reviewable decision trail for long-running or unattended work: plain markdown bullets or a simple table (what, why, evidence, result). Local by default; commit it when a reviewer needs the trail to trust the result. Use for /show-me-your-work, autonomous or multi-phase runs, or work a human reviews after stepping away."
disable-model-invocation: true
---

> **Org intake (tech-team):** Upstream https://github.com/cursor/plugins/tree/2f87c854fe3e2fcda44ca86b46ede35aad3c46b7/pstack/skills/show-me-your-work (MIT © Lauren Tan / pstack). Pack: `ai/cursor/tech-team/skills/show-me-your-work/`. Id: `show-me-your-work`. **User invoke only** (`/show-me-your-work` or ask); does **not** replace named org systems. **Org gates win.** Keep `disable-model-invocation: true`. Adapt: `skills/pstack-intake/references/` (no matrix paste).
> **Hard scope:** slash/local only. Phased/arch/security/product mutations → org entrypoints. `Task`/envelopes unchanged by this skill.

# Show me your work

Keep one canonical log. **Skills only** — no shell helpers, no TSV template files in this pack.

## The format

Prefer **plain markdown** in chat or a session ledger file. Two shapes are fine:

**A. Bullets** (one decision per bullet cluster):

```markdown
- **2026-05-24T09:02:00Z** · phase `frame`
  - **decision:** counted the work first (~100 components, ~75 hours)
  - **why:** know size before a long run
  - **evidence:** commit `3a9f1c2`
  - **result:** found 5 things to sort out before starting
```

**B. Simple markdown table** (same fields):

| ts | phase | decision | why | evidence | result |
|----|-------|----------|-----|----------|--------|
| 2026-05-24T09:02:00Z | frame | counted the work first | know size before a long run | commit 3a9f1c2 | found 5 things to sort |

Fields:

- **ts.** ISO8601 timestamp.
- **phase.** The phase or workstream.
- **decision.** What was chosen or done, one line.
- **why.** The reason in plain words.
- **evidence.** A link or path that proves it: commit SHA, PR number, `file:line`, or an artifact path. Never a paragraph.
- **result.** Outcome: `tests green`, `reverted`, `pixel-diff 0`, `INCONCLUSIVE`, `open`.

## Logging a row

Write each entry the way you'd tell a teammate what you did. Plain words, concrete actions, no AI speak (the **unslop** skill applies to log text too).

Append rows in chat, or under a session ledger path such as `~/ai-brain/session/...` / project `.audit/<task-slug>.md` when several efforts run at once. **Do not** require `scripts/log.sh` or a pack TSV template — those are gone.

Log decision points and checkpoints, not every action: a fork chosen, a unit completed with its verification result, a pivot or revert with its trigger, a blocker surfaced, a gate fixed. For loop runs, one row per iteration. Skip the trivial and self-evident.

A run is one agent conversation, including its later turns and any summary of it. A pickup, a replacement agent, or a new chat starts a new run. When a run adds to a log that already has rows, its first row has phase `start`, and so does its first row after another run's `start` row. A `start` row names the `ts` range of the rows before it that this run did not write, and its evidence names this run (e.g. agent id). Use phase `start` for nothing else.

## Where it lives

By default the log is a working artifact, not committed. Keep it in chat, or a markdown file in the work dir / `.audit/<task-slug>.md`, and leave it out of git unless a reviewer needs the trail.

## Rules

- Append-only. A wrong call gets a new row that supersedes it. Never edit or delete history.
- Prefer evidence produced by committed scripts over hand-made one-offs (the **encode-lessons-in-structure** principle skill).

## Audit the log against the transcript

At the end of the run, before handing back, check the log told the truth. Read this run's transcript under the active workspace's `agent-transcripts/` directory (the system prompt names the path). Don't glob across `~/.cursor/projects/*/`. Walk this run's rows against what actually happened. Each stretch begins at one of this run's `start` rows (or the first row if this run created the log) and ends at the next `start` of another run:

- Every row maps to a real decision or action.
- Each row's evidence resolves and shows what the row claims.
- A fork, pivot, or abandoned approach that shaped the work but isn't logged is a gap — add it.

Correct the log, not the story. The audit never edits or removes a row. When a row is wrong, add a superseding row with what actually happened and a resolving pointer. This audit does not check rows outside this run's stretches unless this run's work shows one is wrong — then supersede it.

## Cross-model review of the trail

Before handing back, `Task` a separate named org agent (e.g. `code-reviewer` or `staff-engineer`) for a read-only scan of the audit trail and this run's transcript. Self-review is not a substitute. The child must emit a single fenced `subagent-response-protocol` YAML envelope. Not a redo of the work — a scan for what's suboptimal or risky. Task rewrite: `skills/pstack-intake/references/adapter-task-rewrite.md`.

- Decisions logged with weak or absent evidence.
- Verification skipped or claimed without proof in the transcript.
- Choices that look risky in hindsight.
- Gaps the user would miss on a casual skim.

Every reply for a run that produced a trail ends with an "Attention" section. Lead with the reviewer's model on its own line (`reviewed by <model>`), then list each flag pointing to specific rows or moments. "No flags" is valid. The model name is not.

## Reviewing the trail

Read top to bottom, follow the evidence pointers, spot-check.

## Composing this skill

Other skills route their audit trail here instead of inventing one. Reference it by name and let it own the format. Don't restate the columns.

Conflicts: `skills/pstack-intake/references/conflict-matrix.md` (full SoT).
