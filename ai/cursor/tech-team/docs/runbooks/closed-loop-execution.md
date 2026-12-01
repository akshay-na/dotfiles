# Closed-loop execution — runbook

Encyclopedia for `skills/closed-loop-execution/SKILL.md`. Machine caps live in `configurations/closed-loop-execution.yml`. Pattern signals/strategies: `configurations/failure-patterns.yml`. Metrics: `skills/agent-observability/SKILL.md`.

## Phase diagram

```
GENERATE → VALIDATE ──fail──► ANALYZE
              │pass
              ▼
           EXECUTE → EVALUATE ──fail──► ANALYZE
                        │pass (+ optional regression)
                        ▼
                     SUCCESS
ANALYZE → FIX → GENERATE | ESCALATE | DEAD_LETTER
```

VALIDATE fail and EVALUATE fail both enter ANALYZE. After FIX, re-enter **GENERATE** (not VALIDATE alone) so regeneration is clean.

## Phase contracts

### GENERATE

**In:** `task_context`, optional `previous_error`, `strategy_hint`  
**Out:** `{ type, files[], commands[], description }`

On retry (`previous_attempts > 0`): load summarized prior error (<200 tokens), strategy, and tried approaches; adjust generation. Next: VALIDATE.

### VALIDATE

Invoke `pre-execution-validation` with `generated_output`, `target_files`, `task_type`, `task_id`, `complexity`.

- Pass → EXECUTE; log `validation=passed`
- Fail → ANALYZE with `error_context.source=pre_validation` + violations; after FIX → GENERATE

Capture: `pre_validation_runs`, `pre_validation_passed`, `pre_validation_catches`, `gates_run`, `duration_ms`.

### EXECUTE

Apply by type:

| type | actions |
|------|---------|
| `code_change` | write files, stage, capture diff |
| `config_update` | write + syntax validate (YAML/JSON/TOML) |
| `command` | run shell; capture stdout/stderr (truncate ~2000 chars), exit code |

**Out:** `{ applied, files_modified[], commands_run[], duration_ms }`

### EVALUATE

Use explicit `success_criteria` or defaults by `task_type` (see config `evaluate.default_success_criteria_by_task_type` / failure-patterns success criteria).

Check kinds: `lint_check`, `type_check`, `test_check`, `build_check`, `custom_check` — project tool commands as available.

- All pass → SUCCESS path (then regression gate if enabled)
- Any fail → ANALYZE with `first_failure`

**Out:** `{ passed, checks[], first_failure }`

### ANALYZE

1. Extract failure output + check name  
2. Pattern-match against `failure-patterns.yml` (see algorithm below)  
3. Inspect attempt history for same pattern/strategy  
4. Apply same-error rule (config `caps.same_error`)  
5. Budget: `retry_count >= max_retries` → DEAD_LETTER (`max_retries` = input or pattern `max_auto_retries` or config default **3**)  
6. Route: pattern `escalate` → ESCALATE; else FIX (primary or alternate)

**Out:** `{ pattern_id, confidence, strategy, same_pattern_count, retry_budget_remaining, next_action }`

### FIX

Load strategy from `failure-patterns.yml` (`description`, `steps[]`).

| strategy | outline |
|----------|---------|
| `auto_fix` | run formatter/linter `--fix` / `--apply`; re-check; → GENERATE |
| `context_expand` | read missing types/imports/related files; summarize <500 tokens; → GENERATE |
| `analyze_then_fix` | locate file:line, ±50 lines context, targeted fix; → GENERATE |
| `dependency_check` | parse module, manifest install/conflict check; → GENERATE |
| `retry_with_backoff` | delay `5s * 2^(attempt-1)`; → GENERATE unchanged |
| `escalate` | user-facing summary; wait |

Increment retry; append attempt record (`session.current/attempts-{task_id}.md`).

### ESCALATE

Summarize attempts/strategies; actionable file/line hints; options: fix manually + retry, add context, abort. Wait for user. Status `escalated`.

### DEAD LETTER

Compile error chain → write `session.current/dead-letter-{task_id}.md` → report attempts/patterns/strategies + manual steps → `status: failed` / blocked. Halt.

## Same-error rule

IF same failure pattern fires twice AND same strategy both times AND error output substantially similar (token overlap ≥ config `token_overlap_min`, default 0.8):

THEN try an alternate strategy (primary + universal fallbacks minus already tried) OR escalate. Identical retry is **forbidden**.

## Pattern matching

```
normalized = lower(error_output)
for pattern in failure-patterns.yml.patterns:
  confidence = matched_signals / len(signals)   # literal or regex
keep scores where confidence >= confidence_floor (default 0.3)
best = max(confidence) or { strategy: analyze_then_fix, confidence: 0 }
```

Bands (advisory): ≥0.7 high; 0.5–0.69 medium; 0.3–0.49 low; <0.3 no match → fallback strategy.

### Quick examples

| error snippet | likely id | strategy |
|---------------|-----------|----------|
| ESLint unused var | lint-error | auto_fix |
| TS2322 not assignable | type-error | context_expand |
| Cannot find module | import-not-found | dependency_check |
| EACCES permission denied | permission-error | escalate |

## Regression detection

**Gate:** run only when `task_context.complexity` ∈ `enabled_for_complexity` (default `[medium, high]`; override via `.cursor/configurations/verification-gates-local.yml`).

**Baseline (first iteration, gate on):** target files + dependents (import graph; depth from local override) → test counts → `session.current/baseline-{task_id}.md`.

**After EVALUATE pass:** re-run dependent tests; any new failures → treat as EVALUATE fail with `name: regression_check`, pattern `regression-detected`, strategy `context_expand`.

Local override knobs: `enabled_for_complexity`, `search_depth`, `exclude_patterns`.

## Success criteria by task type (defaults)

| Task type | Criteria gist |
|-----------|---------------|
| `bug_fix` | error gone, tests pass, lint clean |
| `feature` | spec met, tests, lint, no regressions |
| `refactor` | behavior unchanged, tests, lint, quality up |
| `security` | vuln gone, security tests, ciso review |
| `config_change` | config parses, tool loads |

## Attempt record (YAML shape)

```yaml
attempts:
  - attempt: 1
    timestamp: "ISO-8601"
    action: "..."
    result: "..."
    error: "..."
    pattern_matched: "type-error"
    strategy_used: "context_expand"
    duration_ms: 2341
    files_modified: ["src/auth.ts"]
```

Frontmatter keys: `entity_name`, `namespace: session.current`, `category: attempts`, `task_id`, `total_attempts`, `final_status`, timestamps, tags.

## Dead letter entry

Frontmatter: `category: dead-letter`, `total_attempts`, `final_pattern`, `strategies_exhausted`, `blocked_at`, `blocked_reason`, `similar_failures`, `error_signature`.

Body sections: Task Description, Error Chain (per attempt), Files Modified, Smart Suggestions, Similar Failures, Common Thread, Suggested Manual Steps, Context for Retry.

### Aggregation

On create: signature `{pattern_id}:{extension}:{error_type_hash}`; search prior dead letters for same pattern/extension/similar error prefix; if matches → smart suggestions (root cause / investigate / alternative). If `similar_failures >= 3` and no pattern confidence ≥ 0.5 → pattern-learning candidate per `failure-patterns.yml` `pattern_learning`.

## Pipeline interaction

Stage config may set `skill: closed-loop-execution` with outer `retry.max_attempts`. **Inner** closed-loop retries exhaust first; status `failed` only when strategies/budget done. Worst case attempts ≈ `stage_retries × internal_retries`.

## Usage sketches

**Lint auto-fix:** GENERATE → EXECUTE → EVALUATE fail → ANALYZE `lint-error`/`auto_fix` → FIX lint:fix → EVALUATE pass → `success`, attempts ≥ 2.

**Type + context:** ANALYZE `type-error`/`context_expand` → FIX read defs → GENERATE → EVALUATE pass.

**Escalate:** same pattern + same strategy twice, no alternate → `escalated`.

**Dead letter:** budget exhausted after alternate strategies → `failed` + dead-letter file.

## Graceful degradation

| Miss | Fallback |
|------|----------|
| `failure-patterns.yml` missing | hardcoded defaults; warn |
| no pattern ≥ floor | `analyze_then_fix` |
| strategy throws | next strategy or escalate |
| memory write fails | continue; warn |

## Logging (prefix `[closed-loop]`)

```
task={id} attempt={n} pattern={p} strategy={s} result={success|failed}
task={id} status={success|failed|escalated} total_attempts={n} duration_ms={ms}
task={id} dead_letter reason={reason}
task={id} validation={passed|failed} gates={n} violations={n}
task={id} regression_check={passed|failed|skipped} complexity={level}
```

Metric field lists: `skills/agent-observability/SKILL.md` (closed-loop section). Do not duplicate schemas here.
