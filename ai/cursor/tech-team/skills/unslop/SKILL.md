---
name: unslop
description: User-invoke prose cleanup — cut AI tells from main-chat / user-facing entrypoint finals. Coexists with org caveman + entrypoint-personalization; never Task/subagent/envelope traffic.
disable-model-invocation: true
---

> **Org intake (tech-team):** Upstream pin in NOTICE (MIT © Lauren Tan / pstack). Pack: `ai/cursor/tech-team/skills/unslop/`. Id: `unslop`. **User invoke only** (`/unslop` or ask); does **not** replace org caveman / entrypoint-personalization. **Org gates win.** Keep `disable-model-invocation: true`. Adapt: `skills/pstack-intake/references/` (no matrix paste).
> **Hard scope:** IN = main-chat / user-facing entrypoint finals when invoked. OUT = `Task` children, envelopes, parent→child prompts, ultra subagent voice. Soft `/deslop` prose → here; non-prose kit → stub.

# Unslop

DotMate / tech-team **opt-in prose cleanup**. Operator invokes `/unslop` (or asks to deslop prose). Scan the in-scope text for the numbered rules below, rewrite, preserve meaning and intended tone.

This skill is a **cleanup layer** on top of always-on voice — it does **not** replace caveman defaults or entrypoint `operator_readability`.

## Scope boundary (org hard gate)

| Surface | May unslop? |
|---------|-------------|
| Main chat → human (after user invoke) | **Yes** |
| Entrypoint user-facing finals (`cto`, `code-reviewer`, `bug-bot`, …) when invoked for that surface | **Yes** |
| `Task` children / subagent sessions | **No** |
| `subagent-response-protocol` YAML envelope fields | **No** |
| Parent → child `Task` prompts / coordinator↔specialist traffic | **No** |
| Caveman **ultra** subagent voice | **No** — leave unchanged |

**Refuse** any request that would “deslop,” expand, or re-voice envelopes, Task briefs, or ultra child output. Teaching unslop on those surfaces is an anti-pattern.

Soft kit `/deslop`: **prose-only** maps here. Non-prose kit (CLI/UI/control surfaces) → **fail-closed stub** — do not invent marketplace installs or live kit runs. See `skills/pstack-intake/references/cursor-team-kit-stubs.md`.

Coexist (caveman + personalization precedence): `skills/pstack-intake/references/adapter-caveman-coexist.md`.

**No fan-out from this skill.** Do not spawn `Task` / `generalPurpose` / marketplace agents to “clean” text. Edit the in-scope prose in place.

## How to run

1. Confirm user invoke (`/unslop`, explicit ask, or soft `/deslop` prose map).
2. Confirm surface is **IN** scope (table above). If OUT → refuse that part in one line.
3. Scan for rule ids below; rewrite hits. Keep security-autoclarity wording literal.
4. Return cleaned prose. Do not change code fences, paths, severity labels, or protocol fields if they appear in mixed paste — leave those blocks alone.

Rule numbers are **stable ids** other skills may cite. A removed rule leaves a gap — do not renumber.

## Anti-slop rules (stable ids)

3. No trailing "-ing" phrases that add no fact ("highlighting...", "ensuring...").
5. No vague attributions ("experts believe"). Name the source or delete.
7. No AI vocabulary: additionally, crucial, delve, enhance, foster, landscape, pivotal, showcase, testament, underscore, vibrant.
8. Say "is" or "has", not "serves as", "stands as", "boasts", "features".
9. No "not just X, but Y". State the point.
10. Don't force ideas into threes.
11. One name per thing. Repeat it.
12. No "from X to Y" unless X and Y sit on a real scale.
13. No em dashes, en dashes, or hyphens used as dashes, and no parentheses in their place. Use a period or a comma.
14. A colon goes before a list or an example, never mid-sentence as a connector.
15. Don't bold every proper noun or acronym.
16. No bold label and colon that restates its line ("**Performance:** Performance improved..."). A bold lead-in that ends in a period and adds new detail is fine.
17. Sentence case headings.
18. No decorative emojis.
19. Straight quotes.
20. No chatbot phrases ("I hope this helps!", "Let me know if...").
22. No praise or agreement openers. Respond directly.
23. Cut filler. "In order to" becomes "to". Delete "it is important to note that".
24. One hedge at most: "may".
25. No generic conclusions. State specific plans or facts.
26. No abstract metaphor nouns: substrate, wedge, vector, nexus, primitive, harness, surface, scaffolding, paradigm, ratchet, north star, flywheel. Use the concrete word.
27. Say what it does, not how it feels. Name the mechanism or the number. Cut a sentence that could appear unchanged in another project's docs.
28. One idea per sentence. Split a sentence the reader has to reread.
29. Active voice. Name the actor unless it is unknown or doesn't matter.
30. Cut adverbs or use a stronger verb. Give the number.
31. Use the plain word: "use", not "utilize" or "leverage".
32. No metaphor, aphorism, personified code, or figurative verb where a literal phrase exists.
33. Write whole sentences with their articles and verbs. Spell out arrows and abbreviations. (Applies only to **in-scope** user-facing prose — never rewrite envelope / ultra traffic.)

Conflicts: `skills/pstack-intake/references/conflict-matrix.md` (full SoT).
