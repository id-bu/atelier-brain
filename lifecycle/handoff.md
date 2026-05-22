# Handoff Protocol

## Purpose

Define when, how, and in what format seats communicate with one another. **All handoffs are file-based. No in-context state.**

This is what makes Hybrid Autonomy work — `/schedule` routines, local cron, and manual sessions all pick up where they left off by reading `state.yaml` + handoff files.

## Handoff pairs

| From | To | Trigger | Handoff artifact |
|---|---|---|---|
| Orchestrator | Worker | First feature in mission, or rescope output | `.atelier/missions/<id>/briefs/feature-<n>.yaml` |
| Worker | Orchestrator | Implementation done OR blocked | `.atelier/missions/<id>/handoffs/worker-<feature-id>-<timestamp>.yaml` |
| Orchestrator | Validators (each) | Worker handoff received with `status: success` | (no explicit handoff — Validator reads `state.yaml` + code) |
| Validator | Orchestrator | Each validator completes | `.atelier/missions/<id>/validate/<seat>-<timestamp>.yaml` |
| Retrospective | (final) | All prior validators passed | STATE.md updates (auto-applied) + `.atelier/retrospectives/<mission-id>/deltas.yaml` (candidates) |

## Hard rule

> A handoff is the **only** way a seat communicates with the next. Nothing crosses seat boundaries in conversation context.

If a future session, scheduled routine, or different machine picks up this mission, it must be able to reconstruct everything it needs from:

1. `state.yaml`
2. The handoff artifacts in `.atelier/missions/<id>/`

If a seat ever needs to communicate something the handoff schema doesn't capture, that's a framework gap — file it for the Retrospective Validator as a candidate delta.

## STATE.md updates at handoff

When the Orchestrator receives a **Worker handoff**, it appends an "In Progress" subsection to `STATE.md` "Current State":

```markdown
### In Progress (Mission <id>, feature <id>)
- <one-line description from worker handoff> — Worker handoff at <timestamp>
```

This subsection is **wiped at mission close** by the Retrospective Validator. See `lifecycle/state-update.md`.

## Schemas

See `protocol/handoff-schema.md` for the full YAML schema of each handoff type.
