### Hillclimb

One metric. One change. Measure. Keep or revert. Not a one-off (use Bug fix / Perf). Arch / plan-bound → **`cto` → cro-loop → `tech-lead`** first. Silence ≠ merge approval.

1. Ground workload; fix metric, better-direction, stop predicate (target + min attempts).
2. Build + freeze harness (**benchmark-checklist**). Record baseline + green regression gate.
3. Decision log (`decision.tsv`, gitignored): hypothesis / before / after / verdict.
4. Loop: scoped `Task` `staff-engineer` / `dev-*` → measure → keep only past noise + gate green; else full revert. One commit per keep when authorized.
5. Plateau → pivot category / re-read / radical try. Correctness > score.
6. Stop on predicate or when remaining ideas not worth cost. Surface stuck; don't spin.

**Reply:** metric / baseline→final / kept vs reverted / `decision.tsv` path / next idea.
