# Task orchestration runbook

Operator / tutorial companion to the thin ops API in
[`skills/task-orchestration/SKILL.md`](../../skills/task-orchestration/SKILL.md).
Long tables + schemas:
[`configurations/task-orchestration-reference.yml`](../../configurations/task-orchestration-reference.yml).

Canonical signals / pipelines: `configurations/routing-table.yml`.
Related skills: [`parallel-dispatch`](../../skills/parallel-dispatch/SKILL.md),
[`cro-loop`](../../skills/cro-loop/SKILL.md),
[`team-discovery`](../../skills/team-discovery/SKILL.md).

---

## Repo detection protocol

```
Input: task_description, mentioned_files[], current_working_directory
Output: target_repo, repo_root_path

1. Extract file/folder references from task
   - Parse @-mentions (e.g., @src/components/Button.tsx)
   - Parse quoted paths
   - Parse inline code paths

2. For each referenced file:
   - Resolve to absolute path
   - Walk up to find .git directory
   - Record repo root path

3. Check current working directory:
   - Walk up to find .git directory
   - If found, record as fallback repo

4. Validate repo consistency:
   - If all files belong to same repo → target_repo = that repo
   - If files span multiple repos → SPLIT task into per-repo subtasks
   - If no files referenced → use current_working_directory repo

5. Return:
   - target_repo: repo name (folder name or git remote name)
   - repo_root_path: absolute path to repo root
```

## Repo isolation rules

```
CRITICAL: Never mix agents between repositories in the same task.

1. Each repo has its own project-level agents:
   - {repo}/.cursor/agents/tech-lead.md   # legacy local; org tech-lead is entrypoint
   - {repo}/.cursor/agents/dev-*.md
   - {repo}/.cursor/agents/sme-*.md
   - {repo}/.cursor/agents/qa-*.md

2. Org-level agents are shared (invoked via CTO / orchestrators):
   - ~/.cursor/agents/cto.md
   - ~/.cursor/agents/vp-*.md
   - ~/.cursor/agents/ciso.md
   - ~/.cursor/agents/sre-lead.md
   - ~/.cursor/agents/staff-engineer.md
   - ~/.cursor/agents/vp-research.md

3. When task spans multiple repos:
   - Create separate task entries for each repo
   - Each subtask routes via org tech-lead → that repo's team_path
   - Parent task tracks completion of all subtasks
   - Merge outputs only after all subtasks complete
```

## Multi-repo task splitting (example)

```yaml
# Original task spanning repos A and B
original_task:
  description: "Update auth logic in backend and frontend"
  files:
    - backend-repo/src/auth.ts
    - frontend-repo/src/AuthContext.tsx

subtasks:
  - task_id: task-abc123-auth-backend
    repo: backend-repo
    team_path: backend-repo/.cursor/agents/
    description: "Update auth logic in backend"
    files: [backend-repo/src/auth.ts]

  - task_id: task-abc124-auth-frontend
    repo: frontend-repo
    team_path: frontend-repo/.cursor/agents/
    description: "Update auth logic in frontend"
    files: [frontend-repo/src/AuthContext.tsx]

parent_task:
  task_id: task-abc122-auth-multiproject
  subtasks: [task-abc123-auth-backend, task-abc124-auth-frontend]
  state: running
  completed_subtasks: []
```

`tech-lead` resolves the project team per `target_repo` at dispatch time;
subtasks pin `team_path`, not a per-repo tech-lead path.

---

## Team availability protocol

```
Input: repo_root_path, requires_execution_in_repo (boolean)
Output: team_sufficient_or_bootstrapped, action_taken

1. Enumerate agents directory:
   - Path glob: {repo_root_path}/.cursor/agents/
   - Matches: dev-*.md, reviewer-*.md, sme-*.md, qa-*.md, devops*.md

2. If ≥1 matching file exists → team_sufficient_or_bootstrapped = true ; stop

3. If none exist AND requires_execution_in_repo is false → allow planning/routing-only; may log informational "no project team"; stop

4. If none exist AND requires_execution_in_repo is true → invoke vp-onboarding (blocking) to bootstrap typed project agents ; re-list directory ; if still empty → fallback per routing table / log decision_type:fallback ; return

5. Return status (never treat org-tier tech-lead file under ~/.cursor/agents as repo team presence)
```

### Onboarding invocation

```yaml
vp_onboarding_invocation:
  agent: vp-onboarding
  target_repo: {repo_root_path}
  mode: bootstrap
  wait_for_completion: true
  on_success:
    - Re-read {repo}/.cursor/agents/ to discover new agents (dev/reviewer/sme/qa/devops patterns)
    - Update agent registry for this repo
    - Proceed with original task routing / dispatch
  on_failure:
    - Mark task as blocked or escalate with decision trail
    - Report: "Cannot execute task — project agents not bootstrapped"
    - Suggest: "Run vp-onboarding manually on {repo_name}"
```

### Multi-folder workspace

Cross-ref: [`team-discovery`](../../skills/team-discovery/SKILL.md). Workflow:
`discover` → `classify` → `dispatch`. Resolve multi-root or ambiguous folder
layouts into target partitions **before** spawning subtasks.
**Invariant (`on_ambiguous: ask_user`)** — if classification cannot prove
disjoint ownership, pause for user clarification; never silently assign
overlapping folder roots to concurrent work.

### Intra-role horizontal fan-out

- Skill: [`parallel-dispatch`](../../skills/parallel-dispatch/SKILL.md) — Level 3.
- Input: `fanout_hint` from `team-discovery` dispatch output.
- `partition_basis:` `path-prefix` | `module` | `service` | `single`.
- `instance_id` naming: `<role>#<n>` (e.g. `dev-frontend#2`).
- Handoff: [`dev-reviewer-qa-loop`](../../skills/dev-reviewer-qa-loop/SKILL.md)
  consumes the merged diff; overlaps → rollback telemetry (`agent-observability`).

---

## Pipeline override protocol

```
1. Check for explicit pipeline directive in user request
   - Pattern: /(?:use\s+)?pipeline:\s*(\S+)/i
   - Examples: "use pipeline: security-review", "pipeline: bug-fix"
   - If found → use specified pipeline, skip classification

2. Validate pipeline exists
   - Check: configurations/pipelines/{name}.yml exists
   - If valid → proceed with specified pipeline
   - If invalid → return error with available pipelines list

3. Extract available pipelines for error messages
   - List configurations/pipelines/*.yml
   - Return: "Pipeline '{name}' not found. Available: bug-fix, full-feature, ..."
```

---

## Classification algorithm

```
Input: user_request (string)
Output: task_type, confidence_score

1. Tokenize user_request (lowercase, split on whitespace/punctuation)
2. For each task_type in routing-table.yml:
   a. Count signal matches: overlap = signals ∩ tokens
   b. Calculate score: len(overlap) / len(signals)
   c. Store: {task_type, score, matches}
3. Rank by score descending
4. Apply tie-breaker: prefer higher complexity (high > medium > low)
5. Return top-scoring task_type with matches
```

### Compound rule application

When multiple task types score above threshold (0.3):

```
1. Collect all task types with score >= 0.3
2. Check compound_rules for matching combinations
3. If compound rule matches:
   - Use compound rule's pipeline
   - Merge always_include agents with default_agents
4. If no compound rule:
   - Use highest-scoring task type's defaults
   - Log other detected types for context
```

Example outputs: see `classification_example` / `routing_example` in
`configurations/task-orchestration-reference.yml`.

---

## Routing algorithm

```
Input: task_type, compound_types (optional)
Output: pipeline, agents[], requires_plan, complexity

1. Load task_type config from routing-table.yml
2. Set base values from task_type defaults
3. Apply always_include (union)
4. Apply compound rules (if compound_types provided):
   - For each compound_rule where if ⊆ compound_types:
     - Override pipeline; add always_include
5. Deduplicate agents, preserve order
6. Return routing result
```

Orchestrator classification is **advisory**. CTO may override with documented reason.

---

## State machine narrative

```
pending      → classified    (task type determined)
classified   → routed        (pipeline + agents selected)
routed       → running       (first stage started)
running      → stage_done    (stage completed successfully)
stage_done   → running       (next stage started)
stage_done   → success       (all stages done)
running      → failed        (stage failed)
failed       → retrying      (retry count < max)
retrying     → running       (retry started)
failed       → dead_letter   (retries exhausted)
dead_letter  → pending       (manual re-queue by user)
any          → cancelled     (user cancels)
```

Transition table + retry policy → `configurations/task-orchestration-reference.yml`.

### Task file example

```yaml
---
entity_name: session.current.task.a1b2c3
namespace: session.current
category: task
task_id: task-a1b2c3-add-auth-flow
task_type: feature
pipeline: full-feature
current_stage: review
state: running
agents_used: [cto, senior-dev, ciso]
stages_completed: [classify, route, plan]
stages_remaining: [review, implement, verify]
retry_count: 0
max_retries: 3
started_at: 2026-04-04T10:00:00Z
updated_at: 2026-04-04T10:15:00Z
tags: [task, feature, auth]
status: accepted
---

## Task Description

Add authentication flow with JWT tokens.

## Stage Outputs

### classify
- task_type: feature
- confidence: 0.85
- secondary: [security]

### route
- pipeline: full-feature
- agents: [cto, senior-dev, ciso]
- compound_rule: feature + security

### plan
- phases: 4
- estimated_steps: 12
- risks: 2 identified
```

Every state transition must: update `state`, update `updated_at`, append stage
output if applicable, move completed stages to `stages_completed`, remove from
`stages_remaining`.

---

## Output merging

```
Input: stage_outputs[] (from parallel stages)
Output: merged_output

1. Group outputs by artifact type:
   - summaries, risks, recommendations, code_changes

2. For each artifact type:
   a. Concatenate with stage headers: "### {stage_name}\n{content}\n"
   b. Deduplicate overlapping concerns:
      - Exact match → keep first
      - Semantic overlap → merge into single item
   c. Cap at 500 tokens per artifact type

3. Resolve conflicts:
   - Contradictory recommendations → flag for user review
   - Different risk assessments → use highest severity

4. Return merged_output
```

### Merge output format

```markdown
## Merged Stage Outputs

### Summary
{combined summaries from all stages}

### Risks
| Source | Risk | Severity | Mitigation |
|---|---|---|---|
| vp-architecture | ... | high | ... |
| ciso | ... | critical | ... |

### Recommendations
1. {deduplicated recommendation 1}
2. {deduplicated recommendation 2}

### Conflicts Requiring Review
- {stage_a} says X, but {stage_b} says Y
```

---

## Dead letter

Location: `session.current/dead-letter-{task_id}.md`

```yaml
---
entity_name: session.current.dead_letter.a1b2c3
namespace: session.current
category: dead_letter
original_task_id: task-a1b2c3-add-auth-flow
failed_stage: implement
retry_count: 3
failure_chain:
  - attempt: 1
    error: timeout
    timestamp: 2026-04-04T10:30:00Z
  - attempt: 2
    error: timeout
    timestamp: 2026-04-04T10:32:00Z
  - attempt: 3
    error: validation_error
    timestamp: 2026-04-04T10:35:00Z
strategies_attempted:
  - retry with backoff
  - reduced scope
  - alternative agent
tags: [dead_letter, failed, auth]
status: accepted
created_at: 2026-04-04T10:35:00Z
---

## Original Task

Add authentication flow with JWT tokens.

## Failure Analysis

Task failed at implement stage after 3 retries.

### Error Chain

1. **Attempt 1** (timeout): Stage exceeded 60s limit
2. **Attempt 2** (timeout): Stage exceeded 60s limit
3. **Attempt 3** (validation_error): Generated code failed linting

### Agent Outputs

#### senior-dev (attempt 3)

Partial implementation created but lint errors:
- Missing import for AuthService
- Undefined variable: tokenExpiry

## Recovery Options

1. **Manual fix**: User addresses specific errors and re-queues
2. **Reduced scope**: Break task into smaller pieces
3. **Alternative approach**: Use different implementation strategy

## Re-queue

To re-queue this task: "retry task-a1b2c3"
```

### Re-queue protocol

```
1. User requests: "retry task-{id}"
2. Find dead letter entry
3. Create new task entry with:
   - New task_id (new short_id, same slug)
   - original_task_id reference
   - State: pending
   - Retry context attached
4. Remove dead letter entry
5. Process from classification (may use cached type)
```

---

## Usage examples

### Basic classification

```
Input:
  task_description: "Fix the login button not responding on mobile"

Process:
  1. No pipeline override detected
  2. Signal match: "fix" → bug_fix (0.5)
  3. No compound rules apply

Output:
  task_id: task-x7y8z9-fix-login-button
  task_type: bug_fix
  pipeline: bug-fix
  agents: [senior-dev]
  requires_plan: false
  complexity: low
```

### Compound classification

```
Input:
  task_description: "Add user authentication with OAuth integration"

Process:
  1. No pipeline override detected
  2. Signal matches:
     - feature: "add" (0.33)
     - security: "auth" (0.25)
  3. Compound rule applies: feature + security

Output:
  task_id: task-a1b2c3-add-oauth-auth
  task_type: feature
  pipeline: full-feature
  agents: [cto, senior-dev, ciso]
  requires_plan: true
  complexity: high
```

### Explicit pipeline override

```
Input:
  task_description: "pipeline: security-review - Review the new API endpoints"

Process:
  1. Pipeline override detected: "security-review"
  2. Validate: configurations/pipelines/security-review.yml exists
  3. Skip classification, use specified pipeline

Output:
  task_id: task-d4e5f6-review-api-endpoints
  task_type: security (inferred from pipeline)
  pipeline: security-review
  agents: [ciso, senior-dev]
  requires_plan: true
  complexity: high
```

---

## Integration checklist

| Integration | Read / use |
|-------------|------------|
| Routing table | `configurations/routing-table.yml` — types, signals, defaults, compound, fallback |
| Pipelines | `configurations/pipelines/{name}.yml` — stages, agents, parallel, success |
| Memory | `brain-memory-kb` (`mode: memory`) — task state, dead letter, cross-session |
| CTO | Classification / agent selection / pipeline advice — override OK with reason |
| Critic | [`cro-loop`](../../skills/cro-loop/SKILL.md) before execution of phased plans |
