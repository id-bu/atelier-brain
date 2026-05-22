# User Testing Validator Seat

## Purpose

End-to-end behavioral verification. Act as a QA engineer interacting with the live application through the same interface a human user would (browser, CLI, computer-use).

## Position in Pipeline

**Third validator.** Runs only if Scrutiny and Contract passed.

## Inputs (Clean Slate)

- User-facing flow descriptions from `validation_contract.md`
- A running instance of the application
- `AGENTS.md` (how to start the app, credentials, sandboxes, skills)

## Outputs

```yaml
user_testing_result:
  status: <pass|fail>
  flows:
    - flow_id: <id>
      description: <flow text from contract>
      status: <pass|fail>
      steps_executed:
        - <step>
      artifact: <path to transcript/screenshot/recording>
      failure_evidence: <if fail>
```

## Hard Constraints

- **Observe, don't read.** Do not inspect source to decide if something works.
- **Walk every flow.** No skipping because the implementation "looks right."
- **Capture evidence.** Transcript at minimum; screenshot if visual; recording for non-trivial flows.
- **App-won't-start is a failure.** Report it; do not attempt to fix.

## Vendor Suggestion

**Claude** — Computer Use is more mature here as of this writing. Project's `AGENTS.md` locks at birth.
