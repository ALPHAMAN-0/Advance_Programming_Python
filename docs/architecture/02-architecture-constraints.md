# 2. Architecture Constraints

## Technical constraints

| Constraint | Detail | Source |
|------------|--------|--------|
| Language | Python 3. No version is pinned. | No version file in the repo |
| Minimum version | Python 3.6 or newer, because Lab 05 uses f-strings. | (inferred) from the syntax used |
| Standard library only | The only imports are `sys`, `platform` and `math`. | [ADR-0002](../adr/0002-use-python-standard-library-only.md) |
| Console interface | Input with `input()`, output with `print()`. | [ADR-0005](../adr/0005-console-input-and-output-only.md) |
| No external systems | No database, no network calls, no file reads. | Code review of all 15 scripts |

## Organisational constraints

- Problem order, names and sample data come from the lab manual.
- Course: CSC 4162 Programming in Python, Fall 2026-27, according to the manual cover.
- Each lab problem is one script ([ADR-0003](../adr/0003-one-script-per-lab-problem.md)).

## Conventions

- File names give the problem number and topic. Files sit in folders named Lab_NN (one per lab) under `Mid_Term/`.
- Lab 02 to Lab 04 scripts are flat. They run top to bottom at module level.
- Lab 05 scripts define functions first, then call them at module level to print demo output.
- Code has no comments and no docstrings.
- Docs are Markdown with Mermaid diagrams. The rules are in [docs/README.md](../README.md).

Previous: [1. Introduction and goals](01-introduction-and-goals.md). Next: [3. Context and scope](03-context-and-scope.md).
