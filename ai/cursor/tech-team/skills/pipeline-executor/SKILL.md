---
name: pipeline-executor
description: Declarative pipeline execution with stages, conditions, data passing, and rollback. Use when executing multi-stage workflows.
version: 2
input_schema:
  required:
    - name: pipeline_name
      type: string
      description: maps to configurations/pipelines/{name}.yml
    - name: task_id
      type: string
      description: task id for state + artifacts
  optional:
    - name: initial_inputs
      type: object
    - name: skip_stages
      type: string[]
    - name: start_from_stage
      type: string
output_schema:
  required:
    - name: status
      type: string
      description: success | failed | cancelled
    - name: stages_executed
      type: object[]
  optional:
    - name: artifacts
      type: object
    - name: failed_stage
      type: string
    - name: rollback_performed
      type: boolean
pre_checks:
  - description: Pipeline file exists
    validation: configurations/pipelines/{pipeline_name}.yml exists
  - description: Task ID format
    validation: task_id matches ^task-[a-z0-9]{6}-[a-z0-9-]+$
post_checks:
  - description: Status enum
    validation: status in [success, failed, cancelled]
cacheable: false
---

# Pipeline Executor (thin ops API)

Load stage templates from `configurations/pipelines/{pipeline_name}.yml`.
Do **not** paste template bodies here. Encyclopedia + validation live in
[`configurations/pipelines/executor-reference.yml`](../../configurations/pipelines/executor-reference.yml).
Ops narrative: [`docs/runbooks/pipeline-executor.md`](../../docs/runbooks/pipeline-executor.md).

## Stage run contract

1. Resolve + validate pipeline YAML (rules → `executor-reference.yml`).
2. Init task state under `session.current/task-{task_id}.md`.
3. For each stage (honor `skip_stages` / `start_from_stage`):
   - Eval `condition` → skip if false (see Conditions).
   - Optional `requires_approval` → wait `proceed` / abort → `cancelled`.
   - Pre-check via `skills/rule-enforcement/`.
   - Load optional `skill`; bind `inputs[]` from prior artifacts.
   - Run `agent` in `mode` (`plan`|`agent`); enforce `timeout_minutes`.
   - On retryable fail → stage `retry` backoff (ref YAML).
   - Persist `outputs[]`; post-check rules; log metrics.
4. On terminal fail → rollback hook (below) → `status: failed`.
5. Else merge artifacts → `status: success`.

Stage result statuses: `success` | `failed` | `skipped` | `timeout`.

## Data-passing keys

| Key / path | Role |
|---|---|
| `stage.inputs[]` | Artifact keys required from prior stages / `initial_inputs` |
| `stage.outputs[]` | Keys this stage must produce |
| `session.current/artifact-{task_id}-{stage_id}.md` | Artifact store (frontmatter + body sections per output key) |
| Caps | ≤500 tokens / artifact; ≤1500 tokens / stage input set |

Retrieval: load artifact → filter to requested keys → truncate middle if over cap.

## Rollback hook points

Trigger when stage fails with retries exhausted **or** non-retryable error.

1. Collect completed stages that declare `rollback` → reverse order.
2. Per stage `rollback.strategy`:
   - `git_revert` | `file_restore` | `memory_cleanup` | `manual`
3. Record `rollback_performed` + per-stage results on pipeline output.
4. Details / state shape → `executor-reference.yml` § rollback.

## Conditions (pointer)

Expression language, bind vars (`complexity`, `task_type`, `tags`,
`always_include`, `stage_outputs`), operators → **`executor-reference.yml`**
§ conditions. Skill only evaluates; does not redefine grammar.

## Cross-skill pointers (no body dup)

| Concern | Path |
|---|---|
| Pipeline selection / task state | `skills/task-orchestration/SKILL.md` |
| Dev→reviewer→QA closed loop | `skills/dev-reviewer-qa-loop/SKILL.md` |
| Review→implement feedback loop | `skills/cross-stage-feedback/SKILL.md` |
| Stage templates | `configurations/pipelines/*.yml` (excl. `executor-reference.yml`) |
| Parallel fan-out | `skills/parallel-dispatch/SKILL.md` |
| Metrics | `skills/agent-observability/SKILL.md` |
