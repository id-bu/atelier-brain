# Validate Phase

## Purpose

Run the validator pipeline against the Worker's output. **Strict order, fail-fast.**

## Pipeline order

1. **Scrutiny** — static gate
2. **Contract** — acceptance gate (only if Scrutiny passed)
3. **User Testing** — behavioral E2E (only if Contract passed)
4. **Regression** — cross-mission integrity (only if User Testing passed)
5. **Retrospective** — feedback loop (only if Regression passed → mission succeeds)

## Failure handling

On the first failure in stages 1–4:

- Halt the pipeline. Subsequent validators do **not** run.
- Capture the failing validator's result in `.atelier/missions/<id>/validate/<seat>-<timestamp>.yaml`.
- Increment `rescope_cycles` in `state.yaml`.
- Transition phase to `rescope`.

If Retrospective completes, the mission is considered successful and transitions to `complete` after deltas are committed (STATE.md) or queued (candidates file).

## Vendor selection

Vendors are declared in `<project>/AGENTS.md` at birth. Each validator reads its vendor from `AGENTS.md` → `seats.validators.<seat>.vendor`. **No mid-mission override.**

## State.yaml after Validate

```yaml
validate:
  results:
    - seat: scrutiny
      vendor: codex
      status: pass
      artifact: .atelier/missions/<id>/validate/scrutiny-2026-05-22T14:30:00.yaml
    - seat: contract
      vendor: codex
      status: fail
      artifact: .atelier/missions/<id>/validate/contract-2026-05-22T14:42:00.yaml
  halted_at: contract
  next_phase: rescope
```

If all five validators passed:

```yaml
validate:
  results: [<all 5 with status: pass>]
  halted_at: null
  next_phase: complete
```
