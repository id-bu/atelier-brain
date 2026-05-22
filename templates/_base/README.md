# _base Template

The shared skeleton every spawned project inherits. The Orchestrator copies these files into the new project at birth, substituting `{{PLACEHOLDERS}}` from Grill Me answers.

## File mapping (template → project)

| Template file | Destination in project | Notes |
|---|---|---|
| `AGENTS.md.template` | `<project>/AGENTS.md` | Static project rules, vendor lock |
| `STATE.md.template` | `<project>/STATE.md` | Living briefing |
| `gitignore.template` | `<project>/.gitignore` | (renamed to `.gitignore` at birth) |
| `.atelier/ubiquitous_language.md.template` | `<project>/.atelier/ubiquitous_language.md` | DDD glossary |
| `.atelier/validation_contract.md.template` | `<project>/.atelier/validation_contract.md` | First mission's acceptance assertions |
| `.atelier/version.template` | `<project>/.atelier/version` | Pinned framework commit SHA (single line) |

## Placeholders

Templates use `{{PLACEHOLDER_NAME}}` syntax. The Orchestrator substitutes these at birth. Unfilled placeholders are a Spec-phase bug — surface as a Retrospective candidate delta.

## Inheritance

Project-type templates (`templates/script/`, future `templates/python-lib/`, etc.) layer on top of `_base/`. Files in a type template **override** base files with the same name. Files unique to the type template are **added**.

The Orchestrator applies `_base/` first, then the chosen type template, then the substitutions.
