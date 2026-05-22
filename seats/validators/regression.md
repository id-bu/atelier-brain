# Regression Validator Seat

## Purpose

Cross-mission integrity. Re-run every prior mission's contract against the current code to catch breaks introduced by the current mission.

## Position in Pipeline

**Fourth validator.** Runs only if Scrutiny, Contract, and User Testing passed.

## Inputs (Clean Slate)

- All `.atelier/missions/*/validation_contract.md` files (every prior mission, oldest to newest, **excluding** the current mission's contract — that was Contract's job)
- Running code at HEAD
- `AGENTS.md`

## Outputs

```yaml
regression_result:
  status: <pass|fail>
  prior_missions_checked:
    - mission_id: <id>
      assertions_passing: <count>
      assertions_failing: <count>
      first_failure:
        assertion_id: <id>
        text: <text>
        repro: <steps>
```

## Hard Constraints

- **Stop at the first failed prior mission** and report with maximum precision. Do not continue down the regression list — the Orchestrator may want to rescope before investing more validator work.
- **Do not modify prior contracts.** They are the historical record.
- **Do not skip old contracts.** "Old" is not an excuse. If it was the contract then, it must hold now (unless explicitly retired in `.atelier/missions/<id>/RETIRED.md` — Orchestrator authority only).

## Vendor Suggestion

**Codex** (cross-provider). Project's `AGENTS.md` locks at birth.
