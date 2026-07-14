# AtelierBrain

A meta-framework for kicking off and developing personal projects with disciplined, autonomous-capable pipelines. Inspired by [Factory.ai](https://docs.factory.ai/)'s Mission methodology, runs entirely on Claude Max + OpenAI Plus subscriptions via Claude Code and Codex CLI. No paid API calls.

## What it is

- A **standalone repo** of templates, **Seat** role specs (Orchestrator, Worker, Validators), lifecycle protocols, and a single bootstrap entry prompt
- **Birth-only**: launches new projects, then disappears. Each spawned project owns its own state
- **Device-portable**: any blank Claude Code (CLI or Web) or Codex CLI session can become an AtelierBrain Orchestrator by reading one entry file
- **Frozen at birth**: spawned projects pin the framework commit SHA — never live-coupled to upstream

## What it is not

- Not a CLI binary you install
- Not a Python orchestrator hitting the Anthropic API
- Not a daemon — it's a state machine driven by scheduled or manual wake-ups
- Not tied to one editor or one provider

## Bootstrap from any surface

Open a blank Claude Code or Codex session and paste:

> Bootstrap AtelierBrain. Read `https://raw.githubusercontent.com/id-bu/atelier-brain/main/ORCHESTRATOR.md` and act as the Orchestrator described there.

Then describe what you want to build or the task you need help with. The Orchestrator will run **Triage** (Light path or Full Mission) and proceed accordingly.

### Default: public repo, no local install

The bootstrap prompt above works on any surface that can fetch a URL. The Orchestrator pulls files directly from `raw.githubusercontent.com/id-bu/atelier-brain/main/...` at runtime. No clone required.

### Optional optimization: local clone at `~/.atelier-brain/`

If you want to skip per-session fetches (and you're on a machine you'll reuse):

```bash
git clone https://github.com/id-bu/atelier-brain ~/.atelier-brain
```

The Orchestrator will prefer the local clone if it exists. Keep it updated with `git -C ~/.atelier-brain pull` periodically.

### At project birth

The Orchestrator copies the framework into `<project>/.atelier/framework-snapshot/` and pins the commit SHA in `<project>/.atelier/version`. After birth, the project reads from its own snapshot — never from `~/.atelier-brain/` or GitHub. Frozen by construction.

## Lifecycle

```
[any blank session]
   ↓ paste bootstrap
[Orchestrator]
   ↓ Grill Me  →  Triage (user proposes, Orchestrator may override)
   ├── Light Path  → Worker (no contract; optional Scrutiny check)
   └── Full Mission:
        ↓ ubiquitous_language.md
        ↓ Module Map  (Deep Modules + interfaces + evolution axes)
        ↓ evolvability stress-test  (re-cut any seam a likely change would ripple across)
        ↓ Surface Map  (design_track: on — the UI design language)
        ↓ validation_contract.md
        ↓ propose project hosting (light=local, full=GitHub)
        ↓ freeze framework snapshot into .atelier/
        ↓ AGENTS.md + STATE.md at project root
   [per milestone, if design_track: on]
        ↓ milestone-plan  →  human's design-fidelity gate (Surface Map | self-author | studio high-fi)
   [Worker]   clean slate per feature
        ↓ Structured Handoff
   [Validators]   Scrutiny → Contract → User Testing (+design conformance) → Regression
        ↓ pass → Retrospective → emit deltas → done
        ↓ fail → Orchestrator rescopes → loop
```

## Per-project layout (after birth)

```
<project>/
├── AGENTS.md                     # static project rules
├── STATE.md                      # living briefing — read first by every session
└── .atelier/
    ├── version                   # pinned framework commit SHA
    ├── framework-snapshot/       # frozen copy of AtelierBrain at birth
    ├── ubiquitous_language.md
    ├── validation_contract.md
    └── missions/<id>/
        ├── state.yaml            # mission state machine
        ├── spec.md
        └── handoffs/<phase>.md
```

## Hybrid autonomy

A mission can advance between phases in three modes — the framework supports all three; pick per mission.

| Mode | When to use | How |
|---|---|---|
| **`/schedule` routines** | Need autonomy without your laptop being on | Claude Code routine wakes on cron (Anthropic infra), reads `state.yaml`, advances one phase, commits, schedules next wake |
| **Local cron on always-on Mac** | Mission needs arbitrary shell tools | `cron` invokes `claude -p` or `codex exec` against the project repo |
| **Manual resume** | Default; you drive | Open any CC/Codex session, say "continue mission `<id>`" — agent reads `state.yaml` and picks up |

All three share the same state machine. A mission can switch mid-flight.

## Seats and Validator archetypes (vendor-agnostic)

A **Seat** is a filled-in agent role — a model + prompt + tool policy + handoff contract. The framework defines three seat categories (Orchestrator, Worker, Validator) plus five Validator archetypes. Each project's `AGENTS.md` declares which vendor runs each seat. Default suggestion: use **a different provider than the Worker** for Validators to avoid shared training-data blind spots.

1. **Scrutiny** — static analysis, lint, type-check, structured code review
2. **Contract** — runs the acceptance assertions in `validation_contract.md`
3. **User Testing** — end-to-end flows (browser, CLI, computer-use), QA-engineer style
4. **Regression** — re-runs all prior mission contracts to catch breaks
5. **Retrospective** — at mission end, emits structured *deltas*: refinements to `AGENTS.md`, candidate template edits, validator tuning. Owns the dynamic sections of `STATE.md`. This is the feedback loop that lets the project self-refine.

## Triage paths

| Path | Trigger | Outputs |
|---|---|---|
| **Light** | Throwaway scripts, single-file fixes, one-shot tasks | Just the work; no mission state; optional Scrutiny |
| **Full Mission** | Anything with multiple features, public interfaces, or "I'm going to maintain this" | Full lifecycle with all artifacts |

The human proposes; the Orchestrator may override with a written justification. See `lifecycle/triage.md`.

## Architecture track — design for the evolve direction

Every Full Mission cuts its internals for **change**, not just for complexity. The Module Map's Deep Modules each gain an **Evolution axis** — the direction that module is expected to change in — and the cut is validated by an **evolvability stress-test**: trace the 3–5 most likely post-v1 changes against the map, and re-cut any seam a change would ripple across, while it's still free. Missions then build **to the seam, not past it**, and shared seams are **frozen first** so dependents build in isolation. This is Ousterhout's Deep Modules plus Ford/Parsons/Kua's evolutionary architecture: the map is judged by the futures it must absorb. Unlike the design track it has no gate — internals always evolve. See `lifecycle/architecture.md`.

## Optional design track

For projects with a human-facing UI, Triage flips `design_track: on` (a surface check, independent of Light/Full). The track:

- adds a **Surface Tree** to Grill Me (the product-design lens: screens, flows, states, tokens, accessibility);
- establishes a **Surface Map** once at Spec — the UI design language (tokens, components, layout), the surface counterpart to the Module Map, authored via a typed round-trip to an external **design studio** (claude.ai artifact) and committed frozen under `.atelier/design/`;
- runs a **per-milestone design-fidelity gate** at `milestone-plan` where the *human* decides — build on the Surface Map, self-author the piece, or commission a high-fidelity screen design — with a project-level default in `AGENTS.md`;
- folds **design conformance** into the User Testing validator.

Design is *authored* in planning and *verified* in validation — never produced live during `implement`, and never decided automatically. Backend/CLI/library projects skip the entire track. See `lifecycle/design.md`.

## Lineage and credits

- **Factory.ai** — Mission methodology, Orchestrator/Worker/Validator triad, AGENTS.md primitive
- **John Ousterhout, *A Philosophy of Software Design*** — Deep Modules, Software Entropy
- **Neal Ford, Rebecca Parsons & Patrick Kua, *Building Evolutionary Architectures*** — evolution as a first-class architectural property; fitness functions (the evolvability stress-test)
- **Eric Evans, *Domain-Driven Design*** — Ubiquitous Language

## Status

Phase 1 complete and pushed (public `main`). Phase 1.1 added milestones + naming hygiene; Phase 1.2 added the optional design track; Phase 1.3 added the architecture track (design for the evolve direction). First dogfood: the CX Signals rebuild (Fortis FOR-582) — where the architecture track's practices (per-module Evolution axes, frozen seams, seam-first mission ordering) were proven before being promoted to canon. See `STATE.md` for live status.
