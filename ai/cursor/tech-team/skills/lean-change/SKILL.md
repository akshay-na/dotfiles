---
name: lean-change
description: >
  Opt-in YAGNI / smallest-complete-change checklist for implementers.
  Invoke explicitly when you want a lean-diff pass — not always-on.
  Inspired by ideas from ponytail (MIT); rewritten in org voice.
  Does not replace no-plan-crumbs, caveman, or swarm/CRO floors.
version: 1
# Attribution: concepts adapted from ponytail (MIT © 2026 DietrichGebert).
# See ../../THIRD_PARTY/ponytail-NOTICE.md. This file is a rewrite, not a paste.
---

# Lean change (opt-in)

**Requestable only.** Do not treat as alwaysApply. Levels here are **not** caveman lite/full/ultra.

Use when the user asks for a lean/YAGNI pass, or when an implementer wants a short pre-diff checklist.

## Smallest-complete ladder

Prefer the first step that fully satisfies the request:

1. **Reuse** — call or extend an existing helper/module if it already fits.
2. **Local edit** — change the fewest lines in the owning file.
3. **Extract** — only after stable repetition (see `abstraction-judgment` rule of three).
4. **New module / framework** — last resort; needs clear boundary + callers.

Stop climbing when the request is met. Do not pre-build for imagined futures.

## Never-cut list

Do **not** delete or skip these in the name of lean:

- Trust-boundary checks and authz gates
- Data-loss / irreversible-action error handling
- Security validation on untrusted input
- Accessibility requirements already in scope
- Observability required by the plan or SLO

Lean ≠ strip safety. Align with security-autoclarity when those themes appear.

## Caller-grep before edit

Before reshaping a shared symbol:

1. Grep callers (and tests) for the symbol / path.
2. Note fan-in; if high, prefer additive change over signature break.
3. If zero callers outside the edit set, prefer delete/inline over keep-alive wrappers.

## Comment hygiene

- Prefer **one line of why** when a comment is needed — not a changelog.
- **Forbidden:** orchestration breadcrumbs in product comments (`Phase N:`, `Group A`, `CRO pass`, plan paths) — see `no-plan-crumbs`.
- **Forbidden:** product `shortcut:` / agent provenance markers.

## Shortcut debt (brain/docs only)

If you ship a temporary shortcut, record debt under brain risks or `<project>/.cursor/docs/` — **never** as markers in product source.

## What this skill is not

- Not a replacement for `abstraction-judgment`, `no-plan-crumbs`, or `pre-execution-validation`
- Not an always-on YAGNI rule file
- Not a ponytail agent / band / hook installer port
- Not a caveman level switch

## Related

- `skills/abstraction-judgment/SKILL.md`
- `skills/no-plan-crumbs/SKILL.md`
- `THIRD_PARTY/ponytail-NOTICE.md`
