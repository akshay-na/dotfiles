---
name: pre-execution-validation
description: Validates generated output before writing to disk. Use when implementing changes that need pre-write verification to catch errors early.
version: 2
cacheable: false
# I/O SoT: configurations/pre-execution-validation.yml → input_contract / output_contract
input_schema:
  pointer: configurations/pre-execution-validation.yml#input_contract
output_schema:
  pointer: configurations/pre-execution-validation.yml#output_contract
---

# Pre-Execution Validation

VALIDATE between GENERATE and EXECUTE in `closed-loop-execution`. **No disk writes** until all **blocking** gates pass.

## Config sources (load order)

1. **`configurations/verification-gates.yml`** — gate defs, `when: pre_write`, `applies_to`, `check_command`, `runtime_detection` (**READ-ONLY** here; never edit from this skill).
2. Optional project override: `.cursor/configurations/verification-gates-local.yml` (local wins).
3. **`configurations/pre-execution-validation.yml`** — `input_contract` / `output_contract`, checklists, violation schema, error/metrics/logging, closed-loop wiring.

## Gate order (hard)

1. Filter gates: `when == pre_write` ∧ glob-match(`applies_to`, `target_files`) ∧ complexity `condition` ∧ not in `skip_gates`.
2. Run in this order only:
   1. `syntax_check`
   2. `import_check`
   3. `schema_check`
   4. `self_review` (last)
3. Per-gate steps + self-review rubric → **`pre-execution-validation.yml`**.

## Fail-closed rules

- Any **blocking** violation → `passed: false` → route **ANALYZE** (not EXECUTE). Do not write.
- **Parse failure** of generated output → fail validation (blocking).
- Missing `verification-gates.yml` → minimal default: `syntax_check` only + warning (see config `error_handling`).
- Missing check binary → skip that gate + warning (advisory), not silent pass of other gates.
- Gate timeout (>30s) → advisory violation; continue remaining gates.
- `passed` must mirror blocking set: if blocking violations exist, `passed` **must** be false.

## Aggregation (minimal)

Flatten violations → split blocking/advisory → `passed = (blocking == 0)`. Emit `gates_checked[]`, `violations[]`, `warnings[]`. Log lines per config `logging`.

## Ops

Runbook: `docs/runbooks/pre-execution-validation.md`.
