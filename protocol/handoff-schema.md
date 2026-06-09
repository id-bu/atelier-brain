# Handoff Schemas

Five handoff types. All YAML files committed to git. Filenames embed timestamp `YYYY-MM-DDTHHMMSSZ` (no colons — filesystem-safe).

## 1. Worker Brief

**From:** Orchestrator. **To:** Worker.
**Location:** `.atelier/missions/<id>/briefs/feature-<n>.yaml`

```yaml
worker_brief:
  mission_id: <string>
  mission_title: <string>                # required; never refer to mission by ID alone
  feature_id: <string>
  feature_title: <string>                # required; ≤8 words
  feature_description: <string>          # required; one sentence
  milestone_id: <string|null>
  milestone_title: <string|null>         # required if milestone_id is non-null
  milestone_description: <string|null>   # required if milestone_id is non-null
  rescope_iteration: <int, 0..3>         # 0 for first attempt; 1+ if rescoped
  target_interface: |
    <module interface signature + docstring + example calls>
  assigned_assertions:
    - id: <assertion-id from validation_contract.md>
      text: <assertion text>
  procedural_constraints:
    - <skill | command | convention from AGENTS.md>
  files_allowed_to_touch:
    - <path>
  exit_checks:
    - <shell command Worker must run before handoff>
  ubiquitous_language_in_scope:
    - term: <term>
      definition: <definition>
  design_reference:                      # present only when design_track: on; see lifecycle/design.md
    surface_map: <relative path to .atelier/design/system/>
    screen_design: <relative path to .atelier/design/screens/<milestone-id>.html | null>
    tokens_in_scope: <relative path | inline ref>
    required_states: [<empty|loading|error|success|...>]
  rescope_context: <text|null>           # populated only if rescope_iteration > 0
```

## 2. Worker Handoff

**From:** Worker. **To:** Orchestrator.
**Location:** `.atelier/missions/<id>/handoffs/worker-<feature-id>-<timestamp>.yaml`

```yaml
worker_handoff:
  mission_id: <string>
  feature_id: <string>
  rescope_iteration: <int>
  status: <success|partial|blocked>
  implemented:
    - <one-line description>
  files_touched:
    - <path>
  unit_tests_added:
    - <path>::<test_name>
  exit_check_results:
    - command: <command>
      exit_code: <int>
      stdout_summary: <one line>
  unresolved:
    - <issue text>
  assumptions_made:
    - <assumption text>
  scope_expansion_needed: <text|null>   # populated only if status=blocked for scope
  next_agent_needs_to_know:
    - <note>
  authored_at: <iso8601-utc>
```

## 3. Validator Result (all five share this shell)

**From:** any Validator seat. **To:** Orchestrator.
**Location:** `.atelier/missions/<id>/validate/<seat>-<timestamp>.yaml`

```yaml
validator_result:
  mission_id: <string>
  seat: <scrutiny|contract|user-testing|regression|retrospective>
  vendor: <claude|codex|other>
  status: <pass|fail>
  ran_at: <iso8601-utc>
  details: <object — seat-specific; see seats/validators/<seat>.md>
  artifact_paths:
    - <path>   # logs, screenshots, transcripts, raw test output
```

`details` shapes are seat-specific:
- `scrutiny` → `scrutiny_result`
- `contract` → `contract_result`
- `user-testing` → `user_testing_result`
- `regression` → `regression_result`
- `retrospective` → see schema #4 below (the candidate deltas) plus auto-applied STATE.md updates

## 4. Retrospective Candidate Deltas

**From:** Retrospective Validator. **To:** Human (review queue).
**Location:** `.atelier/retrospectives/<mission-id>/deltas.yaml`

```yaml
candidate_deltas:
  mission_id: <string>
  generated_at: <iso8601-utc>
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
  reviewed: <bool>           # human flips to true after review
  reviewed_at: <iso8601-utc|null>
  decisions:                 # populated by human during review
    - delta_index: <int>
      decision: <accept|reject|defer>
      note: <text|null>
```

## 5. Mission Close

**From:** Orchestrator. **To:** project log.
**Location:** appended to `STATE.md` "Recent Handoffs" plus a tagged git commit `[mission/<id>/close]`.

```yaml
mission_close:
  mission_id: <string>
  features_completed: [<feature-id>]
  validators_all_passed: true
  retrospective_deltas_queued_at: <relative path>
  state_md_updated_at: <iso8601-utc>
  total_rescope_cycles: <int, 0..3>
  duration: <iso8601-duration>     # e.g. PT2H17M
```

## Conventions

- All timestamps ISO 8601 UTC with `Z` suffix.
- Paths relative to project root.
- `null` for empty/absent values, never empty string or missing key.
- Filename timestamps use `YYYY-MM-DDTHHMMSSZ` (no colons).
- All handoff files are committed to git at the phase boundary that produced them.
- **Naming hygiene:** every reference to a mission, milestone, or feature MUST include the entity's human-readable title alongside its ID. Worker Briefs require `*_title` fields; Worker Handoffs and Validator Results should reference parent entities by `<id> "<title>"` form in prose fields. The Scrutiny Validator fails any handoff that references entities by ID alone.
