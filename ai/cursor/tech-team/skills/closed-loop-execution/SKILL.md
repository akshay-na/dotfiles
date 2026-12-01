---
name: closed-loop-execution
description: Generate → execute → fail → analyze → fix → repeat cycle with failure pattern recognition. Use when implementing changes that need verification and automatic recovery.
version: 2
input_schema:
  required:
    - name: task_id
      type: string
      description: Task ID for state tracking
    - name: action
      type: object
      description: What to generate/execute (code change, command, etc.)
  optional:
    - name: success_criteria
      type: string[]
      description: Explicit success criteria (overrides defaults)
    - name: max_retries
      type: number
      description: Maximum retry attempts (default 3)
    - name: previous_attempts
      type: object[]
      description: History of previous attempts for context
output_schema:
  required:
    - name: status
      type: string
      description: Result - success, failed, escalated
    - name: attempts
      type: number
      description: Number of attempts made
  optional:
    - name: result
      type: object
      description: Final output if successful
    - name: failure_pattern
      type: string
      description: Identified failure pattern if failed
    - name: escalation_reason
      type: string
      description: Why escalation was needed
pre_checks:
  - description: Task ID is valid
    validation: task_id matches pattern ^task-[a-z0-9]{6}-[a-z0-9-]+$
  - description: Action is provided
    validation: action is not empty
post_checks:
  - description: Status is valid
    validation: status in [success, failed, escalated]
  - description: Attempts recorded
    validation: attempts >= 1
cacheable: false
---

# Closed-Loop Execution

Ops API for verify-and-recover loops. Encyclopedia body lives in config + runbook — keep this file lean.

## Loop (strict order)

1. **GENERATE** — produce code/config/commands for `action`
2. **VALIDATE** — invoke `pre-execution-validation` before disk write; fail → ANALYZE (then FIX → GENERATE, not VALIDATE)
3. **EXECUTE** — apply output; capture truncated stdout/stderr + exit codes
4. **EVALUATE** — run `success_criteria` (or defaults by task type); all pass → SUCCESS (+ optional regression check)
5. **ANALYZE** — match error vs `configurations/failure-patterns.yml`; pick strategy / escalate / dead-letter
6. **FIX** — run strategy steps; append attempt; return → GENERATE
7. **ESCALATE** / **DEAD LETTER** — stop when non-retryable, same-error rule, or retry budget exhausted

Terminal statuses: `success` | `failed` | `escalated`.

## Caps (defaults)

| Knob | Default | Override |
|------|---------|----------|
| `max_retries` | **3** | input, or pattern `max_auto_retries` |
| Same pattern + same strategy | **forbidden** retry; alternate strategy or escalate | — |
| Pattern confidence floor | **0.3** | config |
| Fallback strategy | `analyze_then_fix` | when no pattern match |
| Non-retryable | `permission-error`, `merge-conflict`, `git-error`, user abort, security violation | escalate immediately |

Exact thresholds, strategy catalogs, regression gates, attempt/dead-letter schemas → `configurations/closed-loop-execution.yml`.

## Pattern lookup

1. Normalize error text; score signals in `configurations/failure-patterns.yml`
2. Best confidence ≥ floor → use pattern `strategy` (+ `max_auto_retries`)
3. Else → `analyze_then_fix`
4. Strategy `escalate` or budget exhausted → escalate / dead-letter (session path in config)

## Callers

- Pipeline stages with `skill: closed-loop-execution` (internal retries exhaust **before** stage retry)
- `tech-lead` / implementers needing auto-recovery on verify failures

## Pointers

- Config (machine ops): `configurations/closed-loop-execution.yml`
- Runbook (phases, examples, formats): `docs/runbooks/closed-loop-execution.md`
- Patterns / strategies: `configurations/failure-patterns.yml`
- Metrics / log lines: `skills/agent-observability/SKILL.md`
- Pre-write gates: `skills/pre-execution-validation/SKILL.md`
