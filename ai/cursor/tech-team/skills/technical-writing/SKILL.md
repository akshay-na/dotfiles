---
name: technical-writing
description: "Layered technical-writing standard: Diátaxis structure, Google developer style sentences, STE instruction rules, Global English syntax. Use for /technical-writing or when writing or reviewing docs, RFCs, readmes, PR descriptions, or commit messages."
disable-model-invocation: true
---

> **Org intake (tech-team):** Upstream pstack pin `2f87c85` / skill `technical-writing` (MIT © Lauren Tan / pstack; URL in NOTICE). Pack: `ai/cursor/tech-team/skills/technical-writing/`. Id: `technical-writing`. **User invoke only** (`/technical-writing` or ask); does **not** replace named org systems. **Org gates win.** Keep `disable-model-invocation: true`. Adapt: `skills/pstack-intake/references/` (no matrix paste).
> **Hard scope:** user-facing prose only. Coexist with unslop/caveman. Never rewrite envelopes. External style guides → Task `vp-research`.

# Technical writing

DotMate / tech-team **user-facing** writing standard. Write so a tired engineer understands on the first read. Applies to docs, RFCs, READMEs, PR descriptions, commit messages when this skill is invoked.

## Scope boundary (org hard gate)

| Surface | May apply this skill? |
|---------|------------------------|
| Main chat → human; docs / RFCs / READMEs / PR bodies / commit messages | **Yes** (after user invoke) |
| Entrypoint user-facing finals when asked to polish that surface | **Yes** |
| `Task` children / subagent sessions / caveman **ultra** | **No** |
| `subagent-response-protocol` YAML envelope fields | **No** — never rewrite, expand, or “style” envelopes |
| Parent → child `Task` prompts / coordinator↔specialist traffic | **No** |

**Refuse** any ask that would restyle envelopes, Task briefs, or ultra child output.

**Coexist:** org `caveman` + entrypoint personalization stay authoritative for voice defaults. Optional `/unslop` is a cleanup layer on in-scope prose only — `skills/pstack-intake/references/adapter-caveman-coexist.md`. Soft `/deslop` prose → `unslop`; non-prose kit → stub (`cursor-team-kit-stubs.md`).

**External style guides / Diátaxis manuals / vendor writing docs** → `Task` `vp-research` only (`adapter-broker-vp-research.md`). Do not leaf-fetch HTTP or marketplace `plugins/` docs paths.

## Defaults

- Cut every word that does no work.
- Prefer short everyday words ("use", not "utilize").
- When a rule makes a sentence worse, fix another way or leave it.
- Write the real symbol, file, flag, or command — not a synonym.
- Don't invent jargon. Define a named pattern the first time.

## Vary the rhythm

- Mix sentence lengths. Split two-thought sentences. Keep one-thought longs.
- Have a view in explanation. Keep reference dry.
- Be specific: "a column rename fails the build", not "schema changes can cause issues".

## Pick the mode first (Diátaxis)

One document, one mode. Don't mix. Split and link instead.

- **Tutorial:** learning by doing. Say what the learner will build. Every step has a visible result. Explanation = one clause + link.
- **How-to:** steps to a goal. Assume competence. Action only. Allow forks. Name by the task.
- **Reference:** facts for lookup. Dry, complete, sure. Mirror the thing described.
- **Explanation:** understanding and why. One bounded topic. Context, history, constraints, alternatives. Opinion only here.

## Sentences (Google developer style)

- Address the reader as "you", present tense.
- Say who does what. Passive only when actor unknown or beside the point.
- Instructions as commands. Condition before instruction; common case first.
- No buzzwords, figurative language, "please", or "simply" / "easy" / "quickly" in procedures.
- Don't pre-announce. Don't start consecutive sentences with the same phrase.
- Link text says where the link goes.
- Headings carry the point, sentence case. One h1; no skipped levels.
- Numbered lists for sequences; bullets otherwise. Introduce lists with a complete sentence; keep items parallel.
- Code in code font. UI in bold. Serial commas. Drop "etc.".

## Load one thought at a time (STE)

- One instruction per sentence. One thought elsewhere.
- Split instructions ≳20 words; other sentences ≳25.
- Warning/condition before the guarded step.
- Keep "the" and "a". One meaning per word; one word per action.
- Procedures as direct commands — not narration, not passive.
- Avoid "-ing" where a cleaner verb works.

## Global English

- Keep "only" / "not" next to the word they change.
- Break long noun strings.
- Every "it" / "they" / "this" points at one obvious noun. Never "this"/"which" for a whole clause.
- Don't drop verbs or structural "that".
- Repeat articles in a series when it prevents a misread. Say which parts "and"/"or" joins.
- Periods over semicolons/em dashes. No slashes or "(s)". Parentheticals = full grammatical units.
- One name per thing. Skip idioms, colloquialisms, Latin abbreviations, metaphors.

## Repo specifics

- Apply **unslop** (user-invoke) for AI-tell cleanup on in-scope docs — not envelopes.
- PR/commit bodies: every layer except Diátaxis applies. Briefing under a minute. No swarm logs, SHA dumps, or metric tables — link them.
- Product UI strings: use the product's copy guidelines, not this skill.
- Indent snippets with tabs when that is repo convention; otherwise match the file. Real paths. Counts/trees true at the landing commit; include the regen command.

## Pointers

- Caveman coexist: `skills/pstack-intake/references/adapter-caveman-coexist.md`
- Broker: `skills/pstack-intake/references/adapter-broker-vp-research.md`
- Soft kit stubs: `skills/pstack-intake/references/cursor-team-kit-stubs.md`
- Conflicts: `skills/pstack-intake/references/conflict-matrix.md`
