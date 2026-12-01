---
name: task-orchestration
description: Automated task classification, agent selection, and state tracking. Use when routing tasks to agents, selecting pipelines, or managing task state.
version: 1
input_schema:
  required:
    - name: task_description
      type: string
      description: The user's task or request
  optional:
    - name: explicit_pipeline
      type: string
      description: Explicitly requested pipeline name
    - name: explicit_agents
      type: string[]
      description: Explicitly requested agents
    - name: mentioned_files
      type: string[]
      description: Files/folders mentioned in the task (@-mentions or paths)
    - name: current_working_directory
      type: string
      description: Current working directory for repo detection
    - name: context
      type: object
      description: Additional context (files, constraints)
output_schema:
  required:
    - name: task_id
      type: string
      description: Unique task identifier
    - name: task_type
      type: string
      description: Classified task type
    - name: pipeline
      type: string
      description: Selected pipeline name
    - name: agents
      type: string[]
      description: Agents to involve
    - name: target_repo
      type: string
      description: Repository this task targets
  optional:
    - name: requires_plan
      type: boolean
      description: Whether task needs planning phase
    - name: complexity
      type: string
      description: Task complexity assessment
    - name: subtasks
      type: object[]
      description: Subtasks if task spans multiple repos
    - name: tech_lead_bootstrapped
      type: boolean
      description: Whether vp-onboarding was invoked to bootstrap project team agents (when absent and execution required); legacy field name unchanged
pre_checks:
  - description: Task description is provided
    validation: task_description is not empty
  - description: Explicit pipeline exists if provided
    validation: if explicit_pipeline provided then pipeline exists in configurations/pipelines/
post_checks:
  - description: Task ID is generated
    validation: task_id matches pattern ^task-[a-z0-9]{6}-[a-z0-9-]+$
  - description: Valid task type
    validation: task_type in routing-table.yml classification.task_types OR task_type is "unknown"
  - description: Agents list is non-empty
    validation: agents.length >= 1
cacheable: false
---

# Task Orchestration (ops API)

Classify → select pipeline/agents → track state. Tutorials, long tables, ASCII: [`docs/runbooks/task-orchestration.md`](../../docs/runbooks/task-orchestration.md) + [`configurations/task-orchestration-reference.yml`](../../configurations/task-orchestration-reference.yml).

## Invoker-wins (R10 summary)

1. User **names** agent → **`Task` that agent** (no persona substitute).
2. Else if **any** orchestration signal → **`tech-lead`**: (a) `cto` plan w/ phase graph, (b) project team under `.cursor/agents/`, (c) ≥2 workspace roots, (d) user asks to orchestrate / use `tech-lead`.
3. Else → **`staff-engineer`** (localized, single root, no phased plan).
4. Named entrypoints (`cto`, `code-reviewer`, `bug-bot`, builders, …) never get main-chat substitute execution. Full rule: `rules/agent-orchestration.mdc`.

## Task `Task` payload (cache)

**Include:** goal, constraints, `approved_plan_path`, phase/shard id, `touches[]`, workspace roots, correlation ids. **Exclude:** full rules, plan bodies, transcripts, large diffs — paths/`REF:` only. Canonical: [`context-cache-discipline`](../context-cache-discipline/SKILL.md).

## Pointers

| Concern | Path |
|---------|------|
| Signals / pipelines / compound rules | `configurations/routing-table.yml` |
| Stage graphs | `configurations/pipelines/{name}.yml` |
| Team discover / multi-root | [`team-discovery`](../team-discovery/SKILL.md) |
| Parallel / fan-out | [`parallel-dispatch`](../parallel-dispatch/SKILL.md) |
| Critic before execute | [`cro-loop`](../cro-loop/SKILL.md) |
| Swarm shards | [`swarm-task-decomposition`](../swarm-task-decomposition/SKILL.md) |
| Merge / critic | [`swarm-deterministic-merge`](../swarm-deterministic-merge/SKILL.md), [`swarm-critic-validation`](../swarm-critic-validation/SKILL.md) |
| Toolkit compose | `closed-loop-execution`, `cross-stage-feedback`, `dev-reviewer-qa-loop` |
| Untangle whole-codebase | `untangle-codebase` — **user invoke only**; never auto |

**Flows (one line):** plan = User→`cto`→specialists+`staff-engineer`→`<project>/.cursor/docs/plans/`→`tech-lead` exec. Review = User→`code-reviewer`→specialists (**`staff-engineer` mandatory**)→`<project>/.cursor/docs/reviews/`. Exec = `tech-lead` dispatches project team; **no product-tree edits**.

## CTO phase DAG parallel-safety (A–F)

Every `parallelizable_with` pair: **A** disjoint `touches`; **B** real `depends_on` (no side-effect order); **C** independent Verification; **D** independent Rollback; **E** shared-read OK / shared-write not; **F** destructive ops isolated. Checkpoint = **one approval per parallel group**. Detail → runbook.

## Multi-repo + team

1. Resolve `@`/paths/CWD → `.git` roots → `target_repo` / `repo_root_path`.
2. Multi-repo files → **split** per-repo subtasks; never mix project agents across repos. Org agents shared via orchestrators.
3. Team check (lazy): glob `{repo}/.cursor/agents/{dev,reviewer,sme,qa,devops}*` — if empty **and** `requires_execution_in_repo` → blocking `vp-onboarding`; else plan/route-only OK. Org `~/.cursor/agents/tech-lead` ≠ repo team.
4. Ambiguous multi-root: [`team-discovery`](../team-discovery/SKILL.md) `discover`→`classify`→`dispatch`; `on_ambiguous: ask_user`.

## Override → classify → route

**Precedence:** (1) `pipeline:` / `use pipeline:` (2) explicit `@agent` list (3) classification.

**Classify:** tokenize → score vs `routing-table.yml` signals → prefer higher complexity on ties → compound_rules if score≥0.3 multi-hit.

**Route:** load task_type defaults → union `always_include` → apply matching compound_rule pipeline/agents → dedupe order-preserve. Advisory only; `cto` may override w/ reason.

## State machine (compact)

`pending`→`classified`→`routed`→`running`↔`stage_done`→`success` | `failed`→`retrying`→`running` | `failed`→`dead_letter`→`pending` | `*`→`cancelled`.

Retry defaults / transition table / file schemas → `configurations/task-orchestration-reference.yml`. Persist under `session.current/` via `brain-memory-kb` (`mode: memory`): `task-{short_id}-{slug}.md`. Each transition: update `state`+`updated_at`, append stage output, move stages.

## Merge + dead letter

**Merge:** group by artifact type → header-concat → dedupe → cap ~500 tokens/type → conflict = flag user / highest severity. **Dead letter:** `session.current/dead-letter-{task_id}.md` after retries exhausted; re-queue `"retry task-{id}"` → new `task_id`, `pending`, drop DL entry. Full examples → runbook.
