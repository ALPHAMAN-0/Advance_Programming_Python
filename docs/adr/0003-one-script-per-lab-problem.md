# ADR-0003: One script per lab problem, grouped by lab

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

The lab manual lists problems for Lab 02, Lab 03, Lab 04 and Lab 05. Each problem asks for one program. The repo holds 15 scripts, and their file names follow the manual's problem numbers and topics. The lab folders sit inside a folder named `Mid_Term`.

## Decision

We keep one Python file for each lab problem. Each file sits in a folder named Lab_NN (NN is the lab number) under `Mid_Term/`. The file name gives the problem number and topic, for example `Mid_Term/Lab_03/problem2_distance_between_two_points.py`.

## Alternatives Considered

### Alternative 1: One notebook per lab

- **Pros**: all problems of a lab in one file.
- **Cons**: the repo uses plain scripts (see ADR-0002). Notebooks do not fit that choice.
- **Why not**: (inferred) the repo keeps the format plain and simple.

### Alternative 2: One file per lab with all problems inside

- **Pros**: fewer files.
- **Cons**: problems share one namespace. An error in one problem stops the whole file.
- **Why not**: (inferred) each problem can run and be read on its own.

## Consequences

### Positive

- A reader finds a problem by its number.
- A problem can run alone with one command.

### Negative

- The folder name `Mid_Term` does not match the manual, which calls these parts labs. The folder names inside are Lab_NN, one per lab.
- The repo has no index that lists how to run each file.

### Risks

- Shared sample data is copied into more than one file. A change to one copy does not change the others.
