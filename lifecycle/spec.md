# Spec Phase

## Purpose

What happens after Triage → Full. Produces every design artifact a Worker can implement against.

## Owned by

**Orchestrator seat.** Spec is entirely Orchestrator-driven; no Worker or Validator runs in this phase.

## Sequence

1. **Grill Me** — ≥3 rounds, ~12 questions minimum. Probe the Design Tree across:
   - **State management** — persistence, transitions, source of truth
   - **Failure modes & self-healing** — how does the system recover?
   - **Edge cases** — non-happy paths threatening integrity
   - **Dependency resolution** — which decisions block others?
   - **Interface boundaries** — where does one module end?
   - **Data flow** — how does information traverse modules?
   - **Evolution direction** — how is this likely to grow or change after v1 (new source, deeper data, more rules, a swapped backend, a module split to its own process)? Does the current module cut keep each of those changes local? (feeds the evolvability stress-test, step 3a — see `lifecycle/architecture.md`)

   Extend to 40+ questions if the Design Tree is dense. Do not exit Grill Me until shared understanding is reached.

   **If `design_track: on`** (see `lifecycle/design.md`), also probe the **Surface Tree** — the product-design lens: screens & navigation (information architecture), key user journeys, every state (empty / loading / error / success), interaction & affordances, the visual token set (type, color, spacing, density), responsive breakpoints, accessibility, and microcopy.

2. **Ubiquitous Language** — author `<project>/.atelier/ubiquitous_language.md`. A markdown table:

   | Term | Definition | Code Representation |
   |---|---|---|
   | ... | ... | ... |

3. **Module Map (Deep Modules)** — author the "Abstraction Layers" section of `STATE.md`. Each module:
   - Stable public interface (simple, narrow)
   - Hidden internal complexity (encapsulation strategy — the "gray box")
   - Why the rest of the system is forbidden from knowing the internals
   - **Evolution axis** — the direction(s) this module is expected to change in, and the one-line reason the seam is drawn so that change stays *inside* it (see `lifecycle/architecture.md`)

3a. **Evolvability stress-test** — before accepting the Module Map, list the 3–5 most likely post-v1 changes (from Grill Me's evolution-direction probe) and trace each against the map: is it a one-module edit, or does it ripple across seams? A local change confirms the cut; a rippling change is the signal to **re-cut the seams now, while it's free**, then re-trace. The map is validated against the futures it must absorb — the architecture's fitness function — not just against today's v1. This shapes the *seams*, never the *scope of v1* (you do not build v2). Record the surviving trace beside the Module Map. See `lifecycle/architecture.md`.

3b. **Milestone Breakdown (mission-001 and onward)** — for any mission expected to span ≥3 features, author a milestone breakdown. Each milestone has:
   - `id` — kebab-case, e.g. `m01-data-ingest`
   - `title` — ≤8 words, human-readable, e.g. *"Data ingest pipeline"*
   - `description` — one sentence stating the epic-level outcome
   - Initial `feature_ids` — features assigned to the milestone (may grow as the mission progresses)

   Small missions (≤2 features) may skip milestones — features go directly under the mission. Milestones are an organizational layer; they do not change the validator pipeline cadence (validators still run per feature; Regression + Retrospective at mission close).

   **Every feature MUST have `id`, `title`, and `description`** regardless of whether milestones are used. ID-only references are a Scrutiny Validator failure.

3c. **Surface Map (`design_track: on` only)** — the project's design *language*, the UI counterpart to the Module Map. Drive a typed studio round-trip (see `lifecycle/design.md`): brief the studio → receive a self-contained UI artifact → commit it to `<project>/.atelier/design/system/` with a `surface_map.md` (tokens, core components, layout primitives, representative screen). Record it as a layer in `STATE.md` → Abstraction Layers. Established **once** and reused by every mission; per-screen high-fidelity is decided later, per milestone, at the `milestone-plan` gate.

4. **Validation Contract** — author `<project>/.atelier/validation_contract.md`. End-to-end assertions in three categories (a fourth when `design_track: on`):
   - [ ] **Independent verification of intent** (e.g., "Calling `X(args)` with valid input returns Y")
   - [ ] **Scrutiny-style behavioral assertions** (e.g., "All public functions have type signatures")
   - [ ] **User-Testing-style behavioral assertions** (e.g., "User can complete signup in <3 clicks")
   - [ ] **Design-fidelity assertions** (`design_track: on`; e.g., "Renders with the Surface Map token set", "Empty / loading / error states implemented", "Matches the committed screen design for this milestone")

5. **AGENTS.md** — author `<project>/AGENTS.md`. Locks at birth:
   - **Vendor per seat** (frozen — no mid-mission override). Example:
     ```yaml
     seats:
       orchestrator: { vendor: claude, model: opus }
       worker: { vendor: claude, model: sonnet }
       validators:
         scrutiny: { vendor: codex }
         contract: { vendor: codex }
         user_testing: { vendor: claude }  # Computer Use
         regression: { vendor: codex }
         retrospective: { vendor: claude }
     ```
   - Project conventions (linters, formatters, file layout)
   - Skills (commands & tools the Worker may use)
   - Build / test / lint commands

6. **STATE.md** — author `<project>/STATE.md` from the `_base` template with these sections filled:
   - Vision — stable
   - Abstraction Layers — from step 3
   - Self-Sustaining Criteria — Definition of Done
   - Current State — initialized
   - What's Next — first 1-3 missions
   - Recent Handoffs — empty
   - Cold-Start Protocol — from template

7. **Framework Snapshot** — copy AtelierBrain (from `~/.atelier-brain/` or fetched) into `<project>/.atelier/framework-snapshot/`. Pin the commit SHA in `<project>/.atelier/version`.

8. **First Mission Seed** — create `<project>/.atelier/missions/001/{spec.md, state.yaml}`. Produce the first Worker Brief.

## Exit criteria

- All 8 artifacts produced and committed (plus the Surface Map when `design_track: on`) — one per-phase commit
- Module Map carries an Evolution axis per module and passes the evolvability stress-test (step 3a)
- `state.yaml` for mission 001 advances to its first phase: `milestone-plan` when `design_track: on`, otherwise `implement`
