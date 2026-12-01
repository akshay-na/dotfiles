---
name: pstack-intake
description: 'Thick index for vendored pstack skills — class map, org-gate precedence, dual-load ban, shared references. Invoke with /pstack-intake or explicit ask. Does not replace cto/tech-lead/code-reviewer/cro.'
disable-model-invocation: true
---

> **Org intake (tech-team):** Org-authored **thick index** for vendored pstack (upstream https://github.com/cursor/plugins `pstack/`, MIT © 2026 Lauren Tan; attribution via per-skill `NOTICE`). Pack path: `ai/cursor/tech-team/skills/pstack-intake/`. **User-invoked only** (`/pstack-intake` or explicit ask). Maps adapted leaves; **does not** replace org entrypoints or always-on rules. **Org gates win.**

# pstack-intake

Thick map for the stowed pstack skill set. Vendored leaves stay **thin**; shared adapters live under `skills/pstack-intake/references/`.

## Ownership

| Layer | Role |
|-------|------|
| **`pstack-intake`** | Thick map — classes, gates, dual-load ban, conflict summary, reference index, approval stubs |
| **Vendored leaves** (`skills/<id>/`) | Thin — frontmatter (`disable-model-invocation: true`) + org banner + lean body + pointer(s) to references |
| **`references/*`** | Shared SoT adapters / matrix / banner template — **never** copy into per-leaf `skills/<id>/references/` |

## When to use vs org entrypoints

| Need | Use |
|------|-----|
| Orient on vendored pstack classes / conflicts / refs | **`/pstack-intake`** (this skill) |
| Multi-phase plan, architecture, security, observability | **`cto`** → CRO → execution gate |
| Execute approved phased plan / multi-root orchestration | **`tech-lead`** |
| PR / diff / review | **`code-reviewer`** |
| Adversarial plan critic (via planning owner) | **`cro`** / `cro-loop` |
| Opt-in local leaf slash (bro, ketchup, `/principles`, …) | Named leaf skill — still subordinate to always-on org rules |

**Precedence:** always-on org rules > org entrypoints > this index > vendored leaves. poteto-mode is opt-in style/playbook only — **never** an entrypoint; **must not** bypass CRO, tech-lead checkpoints, or main-chat edit boundary.

## Dual-load ban

**Forbidden:** marketplace/plugin pstack **and** stowed vendored pstack active together.

- Disable `/add-plugin pstack` (or uninstall marketplace pstack) while pack skills are stowed.
- Single SoT = pack under `ai/cursor/tech-team/skills/` → `make stow CONFIGS="cursor"`.
- P7 health: detect dual-load → **halt** “intake complete” claim; record in session ledger.

## Skill classes (summary)

| Class | Members (summary) | Adapt depth |
|-------|-------------------|-------------|
| **A** | `principles` (merged 24× former `principle-*` leaves → `skills/principles/`) | Banner + NOTICE + DMI + index; load one `references/<id>.md` on demand; `principle-never-block-on-the-human` surgical via autonomy adapter |
| **B-safe** | bro, ketchup, recall, show-me-your-work, technical-writing, typescript-best-practices, tdd, benchmark-checklist, blast-radius (scoped), figure-it-out | Banner + NOTICE + DMI; light Task/path fix |
| **B-conflict** | arena, architect, interrogate, no-comments | Heavy rewrite → org agents / parallel-dispatch |
| **B-conflict-lite** | unslop, how, why | Surgical (caveman coexist / vp-research broker) — not banner-only |
| **C** | poteto-mode (+ playbooks, worker) | Gate adapters; autonomy off; autopilot verify-only |
| **D-meta** | reflect, correct, create-*-skill, maintain-*-skill, make-bot-ui | Pack-edit approve phrase; secrets policy for make-bot-ui |

### Deleted / redirected (do not revive)

| Former id | Status |
|-----------|--------|
| `setup-pstack` | **Deleted** — see `adapter-setup-pstack-config.md` (deprecated note only) |
| `teach`, `sharpen`, `in-your-own-words`, `poteto-help`, `ketchup-video`, `automate-me`, `statechart` | **Deleted** |
| `swarm` (flat pstack leaf) | **Deleted** — use `parallel-dispatch` + `swarm-*` org skills |
| 24× `skills/principle-*` | **Merged** → `skills/principles/` |

## Conflict summary (≤1 screen)

Full matrix SoT: `skills/pstack-intake/references/conflict-matrix.md` — **do not** paste into leaves.

| Conflict | Org wins → pstack adapts |
|----------|--------------------------|
| poteto / never-block / autopilot | cto + cro-loop + tech-lead; silence≠approval → strip autonomy; verify-only / named merge |
| architect | consult under cto / vp-architecture; no silent implement |
| arena (ex-swarm slash) | parallel-dispatch + `swarm-*` + caps + protocol + disjoint `touches[]` / worktrees |
| how / why (external) | `Task` `vp-research` only (`teach` skill deleted — local teach verb OK) |
| unslop | coexist with caveman; never override subagent ultra/envelopes |
| no-comments | `Task` staff-engineer (or review lane); no comment-sicko agent |
| setup-pstack | **skill deleted**; models inherit parent / Cursor picker; forbid `pstack-models.mdc` + vendor YAML |
| main-chat edits / protocol / git-safety | boundary + envelopes + DotMate GPG / no force default |
| dual-load / soft kit | mutual exclusion; fail-closed stubs; **no** vendor-pstack sync scripts |

## Pointer convention (frozen)

Pack-relative only:

```text
skills/pstack-intake/references/<file>.md
```

After stow, leaves may also resolve via `$HOME/.cursor/skills/<id>/` for their own trees; **shared** adapters always cite the pack-relative `pstack-intake/references/` path above. **Forbid** reference filenames equal to leaf skill ids (`swarm.md`, `unslop.md`, …).

## References index (expected)

Sibling-owned; assume present after P1 step 4b:

| File | Role |
|------|------|
| `skills/pstack-intake/references/org-intake-banner.md` | Banner template only (≤12 lines **and** ≤800 chars) |
| `skills/pstack-intake/references/conflict-matrix.md` | Full conflict matrix SoT |
| `skills/pstack-intake/references/adapter-task-rewrite.md` | Task targets → named org agents; local; envelopes |
| `skills/pstack-intake/references/adapter-broker-vp-research.md` | External docs/HTTP → vp-research |
| `skills/pstack-intake/references/adapter-caveman-coexist.md` | unslop ↔ caveman coexistence |
| `skills/pstack-intake/references/adapter-autonomy-gate.md` | poteto autonomy / autopilot gates |
| `skills/pstack-intake/references/adapter-setup-pstack-config.md` | setup-pstack **deleted** / deprecated note only |
| `skills/pstack-intake/references/cursor-team-kit-stubs.md` | Fail-closed soft kit stubs |

## Vendor sync (removed)

This pack does **not** ship `scripts/vendor-pstack-skills.sh`, `configurations/vendor/pstack-models.yml`, or `pstack.lock.yml`. Skills live in-tree; attribution via per-skill `NOTICE` only. Do not advertise a vendor sync pipeline.

## Token-opt rules (pointer)

Canonical: plan Adaptation standards §13 + verify A–D.

- Banner: contiguous Org intake blockquote ≤12 lines **and** ≤800 chars; fill from `org-intake-banner.md` only.
- Leaves: no conflict-matrix paste; no duplicate adapter essays — pointer lines only.
- Briefs: class-scoped; never load all leaf `SKILL.md` files into one agent context.
- Ownership: thick map here; thin leaves elsewhere.

## Named approval phrases (stub)

| Phrase | Meaning |
|--------|---------|
| `approve pack skill edit: <id>` | Allow an edit to a pack skill leaf (reflect / correct flows) |
| `approve pstack script unstub: <skill-id> <script-relpath>` | Un-stub one script (rare; prefer skills-only) |
| `approve pstack npm: <skill-id>` | Allow npm for one skill under lock/hash policy |
| `proceed` | Next parallel **group** only — **not** npm / unstub |

No `approve pstack vendor merge` — vendor sync tooling removed.
