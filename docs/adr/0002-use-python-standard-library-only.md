# ADR-0002: Use only the Python standard library

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

The repo has no requirements file, no package manifest and no lock file. The scripts import only `sys`, `platform` and `math`. The lab manual asks students to install the latest Python from python.org. Each script runs with a plain Python interpreter. The lab problems cover variables, branching, loops, lists and functions. They need no third-party code.

## Decision

We use only the Python standard library. We add no third-party packages.

## Alternatives Considered

### Alternative 1: Third-party packages such as pytest for tests

- **Pros**: a test runner, assertions and fixtures.
- **Cons**: one more install step for every student.
- **Why not**: (inferred) the course starts from a bare Python install, and the lab problems do not need a test framework.

### Alternative 2: Notebook environments such as Jupyter or Google Colab

- **Pros**: code runs one cell at a time. The lab manual names Jupyter Notebook and Google Colab as environments.
- **Cons**: the repo holds no notebooks. It holds plain Python files.
- **Why not**: (inferred) the repo uses plain scripts, which run the same way in any terminal.

## Consequences

### Positive

- Setup is one step: install Python 3.
- No third-party package can break or go out of date.

### Negative

- The repo has no test runner or linter.
- Checks are manual. A reader runs a script and reads the output.

### Risks

- Without automated tests, a change can break an exercise and nothing reports it.
