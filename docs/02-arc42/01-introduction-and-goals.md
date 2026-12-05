# 1. Introduction and Goals

This section says what the scripts do and which qualities matter most for them.

## Requirements overview

The repo holds the programs for the lab problems of CSC 4162 Programming in Python (Fall 2026-27). The problems come from the lab manual `LAB PDF/Python_Lab_Manual_Fall_2026_27 .pdf`, which covers Labs 02 to 05. It is not a software product. The full list of requirements, with IDs, is in the [RTM](../05-rtm/README.md).

Key features:

- **Lab 02**: check the Python install and print its details, print a greeting, read input and print it back ([FR-01](../05-rtm/README.md#functional-requirements), FR-02).
- **Lab 03**: swap two values, distance between two points, even or odd, vowel check, marks to grade (FR-03 to FR-07).
- **Lab 04**: loops over a sequence, countdown, exponentiation, sum of primes below 1000, Fibonacci numbers below N (FR-08 to FR-12).
- **Lab 05**: a campus resource tracker (display, search by category, find unavailable, find by ID) and a student marks report with checks for invalid and missing marks (FR-13 to FR-15).

The repo holds 15 Python scripts, the lab manual PDF, a root `README.md` and a `.gitignore`.

## Quality goals

The repo does not state quality goals. The goals below are inferred from the code and marked as such.

| Priority | Quality goal | Motivation | Requirement |
|----------|--------------|------------|-------------|
| 1 | Maintainability: readable for beginners | The scripts are for learners to read, and they use simple constructs (inferred) | None: no NFR is written for readability (see [R-09](11-risks-and-technical-debt.md)) |
| 2 | Portability: runs on a plain Python 3 install | Setup is one step. See [ADR-0002](../04-adr/0002-use-python-standard-library-only.md) (inferred) | [NFR-01](../05-rtm/README.md#non-functional-requirements), [NFR-02](../05-rtm/README.md#non-functional-requirements) |
| 3 | Functional suitability: each script answers one manual problem | Files follow the manual's problem numbers. See [ADR-0003](../04-adr/0003-one-script-per-lab-problem.md) (inferred) | [FR-01](../05-rtm/README.md#functional-requirements) to FR-15 |

## Stakeholders

| Role | Expectation | Source |
|------|-------------|--------|
| Learner | Runs the scripts, reads them and learns from them | Inferred from code |
| Course staff | Compares the solutions with the lab manual | Inferred from the lab manual |
| Repo maintainer | Keeps the exercises correct and the docs current | Inferred from the commit history |

Previous: none. Next: [2. Architecture constraints](02-architecture-constraints.md). Index: [arc42 README](README.md).

**Evidence:** `README.md`, `Mid_Term/Lab_02/`, `Mid_Term/Lab_03/`, `Mid_Term/Lab_04/`, `Mid_Term/Lab_05/`, `LAB PDF/Python_Lab_Manual_Fall_2026_27 .pdf`
