# Adapter: Task target rewrite (org agents)

**Audience:** conflict leaves that spawn work (`swarm`, `arena`, `architect`, `interrogate`, `no-comments`, poteto-mode workers) and any playbook that mentions Cursor Task personas.

**SoT (do not restate full text):** `agent-orchestration.mdc`, `main-chat-orchestration-boundary.mdc`, `subagent-response-protocol`, `templates/agent-task-spec-v1.yml.tmpl`, `hooks/subagent-task-antidup-preflight.sh`.

## Forbidden upstream targets → org rewrite

| Upstream / marketplace cue | Rewrite to (examples) | Notes |
|----------------------------|----------------------|-------|
| `generalPurpose` | named org agent (`staff-engineer`, `explore`, `vp-research`, `cto`, …) | Never leave generic Task type in vendored prose |
| `environment: cloud` / cloud default | **local** default | No cloud fan-out unless human explicitly overrides outside this pack |
| `poteto-agent` | `staff-engineer` or project `dev-*` when present | **Do not** vendor `poteto-agent` as a pack agent (default) |
| `comment-sicko` | `staff-engineer` (implement/hygiene) or `code-reviewer` lane | **Do not** vendor `comment-sicko`; deprecate persona language |
| Peer specialist → peer specialist | via `cto` / `tech-lead` / `code-reviewer` / `bug-bot` | **No lateral peer Task** |

## Local default + protocol

1. **Local first:** Task/dispatch runs on the operator machine / workspace. Drop cloud environment defaults from skill bodies and scripts.
2. **Envelopes:** every adapted fan-out child **must** emit a single fenced YAML `subagent-response-protocol` envelope. Parent: parse → one reformat retry → reject merge on persistent malformed.
3. **No lateral peers:** specialists do not Task each other sideways. Route through orchestrator entrypoints. Exemption patterns stay org-owned (`bug-bot` hunt, CRO clarification caps) — pstack skills must not invent new lateral paths.
4. **Main-chat:** mode/slash may orchestrate; **mutations** go through Task implementers (`staff-engineer` / `dev-*`), never inline main-chat edits for product trees.

## Briefs: agent-task-spec + REF large blobs

- Shape parent→child briefs after `templates/agent-task-spec-v1.yml.tmpl` (task_id, requested_agent, touches/globs, caps, merge contract, payload budget).
- Keep payloads lean: phase-shard + class-scoped `touches[]` only.
- Large blobs / skill dumps / diffs across the parent↔child boundary → ASCII **REF** tokens only:
  - `<REF:path#sha256:<64 hex>#size:<bytes>>`
  - Do **not** paste full leaf trees or duplicate matrix/adapters into Task payloads.
- Class A briefs: ≤6 principle ids per Task + shared banner REF. Conflict waves: leaf + matching `adapter-*.md` only.

## Caps (swarm / arena)

- Clamp concurrency to `min(N, max_concurrent_subagents, instance_cap)` from `configurations/orchestration-policies/subagent-caps.yml`.
- Disjoint `touches[]` **or** worktree-per-candidate; never N writers on one tree.
- Point to `parallel-dispatch` + antidup; helper skills are **not** floor-bearing coordinators.

## Leaf pointer formula

> Task rewrite: `skills/pstack-intake/references/adapter-task-rewrite.md` (named org agents; local; envelopes; no peer lateral; agent-task-spec + REF).

## Adapt checklist (surgical)

1. `rg 'generalPurpose|environment:\s*cloud|poteto-agent|comment-sicko' skills/<id>` → **0** live hits (deprecation → rewrite notes OK).
2. Replace fan-out instructions with named `Task` agents + envelope requirement.
3. Add pointer line; do not paste this adapter into the leaf.
4. Keep `disable-model-invocation: true` + org intake banner.
)