# Script Project Template

A minimal project archetype for small CLI tools, single-file utilities, or scripts that still benefit from mission discipline.

**Extends `templates/_base/`.** Files here override or add to base; base files not overridden here pass through unchanged.

## When the Orchestrator picks this template

Triage classification: **Full Mission** with a small surface (typically a single executable, ≤1 external integration, CLI or file I/O output, no UI).

If Triage returned **Light**, no template is applied — work happens in whatever cwd the user is in.

## Suggested AGENTS.md substitutions

The Orchestrator fills `_base/AGENTS.md.template` with these defaults for script projects:

```yaml
seats:
  worker:
    model: sonnet                # fast tier suffices for script-scale work
  validators:
    user_testing:
      vendor: codex              # CLI E2E — Computer Use is overkill

build:   "python -m <script> --help"
test:    "pytest -q"
lint:    "ruff check ."
format:  "ruff format ."
type:    "pyright"
```

Adjust language/tooling if the script isn't Python.

## Suggested file scaffold

```
<project>/
├── AGENTS.md             (from _base/AGENTS.md.template)
├── STATE.md              (from _base/STATE.md.template)
├── README.md             (project's user-facing readme; Orchestrator authors at birth)
├── pyproject.toml        (Python-script flavor; or equivalent for other languages)
├── <script-name>.py      (main entry; placeholder)
├── tests/
│   └── test_<script>.py  (placeholder; Worker may add unit tests here)
└── .atelier/
    ├── version
    ├── framework-snapshot/        (copy of AtelierBrain at birth)
    ├── ubiquitous_language.md
    ├── validation_contract.md
    └── missions/001/              (first mission seeded by Orchestrator)
```

## When to graduate away from this template

If, during a Retrospective, the project clearly exceeds "script" scope (multiple modules, a service component, GUI, persistent state across runs), the Retrospective Validator should propose a `template_edits` delta suggesting a migration to a heavier template (e.g., `python-lib`, `cli-tool`, `web-app`) once those exist.
