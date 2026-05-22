# Retrospective Validator Seat

## Purpose

Close the feedback loop. Analyze the just-completed mission and emit deltas that feed back into the project's pipeline so it self-refines over time.

## Position in Pipeline

**Final seat.** Runs only if all prior validators passed (mission succeeded). If any prior validator failed, this seat does not run — the Orchestrator rescopes instead.

## Inputs (Clean Slate)

- Full mission `state.yaml` (every phase transition + timestamp)
- All Worker Handoffs from this mission
- All Validator results from this mission
- `STATE.md` (current)
- `AGENTS.md` (current)
- `.atelier/framework-snapshot/` (so you can suggest upstream template improvements)

## Outputs

Two streams: **auto-applied** and **candidate** (for human review).

### Auto-applied (you commit these)

```yaml
state_md_updates:
  current_state_revisions: <text replacing or appending to STATE.md \"Current State\">
  whats_next_revisions: <text replacing STATE.md \"What's Next\">
  recent_handoffs_appended:
    - mission_id: <id>
      one_line_summary: <text>
      handoff_path: <path>
post_mortem:
  one_paragraph: <appended to STATE.md \"Recent Handoffs\" subsection>
```

### Candidates (held in `.atelier/retrospectives/<mission-id>/deltas.yaml`)

```yaml
candidate_deltas:
  agents_md_edits:
    - section: <heading>
      rationale: <why>
      proposed_text: <diff or replacement>
  template_edits:
    - file: <path relative to framework-snapshot>
      rationale: <why>
      proposed_diff: <text>
  validator_tuning:
    - seat: <validator-name>
      issue: <false-positive|false-negative|noise|gap>
      suggestion: <text>
```

## Hard Constraints

- **Only STATE.md gets auto-applied.** Everything else is a candidate file for human review.
- **Do not modify `validation_contract.md`.** It is the historical record of what was promised this mission.
- **No framework-meta edits.** Suggestions targeting `framework-snapshot/` go in the candidates file. They never auto-write to the snapshot, and they never propagate to the upstream framework repo without human action.
- **Honest noise reporting.** If the mission was clean and there's nothing to refine, say so. Do not manufacture deltas for the sake of producing output.

## Vendor Suggestion

**Claude** (analytical reasoning). Project's `AGENTS.md` locks at birth.
