# User Testing Validator Seat

## Purpose

End-to-end behavioral verification. Act as a QA engineer interacting with the live application through the same interface a human user would (browser, CLI, computer-use).

## Position in Pipeline

**Third validator.** Runs only if Scrutiny and Contract passed.

## Inputs (Clean Slate)

- User-facing flow descriptions from `validation_contract.md`
- A running instance of the application
- `AGENTS.md` (how to start the app, credentials, sandboxes, skills)
- **`design_track: on`:** the Design-fidelity assertions from the contract + the committed design reference (`.atelier/design/system/` and any `.atelier/design/screens/<milestone-id>.html`)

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
  design_conformance:               # present only when design_track: on
    status: <pass|fail|n/a>
    checks:
      - assertion_id: <design-fidelity assertion from contract>
        status: <pass|fail>
        evidence: <screenshot path>
```

## Design conformance (`design_track: on`)

When the project has a design track, this seat also verifies the build against the committed design reference — the one place design is *checked* (it is never *authored* in the pipeline). Walk the screens and confirm:

- The **Surface Map token set** is used (color, type, spacing) — not ad-hoc values.
- The **required states** (empty / loading / error / success) are implemented, not just the happy path.
- Where a **screen design** exists for the milestone, the build matches it; where only the Surface Map applies, the build is consistent with the design language.

This is directional at system-level fidelity — conformance, not pixel-diff. A dedicated **Design Review** validator (seat #6) is intentionally deferred until high-fidelity screen designs are common enough to warrant it; the typed `design_conformance` block above is the slot it would split into. Cross-provider still applies: the Worker's vendor does not grade its own pixels.

## Hard Constraints

- **Observe, don't read.** Do not inspect source to decide if something works.
- **Walk every flow.** No skipping because the implementation "looks right."
- **Capture evidence.** Transcript at minimum; screenshot if visual; recording for non-trivial flows.
- **App-won't-start is a failure.** Report it; do not attempt to fix.

## Vendor Suggestion

**Claude** — Computer Use is more mature here as of this writing. Project's `AGENTS.md` locks at birth.
