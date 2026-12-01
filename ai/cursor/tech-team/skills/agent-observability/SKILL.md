---
name: agent-observability
description: Track agent decisions, metrics, token costs, and generate reports. Use when logging task execution, tracking agent performance, or generating observability reports.
version: 1
input_schema:
  required:
    - name: operation
      type: string
      description: log_metric | log_decision | generate_report | query_metrics (also log_subagent_audit, log_brain_event)
  optional:
    - name: task_id
      type: string
    - name: metric_data
      type: object
    - name: decision_data
      type: object
    - name: report_type
      type: string
      description: session | weekly | agent_performance
    - name: query_filter
      type: object
output_schema:
  required:
    - name: status
      type: string
      description: success | error
  optional:
    - name: report
      type: object
    - name: metrics
      type: object[]
    - name: entry_path
      type: string
---

# Agent Observability (thin)

Keep ops API here. **Schemas / enums / capture tables live in templates + config** — do not re-inline.

| Artifact | Path |
|----------|------|
| Metric (+ swarm audit, index, feedback_loop) | `templates/agent-observability-metric.yml.tmpl` |
| Decision + examples | `templates/agent-observability-decision.yml.tmpl` |
| Types, fields, namespaces, capture_points | `configurations/agent-observability.yml` |
| Gates mirror | `configurations/verification-gates.yml` → `swarm_orchestration.*` |

## Ops

| Op | Emit when |
|----|-----------|
| `log_metric` | Stage/pipeline outcomes; coordinator-turn metrics; feedback-loop counters |
| `log_decision` | Routing / strategy / escalation / override / orchestration-extended types |
| `log_subagent_audit` | Every Task lifecycle + protocol degrade (fail-closed: `cto`, `tech-lead`, `code-reviewer`) |
| `log_brain_event` | kb_query / kb_promote / kb_demote / session_flag / stale_trap |
| `generate_report` | On-demand session / weekly / agent_performance |
| `query_metrics` | Filter/aggregate (`query_operations` in config) |

Capture table: config → `capture_points`.

## Required fields

**Do not inline lists here.** Load from config + templates:

| Kind | Config key | Template |
|------|------------|----------|
| Metric | `metric_fields.required` | `templates/agent-observability-metric.yml.tmpl` |
| Decision | `decision_fields.required` (+ `alternatives_considered` for orchestration-extended) | `templates/agent-observability-decision.yml.tmpl` |
| Subagent audit | `subagent_audit.required_fields` | metric tmpl swarm sections |
| Brain event | `brain_audit.required_fields` | — |

Source: `configurations/agent-observability.yml`. Align with `verification-gates.yml` → `swarm_orchestration.*`.

## Namespaces (brain-memory-kb pointer)

Backend: `brain-memory-kb` (`mode: memory` — `write` / `read` / `list`). Paths in config `namespaces`:

- Session: `session.current/` → `metric.{task_id}`, `decision.{task_id}.{decision_id}`
- Promoted: `~/ai-brain/projects/{name}/metrics/` (+ `_index.md`)
- Orchestration: `~/ai-brain/org/global/orchestration/` (dispatch-audit, subagent JSONL, floor files)
- Brain audit: `~/ai-brain/projects/<slug>/.meta/brain-audit-log.jsonl` (org-global fallback)

Promote on pipeline complete / report / session end.

## Execution

1. `log_metric` → validate metric tmpl → write `category: metric`
2. `log_decision` → validate decision tmpl → append `decision_trail`
3. `generate_report` → query session or promoted; cite hook telemetry by ref only (`~/.cursor/logs/telemetry/events.jsonl`)
4. `query_metrics` → `query_filter` → metrics/aggregates

Integrations (`task-orchestration`, `pipeline-executor`, `closed-loop-execution`): config `integrations`.
