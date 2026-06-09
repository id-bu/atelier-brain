# state.yaml — Mission State Schema

Every mission has one `state.yaml` at `.atelier/missions/<id>/state.yaml`. It is the **single source of truth** for cross-session/cross-device mission resumption.

## Schema

```yaml
mission:
  id: <string, kebab-case, e.g. "001-hello-foundry">
  title: <string, ≤8 words, human-readable, e.g. "Hello-world Foundry mission">
  description: <string, one paragraph in plain English — what this mission accomplishes>
  created_at: <iso8601-utc>
  current_phase: <spec|milestone-plan|implement|validate|rescope|retrospective|complete|escalated>
  rescope_cycles: <int, 0..3>
  design_track: <on|off>                                 # from Triage has_ui; see lifecycle/design.md
  phase_history:
    - phase: <phase>
      entered_at: <iso8601-utc>
      exited_at: <iso8601-utc|null>
      outcome: <pass|fail|continue|escalated|null>
      notes: <string|null>

  spec:
    artifact: <relative path to spec.md>
    completed_at: <iso8601-utc|null>

  milestones:                                            # organizational grouping; optional for small missions
    - id: <string, kebab-case, e.g. "m01-data-ingest">
      title: <string, ≤8 words, human-readable, e.g. "Data ingest pipeline">
      description: <string, one sentence — the epic-level outcome>
      feature_ids: [<feature-id>, ...]
      status: <pending|in_progress|complete>
      design:                                            # present only when design_track: on; set at milestone-plan
        fidelity: <system|self-authored|high-fi>         # the human's call at the milestone-plan gate
        decided_by: <human|default>                      # "default" = AGENTS.md default_fidelity, no pause
        brief: <relative path to design brief | null>    # requirements passed to the studio (high-fi)
        reference: <relative path>                       # the Surface Map, an inline spec, or a screen design

  implement:
    current_feature_id: <string|null>
    features:
      - id: <string, kebab-case, e.g. "f001-parse-csv">
        title: <string, ≤8 words, e.g. "CSV parser with header detection">
        description: <string, one sentence — what gets built>
        milestone_id: <string|null>                      # references milestones[].id; null if mission has no milestones
        brief_path: <relative path>
        worker_handoff_path: <relative path|null>
        status: <pending|in_progress|success|partial|blocked>

  validate:
    results:
      - seat: <scrutiny|contract|user-testing|regression|retrospective>
        vendor: <claude|codex|other>
        status: <pass|fail|pending>
        artifact: <relative path|null>
        ran_at: <iso8601-utc|null>
    halted_at: <seat|null>
    next_phase: <rescope|complete|null>

  retrospective:
    state_md_updates_applied: <bool>
    candidate_deltas_path: <relative path|null>
    post_mortem_one_paragraph: <string|null>

  meta:
    framework_snapshot_sha: <string from .atelier/version>
    last_modified_at: <iso8601-utc>
    last_modified_by: <orchestrator|worker|validator-seat-name>
```

## Conventions

- All timestamps **ISO 8601 UTC with `Z` suffix** (e.g., `2026-05-22T14:30:00Z`).
- All paths are **relative to the project root**.
- Empty/absent values use `null`, not empty string, not missing key.
- The file is committed to git at every phase transition (one commit per transition).
- **Naming hygiene (enforced by Scrutiny Validator):** every mission, milestone, and feature has a human-readable `title` (≤8 words) and `description` (one sentence). IDs alone are insufficient — the Scrutiny Validator fails any handoff, STATE.md update, or commit message that references an entity by ID without its title.

## Resumability contract

Any agent (CC CLI, CC Web, Codex CLI, scheduled routine, local cron) MUST be able to:

1. Read this file
2. Read `STATE.md`
3. Read the handoff artifacts referenced by paths in this file
4. Resume the mission in the correct phase

without any in-context state from a prior session. If something is missing from the schema such that resumption requires conversation context, that's a framework gap — flag it as a candidate delta in the next Retrospective.
