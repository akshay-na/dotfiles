# Adapter: autonomy / never-block / autopilot → org gates

**Audience:** `poteto-mode` (+ playbooks), `skills/principles/references/principle-never-block-on-the-human.md`, and any pstack path that implies unattended ship/merge.

**SoT (pointer only — do not duplicate full text):** `agent-orchestration.mdc`, `main-chat-orchestration-boundary.mdc`, `git-safety.mdc`, `brain-conventions.mdc` (DotMate GPG), CRO / execution-gate skills, plan approval vocabulary.

## Strip autonomy defaults

Vendored skills **must not**:

- Treat silence, praise, or unrelated chat as approval (**silence ≠ approval**).
- “Never block on the human” for **git mutate**, merge, push, or production-affecting actions.
- Run **autopilot-full** / unattended land as default.
- Bypass `cto` → **cro-loop** → `tech-lead` / implementers for multi-phase / architecture / security / product mutations.
- Let main chat edit product trees (mutations via **`Task`** implementers; default `staff-engineer`).

**poteto-mode** = opt-in **style/playbook** layer under org gates — **not** an entrypoint and **not** a CRO/tech-lead substitute.

## Named entrypoints for phased work

| Intent | Route |
|--------|--------|
| Multi-step / architecture / security / observability plan | `cto` (plan) → cro-loop on execution intent → `tech-lead` or implementers |
| Localized single-root implement (no phase plan) | `staff-engineer` (or project `dev-*` when present) |
| Review / PR / diff | `code-reviewer` |
| External docs mid-playbook | `vp-research` (see `adapter-broker-vp-research.md`) |

Playbooks that said “just keep going” → stop at org checkpoints; wait for explicit approval phrases from the **active plan / execution-gate** (e.g. `proceed`), not inferred consent.

## Autopilot → verify-only

Rewrite `autonomous-run` / `autopilot-full` / `babysit` / shipping autopilot to:

1. **Verify-only** by default (status, tests, diff review, check summaries).
2. **No** merge/push/land unless the human gives an **explicit** merge/push approval for that scope.
3. Fail-closed if playbook text still implies silent land.

## Git-safety (playbook hard bans)

Playbooks and adapted principles **must not** instruct:

- `--no-verify` / hook skip
- `git push --force` to default/`main` without documented break-glass
- Silent merge/land or conflict auto-resolve
- Committing secrets / `.env` / private keys

DotMate / dotfiles commits stay **OpenPGP-signed** per `git-safety` + `brain-conventions` (no agent `--no-gpg-sign` **there**). Other repos follow existing agent signing policy — **point**, do not re-essay.

## Leaf / playbook pointer formula

> Autonomy/git gates: `skills/pstack-intake/references/adapter-autonomy-gate.md` (strip never-block defaults; autopilot verify-only; silence≠approval).

`principles` → `principle-never-block-on-the-human`: surgical neutralize only (cro-005) — checkpoint / named approval language; **no** body expansion essay. **No** live `skills/principle-*` leaf dirs.

## Adapt checklist (surgical)

1. Delete/replace never-block + unattended-merge paragraphs; prefer delete over parallel org essays.
2. Remap worker/`poteto-agent` targets per `adapter-task-rewrite.md`.
3. Stub risky scripts until named `approve pstack script unstub` / `approve pstack npm`.
4. Verify: `rg 'never-block|autopilot-full|--no-verify'` under adapted trees → adapted or gone.
)
