### Visual parity

Baseline is the spec. Image diff, not eye. Do not edit baseline.

1. Establish baseline harness before migration.
2. No harness/baseline tampering; wrong baseline → stop and ask.
3. One component at a time; `Task` `staff-engineer` / `dev-*` per component; shared primitives first.
4. Nonzero image diff = fail. Loop until zero on **named local driver**.
5. Commit/PR when authorized. **unslop** / **no-comments**. Silence ≠ approval.

**Reply:** components / diffs / harness path / remaining.
