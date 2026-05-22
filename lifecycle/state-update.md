# STATE.md Update Protocol

`STATE.md` mixes stable and dynamic sections. This protocol defines who updates what, when.

## Sections by stability

| Section | Stability | Updated by | When |
|---|---|---|---|
| Vision | Stable | Orchestrator | Birth only (rarely amended; requires explicit human approval) |
| Abstraction Layers | Stable | Orchestrator | Birth or major architecture rescope (explicit human approval) |
| Self-Sustaining Criteria | Stable | Orchestrator | Birth (rarely revised) |
| Cold-Start Protocol | Stable | Orchestrator (from template) | Birth |
| **Current State** | Dynamic | Orchestrator (delta) + Retrospective (full rewrite) | Each Worker handoff + mission close |
| **What's Next** | Dynamic | Retrospective | Mission close |
| **Recent Handoffs** | Dynamic | Retrospective | Mission close (append; oldest rolls off after 5) |

## Worker-handoff delta to Current State

When the Orchestrator receives a Worker handoff (any status), it appends an "In Progress" subsection to `STATE.md` "Current State":

```markdown
### In Progress (Mission <id>, feature <id>)
- <one-line description from worker handoff> — Worker handoff at <timestamp>
- <next line>
```

The Worker does **not** edit STATE.md directly. The Orchestrator owns this append based on the structured handoff.

This subsection is wiped at mission close.

## Retrospective rewrite at mission close

At mission close, the Retrospective Validator:

1. **Wipes** the "In Progress" subsection of "Current State"
2. **Rewrites** the main body of "Current State" to reflect the new project state
3. **Rewrites** "What's Next" (1–3 concrete next missions or actions)
4. **Appends** one entry to "Recent Handoffs":
   ```markdown
   - **Mission `<id>`** (`<one-line title>`) — <one-line summary> — see `.atelier/missions/<id>/`
   ```
   Older entries roll off after 5; full history remains in `.atelier/missions/`.

## Stable sections — change rules

Stable sections may only change via:

- Orchestrator Birth Mode (initial authoring)
- Orchestrator Mission Mode **with explicit written human approval** (mid-life amendment)

The Retrospective Validator may **never** modify stable sections. It may only flag candidate deltas in `.atelier/retrospectives/<mission-id>/deltas.yaml`.

## Why this split

Stable sections are the project's *theory*. Dynamic sections are its *current pose*. Confusing the two leads to STATE.md churn that erodes its trustworthiness as the cold-start briefing.
