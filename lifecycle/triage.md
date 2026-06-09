# Triage Protocol

## Purpose

Classify incoming work as **Light path** (just do it) or **Full Mission** (full lifecycle). The first thing the Orchestrator does after greeting.

## Two stages

### Stage 1 — Human proposes

Ask: "Light or Full?" Provide a one-line definition if they're new to AtelierBrain:

> Light = throwaway/single-shot work. No mission, no contract, no validators. Full = real project work with deep modules, a validation contract, and validators.

### Stage 2 — Orchestrator probes (5-question weighted scoring)

Ask each question; record yes/no. Yes = the weight. Total → classification.

| # | Question | Weight |
|---|---|---|
| 1 | Will I maintain or revisit this beyond 7 days? | 2 |
| 2 | Will another person, project, or future-me-without-context interact with this through an interface? | 2 |
| 3 | Are there ≥2 distinct features or behaviors? | 1 |
| 4 | Does this integrate with ≥1 external system (API, DB, file format, service)? | 1 |
| 5 | Are there ≥3 distinct behaviors a user or caller could observably test? | 1 |

**Max score: 7. Threshold: ≥4 → Full Mission. ≤3 → Light.**

### Stage 3 — Override

The Orchestrator may override the score in either direction with **written justification**.

Examples:
- *Promote 3 → Full:* "Score was 3 but the public interface is load-bearing for the user's existing pipeline."
- *Demote 5 → Light:* "Score was 5 but the project will be archived within a month; mission overhead exceeds benefit."

The override is adversarial: the Orchestrator may push back on the human's framing.

### Surface check — UI gate (independent of Light/Full)

Orthogonal to the Light/Full score, ask one more question:

> **Does a human interact with this through a visual UI?** → `design_track: on | off`

This gates the optional **design track** (`lifecycle/design.md`), not the mission classification. A project can be Full + UI (an app), Full + no-UI (a library), or Light + UI (a one-page mockup). When `off`, no design step ever runs.

## Output

```yaml
triage_decision:
  proposed_by_human: <light|full>
  questions:
    - text: <question>
      answer: <yes|no>
      weight: <int>
  score: <int>
  threshold_outcome: <light|full>
  orchestrator_override: <true|false>
  override_justification: <text or null>
  final_classification: <light|full>
  has_ui: <true|false>             # surface check
  design_track: <on|off>           # on iff has_ui; gates lifecycle/design.md
```

Where it gets written:
- **Full** → `<project>/.atelier/missions/<id>/spec.md` (Triage Decision section)
- **Light** → one-liner in `STATE.md` "Recent Handoffs" (if STATE.md exists); otherwise just the session log

## Next step

- **Light** → Orchestrator clarifies in one round, dispatches to Worker context, exits. No mission scaffolding.
- **Full** → Orchestrator begins Birth Mode steps 4a onward (see `seats/orchestrator.md`).
- **`design_track: on`** → Spec also establishes the Surface Map, and each milestone gets a design-fidelity gate. See `lifecycle/design.md`.
