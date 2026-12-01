# Adapter: setup-pstack — skill deleted / deprecated

**Decision refs:** plan Adaptation std 8; D-3 (superseded for model files); org-native skills-only.

## Status

**`skills/setup-pstack/` is deleted.** Do **not** revive the leaf. This adapter is a **deprecated note only**.

## Write target

**None.**

- Do **not** write `configurations/vendor/pstack-models.yml` (path removed).
- Do **not** invent a replacement pack YAML map.
- Models: Cursor model picker for the chat, or omit `model` on `Task` so the child inherits the parent.

## Forbidden

- Creating or updating `~/.cursor/rules/pstack-models.mdc`
- Writing any always-on / `alwaysApply: true` rule that clobbers org rules
- Writing under `~/.cursor/plugins/**` or marketplace plugin paths
- Restoring vendor sync scripts / lock files / staging dirs for model maps
- Recreating `skills/setup-pstack/SKILL.md`

If accidental `~/.cursor/rules/pstack-models.mdc` (or leftover vendor YAML) appears: **delete it** — not pack SoT.

## Operator notes

- Org always-on rules **win** over any upstream setup-pstack guidance.
- Historical mentions of `/setup-pstack` in docs/adapters = deprecated pointer only.
