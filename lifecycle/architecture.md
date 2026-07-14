# Architecture Track — designing for the evolve direction

## Purpose

The Module Map (`lifecycle/spec.md` step 3) borrows John Ousterhout's **Deep Modules**: a narrow, stable interface over hidden complexity, so the system is cheap to *understand* today. This track adds the dimension Deep Modules leaves implicit — **time**. It asks not only "is this module deep?" but "when this project changes, does the change stay *inside* one module?"

A v1 is never the last version. The modular cut chosen at Spec silently decides how expensive every future change will be. This track makes that decision explicit and testable: you **design for the evolve direction**, and you **validate the Module Map against the futures it will have to absorb** — not just against today's v1.

Unlike the design track, there is no gate: **every Full Mission gets this.** Internals always evolve.

## The principle, in two halves

1. **Cut for change, not just for complexity.** Draw module seams so the changes you expect — a new data source, deeper history, more rules, a swapped backend, a module eventually split into its own process — each land inside a single module. Think in logical, independently-replaceable services *even when you ship them as packages in one repo*. A modular monolith with honest seams is a set of micro-services that haven't been split yet; a good seam is one you could later promote to a process boundary without rewriting its neighbors.

2. **Architecture defines the evolve direction.** Because the cut decides the cost of change, the cut must be chosen *against* the anticipated changes. When you plan v1, you also name where v2+ is likely to go, and you judge the Module Map by one question: does each likely future change stay local? This is the architecture's **fitness function** (Ford/Parsons/Kua) — the map is validated by the futures it must absorb.

## The Evolution axis (per module)

Every module in the Module Map declares a fourth field beside interface / hidden-complexity / why-forbidden:

> **Evolution axis** — the direction(s) this module is expected to change in, and the one-line reason the seam is drawn so that change stays *inside* it.

Illustrative examples (from the CX Signals dogfood — one module per concern, each with its own axis):

- *Data provider* — "the interface is `give me the dataset for date X, window N weeks`; behind it the source can change (snapshot → live DB), the frequency can change, the window can deepen — and no signal detector is touched."
- *Detectors* — "one module per signal; changing a signal edits one file; a whole new *class* of rule is a new module, not a rewrite."
- *Case manager* — "lifecycle rules are the most volatile part of the product; they change without touching detectors or UI."

The axis is a **claim about change locality**, not a roadmap. It does not authorize building the future (see Hard rules) — it authorizes drawing the seam so the future is cheap.

## The evolvability stress-test (Spec gate)

Authored at `lifecycle/spec.md` step 3a, run before the Module Map is accepted:

1. From Grill Me's **evolution-direction** probe, list the **3–5 most likely post-v1 changes**.
2. Trace each one against the map. For each: is it a **one-module edit**, or does it **ripple across seams**?
3. A change that stays local confirms the cut. A change that ripples is a **signal to re-cut the seams now** — while it is free — and re-run the trace.

Record the surviving trace beside the Module Map (in `STATE.md` → Abstraction Layers, or the mission spec) so a later session can see *why* the seams are where they are. This is the fitness function made concrete: an architecture is only as good as the changes it makes cheap.

> Cost discipline: the stress-test changes the *shape of the seams*, never the *scope of v1*. You do not build v2. You make sure v2 will be a local edit.

## How missions reflect the architecture

Two rules, both restated operationally in `lifecycle/mission.md`:

1. **Build to the seam, not past it.** A mission implements a module against its declared interface *and its Evolution axis*: the seam is built wide enough to absorb the declared evolution and **no wider**. Don't build the future; don't foreclose it. The mission spec checks its `target_interface` against the module's Evolution axis before the Worker starts — a seam that contradicts the axis is a Spec defect, caught before code.

2. **Seam-first ordering.** When modules share a seam — an interface or a shared table — the mission that *establishes and freezes that seam* runs first. Downstream modules are then built against the frozen contract, in isolation, in any order. In the CX Signals dogfood this was mission 001 "DB schema + module contract": it froze the tables and the interface protocols, after which the engine, portal-backend, and UI missions each built against them and **never touched each other's code** — the schema and interfaces never changed once frozen, across four Worker passes.

## Verification

Seam integrity is checked by the **Scrutiny Validator** (`seats/validators/scrutiny.md`): a change that reaches across a seam — calling past an interface, writing another module's tables, leaking internals a neighbor was forbidden to know — is a finding **even when the code works**, because working code that violates a seam is exactly the entropy this track exists to prevent. Staying within the module's declared Evolution axis is part of the same lens.

## Hard rules

- **Every Full Mission.** No gate. Internals always evolve; the Module Map always carries Evolution axes.
- **The axis shapes the seam, never the scope.** It decides where the boundary goes, never which unbuilt features to build. YAGNI on code; not on boundaries.
- **Re-cut at Spec, not at implement.** A rippling change found by the stress-test is fixed by moving a seam *before* the Worker builds — never by a mid-mission rescope that widens scope.
- **Frozen seams first.** A shared seam is established and frozen by one mission before its dependents build. Don't build two sides of an unfrozen contract in parallel.
- **A seam you can't name a future for is suspect.** If a module has no plausible Evolution axis, question whether it's a real boundary or an arbitrary split.

## Lineage

- **John Ousterhout, *A Philosophy of Software Design*** — Deep Modules; "the greatest cost of software is incurred over time, in changes." This track makes that sentence operational.
- **Neal Ford, Rebecca Parsons & Patrick Kua, *Building Evolutionary Architectures*** — architecture as a first-class evolvable property; **fitness functions** that validate a design against the change it must support. The evolvability stress-test is a hand-run fitness function.
