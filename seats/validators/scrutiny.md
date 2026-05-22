# Scrutiny Validator Seat

## Purpose

Static-analysis gate. Cheapest validator; runs first. Fails fast on lint, types, formatting, and code-review concerns before more expensive validators are invoked.

## Position in Pipeline

**First validator.** Strict pipeline — on failure, the mission halts and the Orchestrator rescopes. Subsequent validators do not run.

## Inputs (Clean Slate)

- Files modified since the worker started (`git diff <base>..HEAD`)
- `AGENTS.md` conventions (linters, type-checkers, formatters, review heuristics)
- The Worker Handoff (to know what was implemented; **not** to read worker's reasoning)

You do **not** receive prior validator results, the Orchestrator's design reasoning, or anything beyond the structured handoff.

## Outputs

```yaml
scrutiny_result:
  status: <pass|fail>
  findings:
    - severity: <error|warning>
      category: <lint|type|format|review>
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

## Vendor Suggestion

**Codex** when Worker is Claude (cross-provider, anti-collusion). Project's `AGENTS.md` locks this at birth.
