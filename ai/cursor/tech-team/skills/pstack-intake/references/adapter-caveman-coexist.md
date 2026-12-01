# Adapter: `unslop` coexist with org caveman + personalization

**Audience:** thin leaf `unslop` (and any prose-cleanup playbook that would fight org voice rules).

**SoT (do not restate):** `caveman.mdc` / skill `caveman`, `entrypoint-personalization.mdc` + `configurations/entrypoint-personalization.yml`, `subagent-response-protocol` (envelopes). Prior intake pattern: `skills/i-have-adhd/` hard scope.

## Precedence

1. **Always-on org rules** win over vendored pstack skills.
2. Org **caveman** defaults + entrypoint **operator_readability** (ADHD-scannable) stay authoritative for main-chat / user-facing entrypoints unless the human explicitly changes level (`/caveman …`, stop phrases).
3. **`unslop`** = **user-invoke only** (`disable-model-invocation: true`). Opt-in prose cleanup layer — **never** auto-replace caveman or personalization defaults.
4. **`i-have-adhd`** (when user-invoked) coexists the same way: main-chat / user-facing only; does not silence caveman policy for subagents.

## Boundaries (hard)

| Traffic | Voice / shaping | `unslop` may touch? |
|---------|-----------------|---------------------|
| Main chat → human | caveman **full** + entrypoint personalization | Yes, **after** user invoke — cleanup fluff; keep substance; do not erase security-autoclarity |
| Entrypoint user-facing finals (`cto`, `code-reviewer`, `bug-bot`, …) | same as main chat | Yes when user invoked unslop for that surface |
| `Task` children / subagents | caveman **ultra** + single YAML envelope | **No** |
| Envelope fields / protocol compressed strings | protocol SoT | **No** — never “deslop” or expand envelopes |
| Parent → child Task prompts | lean briefs | **No** unslop rewrite of protocol/contract text |

**Never override subagent ultra/envelopes.** If unslop prose would change envelope shape, severity fields, or `_marker` handling → refuse that part.

## Leaf pointer formula

> Prose cleanup coexist: `skills/pstack-intake/references/adapter-caveman-coexist.md` (user-invoke; no subagent/envelope override).

No caveman essay in the leaf. Map soft kit `/deslop` → this leaf + adapter when kit is stubbed (see `cursor-team-kit-stubs.md`).

## Adapt checklist (surgical)

1. Banner: user-invoke only; does **not** replace org caveman / entrypoint-personalization.
2. Neutralize always-on or “replace default voice” claims in upstream body.
3. Add hard OUT OF SCOPE: Task/subagent/envelope traffic.
4. Keep lean upstream cleanup tactics for **in-scope** surfaces only.
)
