# Design Track (optional)

## Purpose

The optional track for projects with a **human-facing UI**. It does for the *surface* of a project what the Module Map does for its *internals*: gives the Worker something concrete to build against and the validators something to check against.

The rest of the framework — Grill Me's Design Tree, the Module Map, the validation contract — is backend-shaped (state, data flow, interfaces, behavior). None of it captures what a thing looks like or how it feels to use. This track fills that gap, and **only** that gap: it activates only when there is a UI, and is invisible to CLIs, libraries, services, and scripts.

## Activation — the `has_ui` gate

Gated at Triage (`lifecycle/triage.md`), orthogonally to Light/Full:

> **Surface check:** Does a human interact with this through a visual UI? → `design_track: on | off`

- `design_track: off` → none of the steps below run. Zero overhead.
- `design_track: on` → the Surface Tree (Grill Me), the Surface Map (Spec), the milestone design gate, and design-conformance checking all activate.

A project can be **Full + UI** (an app), **Full + no-UI** (a library), or even **Light + UI** (a one-page mockup). The design track is independent of the mission classification.

## The design studio (external "designer")

Design *authoring* is done by an external **design studio** — a claude.ai (or equivalent) artifact session that turns a written brief into a self-contained, runnable UI artifact. The studio is treated like a sister-framework feeding AtelierBrain: it is driven by a **typed handoff** (below), not ad-hoc copy-paste, and its output is **committed into the repo and frozen** — the pipeline never fetches it live (same rule as the framework snapshot).

> Studio tip: ask for a **single self-contained HTML/CSS artifact**, not a multi-file framework component. It commits cleanly and a static project can use it as-is; a Worker can port it without a build step.

There is **no Designer build-seat**. Design is settled in planning and *verified* in validation — never produced live during `implement` (that would be the drift the serial-worker rule exists to prevent). If standalone design exploration (not tied to a build) becomes a recurring need, the typed handoff below lets the studio be promoted to its own sister brain later with near-zero rework.

## Two artifacts, two fidelities

### 1. Surface Map — the system reference (authored once, at Spec)

The **Surface Map** is the project's design *language*, established once during Spec and reused by every mission — a stable layer alongside the Module Map in `STATE.md` → Abstraction Layers. Directional, not pixel-exact. It contains:

- **Design tokens** — color, type scale, spacing, radii, density (as CSS variables where possible, so every screen references the same set)
- **Core components** — button, input, table, card, modal, nav… the reusable vocabulary
- **Layout primitives** — page shells, grids, navigation pattern
- **A representative composed screen or two** — the language shown in action

Committed to `<project>/.atelier/design/system/` (the studio artifact + a `surface_map.md` describing it). See `templates/_base/.atelier/surface_map.md.template`.

### 2. Screen designs — high-fidelity, on demand (per milestone)

A **screen design** is a high-fidelity layout of one specific screen or flow, produced only when a milestone needs it (see the gate below). Committed to `<project>/.atelier/design/screens/<milestone-id>.html`.

## Fidelity is a per-milestone human decision — never a hard rule

There is **no rule** that decides fidelity automatically. The Orchestrator may *advise*, but the **human decides**, fresh, at each milestone — with a project-level default to fall back on.

### Project default (locked in AGENTS.md)

```yaml
design:
  track: on                        # from Triage has_ui
  default_fidelity: per-milestone  # system | per-milestone | always-high-fi
```

- `system` — milestones build from the Surface Map by default; autonomous runs proceed without pausing.
- `per-milestone` — the gate pauses at each milestone and escalates to the human for the call.
- `always-high-fi` — every UI milestone triggers a studio round-trip (still pauses to collect the human's requirements).

### The milestone design gate

At each milestone's `milestone-plan` beat (see `lifecycle/mission.md`), "planning returns" and the human picks — per piece:

| Choice | What happens | `design_reference` becomes |
|---|---|---|
| **Build on the Surface Map** | Worker composes from tokens + components; no new design input | the Surface Map |
| **Self-author the UX/UI** | Human hand-specs this piece inline (text, sketch, notes) | the human's inline spec, committed |
| **High-fidelity via studio** | Human supplies requirements → typed studio round-trip → committed screen design | `.atelier/design/screens/<milestone-id>.html` |

The choice and its artifacts are recorded in the milestone's `state.yaml` `design:` block (see `protocol/state-schema.md`). Because it's a human decision, an autonomous run with `default_fidelity: per-milestone` **escalates** at the gate rather than guessing — the same circuit-breaker spirit as the rescope bound.

Standard compositions (a table, a form, a detail page) usually need no high-fi; load-bearing UX (a bespoke interaction, a custom visualization, a screen whose information architecture *is* the value) usually does. But that is **guidance for the human's call** — not an automated gate.

## Typed studio handoff

Like the DiscoveryBrain → AtelierBrain handoff, the studio boundary is typed so neither side re-interrogates the human.

### Outbound — AtelierBrain → studio (the design brief)

```yaml
handoff: atelier -> studio
kind: surface-map | screen-design
project: <project name>
scope: <"whole-app design language" | milestone id + title>
intent: <one paragraph — what this screen/system is for>
screens:                          # for screen-design: the screen(s) in scope
  - name: <screen name>
    purpose: <one line>
    states: [empty, loading, error, populated, ...]   # required states to draw
    key_elements: [<element>, ...]
flows: [<user journey this must support>, ...]
tokens_ref: <path to Surface Map tokens, or "establish new" for the first brief>
constraints: [<brand / visual / accessibility constraint>, ...]
deliverable: single self-contained HTML/CSS artifact
```

### Inbound — studio → AtelierBrain (the reference)

```yaml
handoff: studio -> atelier
kind: surface-map | screen-design
artifact_path: <committed path under .atelier/design/>
artifact_url: <published studio URL | null>    # reference only; committed copy is source of truth
tokens:                           # extracted, so the Worker and validator share them
  color: { ... }
  type: { ... }
  spacing: { ... }
covers:
  screens: [<screen name>, ...]
  states: [<state drawn>, ...]
  flows: [<flow supported>, ...]
gaps: [<what the artifact does NOT cover — Worker must not invent these>, ...]
```

`covers` and `gaps` are load-bearing: the Worker builds what's covered and **stops** at the gaps (raising `status: blocked` if a gap blocks the feature), rather than inventing UI the human never approved.

## Reaching the Worker and the contract

- **Worker Brief** gains a `design_reference` block (see `protocol/handoff-schema.md`) — points at the Surface Map and, if one exists, the milestone's screen design, plus the in-scope token set and required states.
- **Validation contract** gains a 4th category, **Design fidelity** (see `lifecycle/spec.md` and the contract template) — checkable assertions: uses the Surface Map token set, all required states implemented, matches any committed screen design, responsive at the defined breakpoints.

## Verification

Design conformance is checked by the **User Testing Validator** (`seats/validators/user-testing.md`), which already drives the live UI. When `design_track: on` it adds one concern: does the build conform to the Surface Map (tokens, components, states) and to any committed screen design? This is a **checking** role, cross-provider like every validator — the Worker's vendor does not grade its own pixels.

A dedicated **Design Review** validator (seat #6) is intentionally *not* added yet: at directional (system-level) fidelity a pixel-diff validator has little to check. The conformance concern lives in User Testing with a typed slot to split out if high-fidelity screen designs become common.

## Hard rules

- **Optional by construction.** Nothing here runs when `design_track: off`.
- **Authoring is planning, not implementation.** The Surface Map is a Spec artifact; screen designs are decided at `milestone-plan`. No design is produced during `implement`.
- **Fidelity is the human's call.** Per project (AGENTS.md default) and per milestone (the gate). The Orchestrator advises; it never auto-selects high-fi.
- **Frozen, not fetched.** Studio output is committed under `.atelier/design/` and read from the repo. The pipeline never depends on a live studio URL.
- **Build only what's covered.** The Worker implements the `covers` set and stops at `gaps`; it does not invent unapproved UI.
