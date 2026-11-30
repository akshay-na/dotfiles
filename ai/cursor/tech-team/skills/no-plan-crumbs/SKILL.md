---
name: no-plan-crumbs
description: >
  Shaped-token patterns and remediation for keeping orchestration breadcrumbs
  (Phase N, Group, shard, CRO pass, plan paths) out of product trees.
  Use when writing/reviewing product diffs, pre-write self-review, or code-review
  findings with category orchestration_crumb. Companion to rules/no-plan-crumbs.mdc.
version: 1
---

# No-plan-crumbs (pattern library)

Canonical surface ACL lives in `rules/no-plan-crumbs.mdc`. This skill holds **shaped** detection patterns only — never bare-word greps for `phase`, `group`, or `shard`.

## Path allowlist (skip detection)

Do **not** flag matches under:

- `<project>/.cursor/docs/plans/**`
- `<project>/.cursor/docs/{reviews,runbooks,bugs,decisions}/**`
- `~/ai-brain/**` (session ledgers, orchestration audit)
- Pack SoT describing the ban (`agents|rules|skills|configurations` under tech-team / stowed `~/.cursor`)
- Task briefs, subagent envelopes, chat ops text

## Shaped token patterns (product FORBID)

Use these (or equivalent) when scanning product diffs. Treat hits as advisory unless volume is high.

| Intent | Example shaped pattern |
|--------|------------------------|
| Numbered phase label | `Phase[[:space:]]*[0-9]+` or `Phase[[:space:]]*[0-9]+:` |
| CRO pass header | `CRO[[:space:]]+pass` |
| Letter group label | `Group[[:space:]]+[A-Z]\b` |
| Plan path breadcrumb | `\.cursor/docs/plans/` |
| Shard id (shaped) | `shard[_-]?[0-9]+` / `shard_id` in comments |
| Parallel group id | `parallelizable_with` / `depends_on:` in product comments |

**Never** use bare `\bphase\b|\bgroup\b|\bshard\b` alone — domain vocabulary false positives (render phase, user group, DB shard).

## Remediation

1. Strip orchestration labels from product comments/strings.
2. Move scheduling/topology notes into the plan under `.cursor/docs/plans/` (or brain ledger).
3. Keep domain words that are not orchestration shaped tokens (e.g. "phase of the moon", "customer group").
4. ADR/KB: at most one soft plan-path cite; no Phase/Group/CRO spam.

## False-positive notes

| Hit class | Likely FP? | Action |
|-----------|------------|--------|
| `phase` in physics/UI copy | Yes if bare | Ignore without shaped prefix |
| `Group By` SQL / API | Yes | Ignore unless `Group A`/`Group B` plan style |
| Real DB `shard` config | Yes | Ignore unless paired with plan/CRO/phase crumbs |
| Plan markdown under `.cursor/docs/plans` | Allowlist | Never flag |

## Reviewer category

`code-reviewer` uses finding category **`orchestration_crumb`**. Default severity **medium**; raise to **high** when many product files are polluted.

## Related

- Rule: `rules/no-plan-crumbs.mdc`
- Opt-in lean diffs: `skills/lean-change/SKILL.md` (does not replace this ban)
