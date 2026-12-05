---
status: accepted
date: 2026-10-24
decision-makers: project maintainers
---

# One script per lab problem, grouped by lab

## Context and Problem Statement

The lab manual lists problems for Lab 02 (3 problems), Lab 03 (5), Lab 04 (5) and Lab 05 (2 exercises, each with several tasks). The repo holds 15 scripts, and their file names follow the manual's problem numbers and topics. The lab folders sit inside a folder named `Mid_Term`. How should the solutions be split into files?

## Decision Drivers

* A reader must find a problem by its number (inferred)
* A problem must run on its own with one command (inferred)

## Considered Options

* One Python file per lab problem, in one folder per lab
* One notebook per lab
* One file per lab with all problems inside

## Decision Outcome

Chosen option: "One Python file per lab problem, in one folder per lab", because each problem can be found and run alone, and the file names match the manual (inferred).

### Consequences

* Good, because a reader finds a problem by its number.
* Good, because a problem can run alone with one command.
* Bad, because the folder name `Mid_Term` does not match the manual, which calls these parts labs. The folders inside are named `Lab_NN`, one per lab.
* Bad, because the repo has no index that lists how to run each file.
* Bad, because shared sample data is copied into more than one file, and a change to one copy does not change the others.

### Confirmation

The 15 scripts sit in `Mid_Term/Lab_02` to `Mid_Term/Lab_05`, one file per problem. A new lab problem gets its own file in the matching `Lab_NN` folder. The [C4 container view](../03-c4-model/02-container.md) shows one container per lab.

## Pros and Cons of the Options

### One notebook per lab

* Good, because all problems of a lab sit in one file.
* Bad, because the repo uses plain scripts (see [ADR-0002](0002-use-python-standard-library-only.md)), and notebooks do not fit that choice (inferred).

### One file per lab with all problems inside

* Good, because there are fewer files.
* Bad, because the problems share one namespace, and an error in one problem stops the whole file (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: the `Mid_Term/Lab_02` to `Mid_Term/Lab_05` folders, first added in git commit `28814f7` (2026-10-24); the lab manual `LAB PDF/Python_Lab_Manual_Fall_2026_27 .pdf`. The original reasoning was not recorded; points marked (inferred) are reconstructed.
