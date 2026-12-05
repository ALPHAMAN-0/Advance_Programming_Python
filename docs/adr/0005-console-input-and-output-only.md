# ADR-0005: Use console input and output only

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

Every script reads user input with `input()` and shows results with `print()`. The scripts do not use a GUI, a web server, a database or a file. The sample data is written inside each source file, as the lab manual does.

## Decision

Programs read user input with `input()` and show results with `print()`. They keep their data as literals in the source code.

## Alternatives Considered

### Alternative 1: GUI toolkit such as tkinter

- **Pros**: windows, buttons and forms.
- **Cons**: a GUI is not among the lab topics and adds complexity.
- **Why not**: (inferred) the lab topics focus on the core language.

### Alternative 2: Read the data from a file such as CSV

- **Pros**: data can change without editing code.
- **Cons**: file handling is not in the lab topics.
- **Why not**: (inferred) the manual gives the sample data inline.

## Consequences

### Positive

- The scripts run in any terminal, and in a Colab cell.

### Negative

- No data is saved between runs.

### Risks

- The scripts convert input with `int()` or `float()` and have no error handling. Bad input stops the script with a traceback.
