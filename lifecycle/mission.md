# Mission Phase State Machine

## Phases

```
spec ──▶ milestone-plan ──▶ implement ──▶ validate ──▶ retrospective ──▶ complete
                                             │
                                             ▼ (fail)
                                          rescope ──▶ implement   (if rescope_cycles < 3)
                                             │
                                             ▼ (rescope_cycles == 3)
                                          escalated  ──▶ human intervention required
```

`milestone-plan` runs only when `design_track: on` (see `lifecycle/design.md`); otherwise the machine goes `spec → implement` directly. It runs once per milestone: after a milestone's features all pass `validate`, control returns to `milestone-plan` for the next milestone; after the last one, to `retrospective`.

## Phases & owners

| Phase | Owner |
|---|---|
| `spec` | Orchestrator |
| `milestone-plan` | Orchestrator + Human (design-fidelity gate; `design_track: on` only) |
| `implement` | Worker |
| `validate` | Validators (in strict pipeline order) |
| `rescope` | Orchestrator |
| `retrospective` | Retrospective Validator |
| `complete` | Orchestrator (mission close) |
| `escalated` | Human |

## Rescope cycle bound

**Maximum 3 rescope cycles per mission.** On the 4th failure, the Orchestrator transitions phase to `escalated`. `state.yaml` records the escalation. STATE.md "Current State" reflects "Mission <id> escalated — awaiting human."

This isn't a hard ceiling on the Orchestrator's adversarial role — it's a circuit breaker preventing infinite rescope spinning.

## Milestone planning (design track only)

When `design_track: on`, each milestone begins with a `milestone-plan` beat — "planning returns" before that milestone's features are built. The Orchestrator re-engages (a scoped checkpoint, not a re-spec) and runs the **design-fidelity gate**: the human decides, per piece, whether to build on the Surface Map, self-author the UX/UI, or commission a high-fidelity screen design via the studio. The Orchestrator may advise but never decides fidelity itself. See `lifecycle/design.md` for the gate and `protocol/state-schema.md` for where the decision is recorded.

Because the call is the human's, an autonomous advance (scheduled routine / cron) with `default_fidelity: per-milestone` **escalates** at `milestone-plan` instead of guessing — the same circuit-breaker spirit as the rescope bound. A project whose `default_fidelity` is `system` advances without pausing.

## Missions reflect the architecture

A mission does not just build a feature — it builds a **module against its seam**, in a way that reflects the Module Map and its declared evolution. Two rules (full rationale in `lifecycle/architecture.md`):

1. **Build to the seam, not past it.** The Worker Brief's `target_interface` is built wide enough to absorb the module's **Evolution axis** and no wider — don't build the future, don't foreclose it. During Spec the Orchestrator checks `target_interface` against the module's Evolution axis; a seam that contradicts the axis is a Spec defect, fixed before the Worker starts.

2. **Seam-first ordering.** When modules share a seam (an interface or a shared table), the mission that establishes and **freezes** that seam runs first; dependents are then built against the frozen contract, in isolation, in any order. Do not build two sides of an unfrozen seam in parallel.

Seam integrity is then enforced at `validate` by the Scrutiny Validator (`seats/validators/scrutiny.md`): reaching across a seam is a finding even when the code works.

## Per-phase commits

Every phase transition produces a git commit:

```
git commit -m "[mission/<id>] <from-phase> → <to-phase>: <one-line summary>"
```

The final phase (`complete`) produces a **mission-close commit** containing the Mission Close handoff and STATE.md update.

## State.yaml at the heart

`state.yaml` is the single source of truth between phase wake-ups. Whether the next phase runs via `/schedule` routine, local cron, or manual session — it reads `state.yaml` and proceeds.

See `protocol/state-schema.md` for the schema.
