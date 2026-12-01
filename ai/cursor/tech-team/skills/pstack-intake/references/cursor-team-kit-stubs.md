# cursor-team-kit stubs (fail-closed) — D-5

**Decision refs:** plan Adaptation std 7; D-5; Phase P6c.

Soft deps `/deslop`, `control-cli`, and `control-ui` are **not** in pstack and are **not** vendored in this intake plan. Treat them as **missing kit**.

## Policy (this plan)

- **Stub only.** Skip until a **separate** cursor-team-kit vendor plan lands (D-5 / OR-4).
- **Never invent** plugin success paths, marketplace installs, or fake “run control-cli / control-ui” happy paths.
- **Never** `/add-plugin`, hunt `~/.cursor/plugins/**`, or invent kit commands to “make it work.”
- Fail closed: tell operator the dependency is stubbed; stop that branch of work.

## `/deslop` → `unslop` (prose-only)

| Request | Action |
|---------|--------|
| User asks `/deslop` or kit deslop | Map to pack skill **`unslop`** for **prose-only** cleanup |
| Needs kit CLI / UI / non-prose control surface | **Skip** — stub; do not simulate kit |

`unslop` itself is B-conflict-lite (caveman coexist); follow `adapter-caveman-coexist.md` when that leaf lands. This stub does **not** re-author caveman rules.

## `control-cli` / `control-ui`

| Request | Action |
|---------|--------|
| Any invoke of `control-cli` / `control-ui` | **Fail-closed stub:** “not vendored; D-5 — separate plan required” |
| Suggest installing / running plugin kit | **Forbidden** |

## Leaf authoring checklist

When a vendored skill mentions these names:

1. Replace success-path instructions with a one-line pointer to this file.
2. Keep zero invented argv / plugin IDs.
3. Prefer delete of kit-only paragraphs over parallel “org essay.”

## Verification cue

`rg 'cursor-team-kit|control-cli|control-ui|/deslop' skills` → stub/skip guidance only; no fake run-success language.
