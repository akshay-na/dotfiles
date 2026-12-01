# Org intake banner — TEMPLATE ONLY

**Audience:** authors of thin vendored pstack leaves. Paste the filled blockquote into each leaf `SKILL.md` under frontmatter. Do **not** invent per-leaf banner essays.

**Hard caps (both bind after fill):** contiguous Org intake blockquote = from `> **Org intake` through last contiguous `>` line before body → **≤12 lines** AND **≤800 chars**. Fail closed if either exceeded.

**Placeholders (required fill):** `{{SKILL_ID}}`, `{{UPSTREAM_URL}}`, `{{PACK_PATH}}`. Optional slash hint may reuse `{{SKILL_ID}}`. No essay; no conflict-matrix paste; pointer to shared refs only.

**Tone:** mirror `skills/i-have-adhd/SKILL.md` org-intake blockquote (terse, gates-first) — reusable template, not a copy of that skill.

---

## Template (copy + fill)

**Default (prefer — usually 1 `>` line):**

```markdown
> **Org intake (tech-team):** Upstream {{UPSTREAM_URL}} (MIT © Lauren Tan / pstack). Pack: `{{PACK_PATH}}`. Id: `{{SKILL_ID}}`. **User invoke only** (`/{{SKILL_ID}}` or ask); does **not** replace named org systems. **Org gates win.** Keep `disable-model-invocation: true`. Adapt: `skills/pstack-intake/references/` (no matrix paste).
```

**Optional second hard-scope line** (use only when needed; **total** still ≤12 lines / ≤800 chars — shorten URL/path first if over):

```markdown
> **Hard scope:** slash/local only. Phased/arch/security/product mutations → org entrypoints. `Task`/envelopes unchanged by this skill.
```

Avoid blank `>` separators (they count toward the 12-line cap).

## Fill checklist

1. Replace all `{{…}}` — no leftover braces.
2. Count contiguous `>` lines ≤12; measure filled chars ≤800 (both bind).
3. Confirm DMI true in frontmatter (banner reminds; frontmatter enforces).
4. Leaf body adds at most a one-line pointer to `skills/pstack-intake/references/<file>.md` — never duplicate this template under leaf `references/`.
)