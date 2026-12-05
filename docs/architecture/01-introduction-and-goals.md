# 1. Introduction and Goals

## Purpose

This repo is a collection of Python exercise solutions. It holds the programs for the lab problems of CSC 4162 Programming in Python (Fall 2026-27). The problems come from the lab manual `LAB PDF/Python_Lab_Manual_Fall_2026_27 .pdf`, which covers Labs 02 to 05. It is not a software product.

## Key features

- **Lab 02**: check the Python install and print its details, print a greeting, read input and print it back.
- **Lab 03**: swap two values, distance between two points, even or odd, vowel check, marks to grade.
- **Lab 04**: loops over a sequence, countdown, exponentiation, sum of primes below 1000, Fibonacci numbers below N.
- **Lab 05**: a campus resource tracker and a student marks report. Both use functions and lists.

The repo holds 15 Python scripts, the lab manual PDF, a root `README.md` and a `.gitignore`.

## Quality goals

The repo does not state quality goals. The goals below are inferred from the code.

| Priority | Goal | Why (inferred) |
|----------|------|----------------|
| 1 | Readability for beginners | The scripts are for learners to read. They use simple constructs. |
| 2 | Runs on a plain Python 3 install | Setup is one step (see [ADR-0002](../adr/0002-use-python-standard-library-only.md)). |
| 3 | Each file answers one manual problem | Files follow the manual's problem numbers (see [ADR-0003](../adr/0003-one-script-per-lab-problem.md)). |

## Stakeholders

| Role | Interest | Source |
|------|----------|--------|
| Students | Run the scripts, read them and learn from them | Inferred from code |
| Course staff | Compare the solutions with the lab manual | Inferred from the lab manual |
| Repo maintainers | Keep the exercises correct and the docs current | Inferred from code |

Next: [2. Architecture constraints](02-architecture-constraints.md). Index: [arc42 README](README.md).
