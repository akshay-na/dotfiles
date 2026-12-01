---
name: poteto-mode
description: Opt-in operator style + short playbooks. User-invoke only (/poteto-mode). Never an entrypoint; never replaces cto, cro-loop, tech-lead, or main-chat mutation gates.
disable-model-invocation: true
---

> Upstream pstack poteto-mode (MIT). Pack: `ai/cursor/tech-team/skills/poteto-mode/`. **Org gates win.** Keep `disable-model-invocation: true`.

# Poteto mode

**Style layer only.** Opt-in. Not an entrypoint. Not planning, CRO, or execution orchestration.

Autonomy / multi-phase / arch / security / multi-root → **`cto`** → **cro-loop** on execute intent → **`tech-lead`** / implementers. **Silence ≠ approval.**

## Hard gates

1. Main chat does **not** mutate product trees. Mutations via named `Task` only.
2. `Task` targets: org agents only (`staff-engineer`, project `dev-*`, or routed entrypoints). **Never** `poteto-agent`, `generalPurpose`, cloud defaults.
3. No model YAML / no `pstack-models.mdc`. Omit `model` on `Task` unless user names a slug.
4. No silent merge/push/land. git-safety stands (signed DotMate commits; no `--no-verify`; no force to default without break-glass).
5. Child `Task` → single fenced `subagent-response-protocol` YAML; parent parse + one reformat retry.

Adapters (pointer only): `skills/pstack-intake/references/adapter-autonomy-gate.md`, `adapter-task-rewrite.md`, `cursor-team-kit-stubs.md`.

Scripts: removed — see `scripts/STUB.md`. Worker kickoff: `worker.md`.

## Style

Short declarative prose. Lead with operator-visible change. Label claims (measured / inferred / guess). Before commit prose → **unslop**. Before review → **no-comments**.

## Playbooks (kept)

Open `playbooks/<name>.md`. Copy steps into todolist first.

| Playbook | When |
|----------|------|
| `investigation` | Read-only answer |
| `bug-fix` | Evidence-backed fix |
| `feature` | New behavior |
| `refactoring` | Structure, same behavior |
| `prototype` | Throwaway design probe |
| `perf-issue` | Measured perf fix |
| `hillclimb` | Iterative metric climb |
| `runtime-forensics` | Live-process diagnosis |
| `trace-forensics` | Offline artifact diagnosis |
| `visual-parity` | Image-diff migration |
| `authoring-a-skill` | Skill author/edit |
| `eval` | Blinded variant eval |

No fit → figure under org gates (`cto` / `tech-lead`); do not invent autonomy playbooks.
