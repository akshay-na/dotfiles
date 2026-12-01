# Pre-execution validation

## Purpose

Catch syntax / import / schema / self-review issues **before** disk write in the closed-loop VALIDATE phase.

## Canonical paths

| Role | Path |
|------|------|
| Thin skill (order + fail-closed) | `skills/pre-execution-validation/SKILL.md` |
| Checklists / contracts / metrics | `configurations/pre-execution-validation.yml` |
| Gate defs + runtime detection | `configurations/verification-gates.yml` (**do not edit from this skill**) |
| Project override | `.cursor/configurations/verification-gates-local.yml` |

## Operator notes

1. Load verification-gates (global + optional local), then pre-execution-validation.yml.
2. Run pre_write gates in fixed order: `syntax_check` → `import_check` → `schema_check` → `self_review`.
3. Blocking fail → ANALYZE (not EXECUTE). No writes on fail.
4. Missing global gates file → syntax_check-only defaults + warning (fail-open for config miss, fail-closed for parse/blocking).

## Related

- `skills/closed-loop-execution/SKILL.md` — VALIDATE phase invoker
- `skills/agent-observability/SKILL.md` — persist gate metrics when required
