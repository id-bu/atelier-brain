# AtelierBrain — State Vector

> Every session reads this file first. If you're a fresh agent reading this, follow the **Cold-Start Protocol** at the bottom.

## Vision

A meta-framework that turns any new personal project into a disciplined, autonomous-capable development pipeline. Modeled on Factory.ai's Mission methodology, executable on Claude Max + OpenAI Plus subscriptions via Claude Code (CLI + Web) and Codex CLI. Birth-only: it kicks off projects and gets out of the way. Each spawned project owns its own state and evolves independently.

## Abstraction Layers

1. **Bootstrap** (`ORCHESTRATOR.md`) — entry prompt that turns any blank agent session into the AtelierBrain Orchestrator. Stable interface: read this one file, become the Orchestrator.
2. **Triage** (`lifecycle/triage.md`) — 2-stage Light/Full classifier with adversarial override.
3. **Seats** (`seats/`) — vendor-agnostic role specs: Orchestrator, Worker, 5 Validator archetypes. A Seat = model + prompt + tools + handoff contract.
4. **Lifecycle** (`lifecycle/`) — phase definitions (`spec`, `mission`, `validate`, `handoff`, the `architecture` track, and the optional `design` track) and the protocol that moves a mission between them.
5. **Protocol** (`protocol/`) — `state.yaml` schema and structured-handoff schema.
6. **Templates** (`templates/`) — per-project-type starter kits. Each template carries `AGENTS.md` + `STATE.md` skeletons + Module Map prompt.
7. **Skills** (`skills/`) — optional installable packages for Claude Code and Codex (power-user convenience; not required).

## Self-Sustaining Criteria (project-level Definition of Done)

AtelierBrain is "done" when:

- A blank Claude Code Web session can bootstrap into the Orchestrator and complete a Triage round in ≤10 turns.
- The same bootstrap prompt works in Claude Code CLI and Codex CLI without modification.
- The **Light Path** completes a real throwaway task with zero mission overhead.
- The **Full Mission Path** runs end-to-end on one real pet project: spec → worker → all 5 validators → retrospective → STATE.md updated.
- The **Retrospective Validator** emits at least one concrete delta back to framework templates after a real mission.
- Nothing in the framework requires the paid Anthropic or OpenAI API.

## Current State

**Phase 1 — Foundational artifacts: COMPLETE and PUSHED to `github.com/id-bu/atelier-brain` (public, branch `main`).**

**Phase 1.1 — Naming hygiene + milestones added on top:**
- Added milestone layer to mission state (organizational; mission → milestone → feature)
- Added required `title` + `description` to every mission, milestone, feature
- Added hard naming-hygiene rule enforced by Scrutiny Validator (ID-only references = error)
- Updated Worker Brief schema with mission_title, feature_title, feature_description, milestone_title fields
- Reason: prevent the "what is M3?" failure mode where agents reference entities by opaque code

**Phase 1.2 — Optional design track added (branch `design-phase`):**
- Triage surface check → `design_track: on|off` (orthogonal to Light/Full)
- Grill Me gains the **Surface Tree** (product-design lens) when `design_track: on`
- Spec establishes the **Surface Map** once — the UI design language, committed frozen at `.atelier/design/system/` via a typed handoff to an external design studio (claude.ai artifact)
- New `milestone-plan` phase: a per-milestone, **human-decided** design-fidelity gate (Surface Map | self-author | studio high-fi); Orchestrator advises, never auto-selects
- Worker Brief gains `design_reference`; validation contract gains a 4th category (Design fidelity); User Testing validator gains a design-conformance concern (Design Review seat #6 deferred)
- New `lifecycle/design.md` (the whole track) + `surface_map.md` template; schemas + AGENTS.md template updated
- Design is authored in planning, verified in validation, never produced during `implement`; backend/CLI/library projects skip it entirely

**Phase 1.3 — Architecture track added (design for the evolve direction):**
- New `lifecycle/architecture.md` (the whole track) — every Full Mission, no gate
- Module Map (`lifecycle/spec.md` step 3) gains a per-module **Evolution axis** (4th field beside interface / hidden-complexity / why-forbidden)
- New Spec step 3a: the **evolvability stress-test** — trace the 3–5 likely post-v1 changes against the map; re-cut any seam a change would ripple across, before building
- `lifecycle/mission.md` gains two rules: **build to the seam, not past it** + **seam-first ordering** (freeze a shared seam before dependents build)
- Scrutiny Validator gains a **seam-integrity** check (crossing a seam is a finding even when the code works) — new finding category
- ORCHESTRATOR strategic constraint + Orchestrator seat birth-step updated; STATE.md template records the Evolution axis; README lineage adds Ford/Parsons/Kua
- Source: promoted from the **CX Signals (FOR-582)** dogfood, where per-module evolution notes, two frozen seams, and seam-first mission ordering (M001 froze schema+interfaces; engine/portal/UI never touched each other) were proven in practice

✅ Repo skeleton initialized at `~/Projects/personal/atelier-brain/`
✅ `ORCHESTRATOR.md` — bootstrap entry prompt
✅ `README.md` — what it is, how to bootstrap from any surface, hybrid autonomy docs
✅ `STATE.md` — this file (dogfooding the primitive)
✅ `seats/orchestrator.md` — full Orchestrator seat with Birth + Mission modes
✅ `seats/worker.md` — clean-slate, contract-bound implementer; test policy tradeoff documented
✅ `seats/validators/{scrutiny,contract,user-testing,regression,retrospective}.md` — 5 archetypes
✅ `lifecycle/{triage,spec,mission,validate,handoff,state-update}.md` — 6 phase specs
✅ `protocol/{state-schema,handoff-schema}.md` — YAML schemas for state and handoffs
✅ `templates/_base/` — AGENTS.md, STATE.md, gitignore, .atelier/{ubiquitous_language, validation_contract, version} templates
✅ `templates/script/` — light archetype README with substitution defaults
✅ **Initial commit + push to `github.com/id-bu/atelier-brain`** (public, branch `main`)
✅ `lifecycle/design.md` + design-track wiring (Phase 1.2, branch `design-phase`)
✅ `lifecycle/architecture.md` + architecture-track wiring (Phase 1.3)
✅ **First dogfood** — CX Signals (FOR-582) run as an AtelierBrain project (missions 001–005); first framework delta promoted from it = the architecture track

**Not yet started:** Phase 2 (skill packages for CC/Codex), Phase 3 (autonomous `/schedule` routine). More CX Signals retro deltas still queued for folding in.

## What's Next

1. **Commit + push the architecture track (Phase 1.3) to `main`** so it's live for bootstrap-by-URL.
2. **Fold remaining CX Signals dogfood deltas** — the architecture track was the first promotion; more candidates are queued in that project's `.atelier/retro-candidates.md`. Triage each into a framework edit or drop it.
3. **Phase 2** — write `skills/atelier-cc/` and `skills/atelier-codex/` installable packages so power users can `claude /atelier-init` instead of pasting the bootstrap prompt.
4. **Phase 3** — write a sample `/schedule` routine for autonomous mission advancement; document the local-cron alternative.

## Recent Handoffs

_(none yet — no missions have run on AtelierBrain itself)_

## Cold-Start Protocol

If you are a fresh Claude Code or Codex session opened against this repo:

1. Read this file (you're doing it).
2. Read `ORCHESTRATOR.md` if you're being asked to act as the Orchestrator.
3. Read `README.md` for the user-facing overview.
4. Check `git log -5 --oneline` to see the last few commits — that tells you what was most recently in flight.
5. Look at the **What's Next** list above. The top item is the next concrete action.

Do not skim. Do not begin coding before reading. This file is the truth.
