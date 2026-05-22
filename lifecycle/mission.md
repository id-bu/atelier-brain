# Mission Phase State Machine

## Phases

```
spec ──▶ implement ──▶ validate ──▶ retrospective ──▶ complete
                          │
                          ▼ (fail)
                       rescope ──▶ implement   (if rescope_cycles < 3)
                          │
                          ▼ (rescope_cycles == 3)
                       escalated  ──▶ human intervention required
```

## Phases & owners

| Phase | Owner |
|---|---|
| `spec` | Orchestrator |
| `implement` | Worker |
| `validate` | Validators (in strict pipeline order) |
| `rescope` | Orchestrator |
| `retrospective` | Retrospective Validator |
| `complete` | Orchestrator (mission close) |
| `escalated` | Human |

## Rescope cycle bound

**Maximum 3 rescope cycles per mission.** On the 4th failure, the Orchestrator transitions phase to `escalated`. `state.yaml` records the escalation. STATE.md "Current State" reflects "Mission <id> escalated — awaiting human."

This isn't a hard ceiling on the Orchestrator's adversarial role — it's a circuit breaker preventing infinite rescope spinning.

## Per-phase commits

Every phase transition produces a git commit:

```
git commit -m "[mission/<id>] <from-phase> → <to-phase>: <one-line summary>"
```

The final phase (`complete`) produces a **mission-close commit** containing the Mission Close handoff and STATE.md update.

## State.yaml at the heart

`state.yaml` is the single source of truth between phase wake-ups. Whether the next phase runs via `/schedule` routine, local cron, or manual session — it reads `state.yaml` and proceeds.

See `protocol/state-schema.md` for the schema.
