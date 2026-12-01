# Pipeline executor — operations runbook

Thin skill: `skills/pipeline-executor/SKILL.md`  
Encyclopedia: `configurations/pipelines/executor-reference.yml`  
Stage templates: `configurations/pipelines/{name}.yml` (bug-fix, full-feature, performance, refactor, security-review)

## When to use

Multi-stage declarative runs after `task-orchestration` picks a pipeline name. Executor loads YAML, gates stages, passes artifacts, retries, rolls back.

## Operator flow

1. Confirm `pipeline_name` file exists under `configurations/pipelines/`.
2. Invoke skill with `task_id` matching `^task-[a-z0-9]{6}-[a-z0-9-]+$`.
3. Optional: `initial_inputs`, `skip_stages`, `start_from_stage`.
4. At `requires_approval` stages, reply **`proceed`** or **`abort`** (silence ≠ approval).
5. On fail: check `failed_stage`, `rollback_performed`, session artifacts/metrics paths in reference YAML.

## Resume / retry

- Resume: set `start_from_stage` to first incomplete stage; prior artifacts must still exist under `session.current/`.
- Stage retries: driven by per-stage `retry` in template YAML — formulas in `executor-reference.yml` § retry.

## Feedback loops

Review→implement loops: configure `feedback_loop` on the review stage; execution owned by `skills/cross-stage-feedback/SKILL.md`. Dev/reviewer/QA sequencing: `skills/dev-reviewer-qa-loop/SKILL.md`. Do not restate those skills here.

## Failure triage

| Symptom | Check |
|--------|--------|
| Pipeline not found | Typo vs files in `configurations/pipelines/` |
| Agent not found | Org `~/.cursor/agents/` or project `.cursor/agents/` |
| Missing input artifact | Prior stage `outputs[]` / skip list |
| Condition never true | Bind vars in task metadata (`complexity`, `task_type`, …) |
| Rollback partial | `git status`, backups under `session.current/backup-*` |

## Related

- Routing / classification: `skills/task-orchestration/SKILL.md`
- Parallel fan-out inside stages: `skills/parallel-dispatch/SKILL.md`
- Metrics: `skills/agent-observability/SKILL.md`
