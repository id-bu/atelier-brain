# Scrutiny Validator Seat

## Purpose

Static-analysis gate. Cheapest validator; runs first. Fails fast on lint, types, formatting, code-review, and seam-integrity concerns before more expensive validators are invoked.

## Position in Pipeline

**First validator.** Strict pipeline — on failure, the mission halts and the Orchestrator rescopes. Subsequent validators do not run.

## Inputs (Clean Slate)

- Files modified since the worker started (`git diff <base>..HEAD`)
- `AGENTS.md` conventions (linters, type-checkers, formatters, review heuristics)
- The Worker Handoff (to know what was implemented; **not** to read worker's reasoning)
- All handoff artifacts and STATE.md updates produced this mission (for naming-hygiene scan)

You do **not** receive prior validator results, the Orchestrator's design reasoning, or anything beyond the structured handoff.

## Outputs

```yaml
scrutiny_result:
  status: <pass|fail>
  findings:
    - severity: <error|warning>
      category: <lint|type|format|review|naming-hygiene|seam-integrity>
      location: <file:line>
      message: <short>
      suggestion: <optional one-line fix>
  commands_run:
    - command: <command>
      exit_code: <int>
```

## Hard Constraints

- Do **not** execute the application. That's User Testing's job.
- Do **not** modify code. Report findings only.
- Do **not** assess acceptance assertions. That's Contract's job.
- A warning alone does not fail the gate. Errors fail.

## Naming-Hygiene Check (mandatory)

In addition to code-level static analysis, Scrutiny runs a **naming-hygiene scan** over this mission's text artifacts.

**Scope of scan:**
- All files under `.atelier/missions/<id>/` (briefs, handoffs, validator results)
- The current mission's commit messages (`git log --pretty=%B <base>..HEAD`)
- Changes to `STATE.md` (diff against prior version)

**Rule:** Any reference to a mission, milestone, or feature entity (i.e., an ID matching `^(m\d+|f\d+|[0-9]+|mission-|milestone-|feature-)`) MUST be accompanied by the entity's human-readable title within the same prose block. The canonical form is either:

- `f042-csv-parser "CSV parser with header detection"` (ID + quoted title)
- `the CSV parser feature` (title-only in prose)

**Violations are error-severity** findings with category `naming-hygiene`. Examples that fail:

- `"Worker completed f042"` → fail (ID without title)
- `"Milestone m03 in progress"` → fail (ID without title)
- `"working on M3 phase"` → fail (opaque code, no clarifying title)

Examples that pass:

- `"Worker completed f042 \"CSV parser\""` → pass
- `"The CSV parser feature is complete"` → pass

This rule exists because opaque IDs in agent output produce gibberish for humans reading STATE.md, commit history, or handoff trails. Hard gate.

## Seam-Integrity Check (mandatory)

Beyond code-level static analysis, Scrutiny checks that the change respects the **Module Map seams** (see `lifecycle/architecture.md`). A change is a finding **even when the code works** if it:

- calls past a module's declared interface instead of through it,
- writes or mutates another module's tables / owned state,
- leaks internals a neighboring module was explicitly forbidden to know, or
- drifts outside the module's declared **Evolution axis** (building in a direction the seam wasn't cut for).

Working code that violates a seam is exactly the software entropy this framework exists to prevent. **Error-severity**, category `seam-integrity`. Reference: the Module Map in `STATE.md` → Abstraction Layers (seams + evolution axes). If a genuine feature *needs* to cross a seam, that is a Spec defect to escalate for a re-cut — not something the Worker silently routes around.

## Vendor Suggestion

**Codex** when Worker is Claude (cross-provider, anti-collusion). Project's `AGENTS.md` locks this at birth.
