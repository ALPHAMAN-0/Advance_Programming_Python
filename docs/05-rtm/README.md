# Requirements Traceability Matrix

The requirements come from the lab manual `LAB PDF/Python_Lab_Manual_Fall_2026_27 .pdf` (Labs 02 to 05, problem text and tasks). The repo has no other requirements document. Two non-functional requirements are inferred from the code and marked `Inferred from code`. They were traced against the scripts as they are at commit `fc1db56` (2026-12-05). The scripts were last changed in commit `14df8f7` (2026-11-01).

**Status legend:** `Implemented` (code exists and does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in code) · `Unverified` (code exists, but reading it cannot tell whether it works) · `Removed` (dropped, kept for history).

**Verification.** No automated tests exist. The Lab 05 scripts print demo cases, but they check nothing. So every verification cell says `None (no automated test)`.

## Functional requirements

| ID | Requirement | Source | Design (arc42 / C4 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|---------------------------|----------------|--------------|--------|
| FR-01 | Check the Python install and print the version, location and operating system | `LAB PDF/Python_Lab_Manual_Fall_2026_27 .pdf`, Lab 02 Problem 1 | [§5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-one-script-per-lab-problem.md) | `Mid_Term/Lab_02/problem1_check_python_installation.py` | None (no automated test) | Implemented |
| FR-02 | Print a greeting, show sample variables, and read text and numbers from the user | `LAB PDF/Python_Lab_Manual_Fall_2026_27 .pdf`, Lab 02 Problems 2 and 3 | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-console-input-and-output-only.md) | `Mid_Term/Lab_02/problem2_first_program_hello_world.py`, `Mid_Term/Lab_02/problem3_basic_input_output.py` | None (no automated test) | Implemented |
| FR-03 | Swap the values of two variables | `LAB PDF/Python_Lab_Manual_Fall_2026_27 .pdf`, Lab 03 Problem 1 | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-console-input-and-output-only.md) | `Mid_Term/Lab_03/problem1_swap_two_variables.py` | None (no automated test) | Implemented |
| FR-04 | Compute the distance between two points from user input | `LAB PDF/Python_Lab_Manual_Fall_2026_27 .pdf`, Lab 03 Problem 2 | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-console-input-and-output-only.md) | `Mid_Term/Lab_03/problem2_distance_between_two_points.py` | None (no automated test) | Implemented |
| FR-05 | Say whether a number is even or odd | `LAB PDF/Python_Lab_Manual_Fall_2026_27 .pdf`, Lab 03 Problem 3 | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-console-input-and-output-only.md) | `Mid_Term/Lab_03/problem3_even_or_odd.py` | None (no automated test) | Implemented |
| FR-06 | Say whether an input character is a vowel | `LAB PDF/Python_Lab_Manual_Fall_2026_27 .pdf`, Lab 03 Problem 4 | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-console-input-and-output-only.md) | `Mid_Term/Lab_03/problem4_vowel_or_not.py` | None (no automated test) | Implemented |
| FR-07 | Convert marks from 0 to 100 into a grade, and reject marks outside that range | `LAB PDF/Python_Lab_Manual_Fall_2026_27 .pdf`, Lab 03 Problem 5 (the grade bands are not in the manual, see Gaps) | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-console-input-and-output-only.md) | `Mid_Term/Lab_03/problem5_marks_to_grade.py` | None (no automated test) | Implemented |
| FR-08 | Loop over a list, a string, an `enumerate` result and a `range` | `LAB PDF/Python_Lab_Manual_Fall_2026_27 .pdf`, Lab 04 Problem 1 | [§5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-one-script-per-lab-problem.md) | `Mid_Term/Lab_04/problem1_for_loop_over_sequence.py` | None (no automated test) | Implemented |
| FR-09 | Count down from a number entered by the user to zero, with a `while` loop | `LAB PDF/Python_Lab_Manual_Fall_2026_27 .pdf`, Lab 04 Problem 2 | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-console-input-and-output-only.md) | `Mid_Term/Lab_04/problem2_countdown_while_loop.py` | None (no automated test) | Implemented |
| FR-10 | Compute the exponentiation of a number, for a base and a power from the user | `LAB PDF/Python_Lab_Manual_Fall_2026_27 .pdf`, Lab 04 Problem 3 | [§5](../02-arc42/05-building-block-view.md), [§11](../02-arc42/11-risks-and-technical-debt.md) | `Mid_Term/Lab_04/problem3_exponentiation_of_number.py` | None (no automated test) | Partial |
| FR-11 | Find the sum of all primes below 1000 | `LAB PDF/Python_Lab_Manual_Fall_2026_27 .pdf`, Lab 04 Problem 4 | [§5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-one-script-per-lab-problem.md) | `Mid_Term/Lab_04/problem4_sum_of_primes_below_1000.py` | None (no automated test) | Implemented |
| FR-12 | Print the Fibonacci numbers below a value N from the user | `LAB PDF/Python_Lab_Manual_Fall_2026_27 .pdf`, Lab 04 Problem 5 | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-console-input-and-output-only.md) | `Mid_Term/Lab_04/problem5_fibonacci_below_n.py` | None (no automated test) | Implemented |
| FR-13 | Display all campus resources, search them by category, and find those with zero quantity | `LAB PDF/Python_Lab_Manual_Fall_2026_27 .pdf`, Lab 05 Exercise 1 tasks 1 to 3 | [§5](../02-arc42/05-building-block-view.md), [C4 Level 3](../03-c4-model/03-component.md), [ADR-0004](../04-adr/0004-nested-lists-for-lab-records.md) | `Mid_Term/Lab_05/problem1_campus_resource_tracker.py` | None (no automated test) | Implemented |
| FR-14 | Calculate each student's average, classify it, and print a report with checks for invalid and missing marks | `LAB PDF/Python_Lab_Manual_Fall_2026_27 .pdf`, Lab 05 Exercise 2 tasks 1 to 3 and testing notes | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md), [C4 Level 3](../03-c4-model/03-component.md), [ADR-0004](../04-adr/0004-nested-lists-for-lab-records.md) | `Mid_Term/Lab_05/problem2_student_marks_investigator.py` | None (no automated test) | Implemented |
| FR-15 | Find a resource by its ID, and report that an unknown ID is not found | `LAB PDF/Python_Lab_Manual_Fall_2026_27 .pdf`, Lab 05 Exercise 1, Testing and Debugging (unknown resource ID) | [§5](../02-arc42/05-building-block-view.md), [C4 Level 3](../03-c4-model/03-component.md), [ADR-0004](../04-adr/0004-nested-lists-for-lab-records.md) | `Mid_Term/Lab_05/problem1_campus_resource_tracker.py` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design (arc42 / C4 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|---------------------------|----------------|--------------|--------|
| NFR-01 | Use only the Python standard library, with no third-party packages | Inferred from code | [§2](../02-arc42/02-architecture-constraints.md), [ADR-0002](../04-adr/0002-use-python-standard-library-only.md) | `Mid_Term/Lab_02/problem1_check_python_installation.py`, `Mid_Term/Lab_03/problem2_distance_between_two_points.py` | None (no automated test) | Implemented |
| NFR-02 | Each script runs on a plain Python 3 install with one command. No Python version is pinned. | Inferred from code, and `LAB PDF/Python_Lab_Manual_Fall_2026_27 .pdf`, Lab 02 Problem 1 | [§7](../02-arc42/07-deployment-view.md), [ADR-0002](../04-adr/0002-use-python-standard-library-only.md) | `Mid_Term/Lab_05/problem1_campus_resource_tracker.py`, `Mid_Term/Lab_05/problem2_student_marks_investigator.py` | None (no automated test) | Unverified |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 17 (15 FR, 2 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 15 / 1 / 0 / 1 / 0 |

## Gaps

**No automated test.** All 17 requirements. The repo has no test files and no test runner.

**Partial or unverified.**

- FR-10: a negative power prints 1 instead of a fraction. See R-03 in [11. Risks](../02-arc42/11-risks-and-technical-debt.md).
- NFR-02: the scripts were not run during this documentation pass.

**Documented features missing from the code.**

- Lab 02 Problem 1 asks the student to demonstrate the installation steps. The repo has the script that prints the version, but no written steps (R-10).
- Lab 02 Problems 2 and 3 ask the student to explore IDLE, PyCharm, Spyder, Jupyter Notebook and Google Colab. These are exploration tasks. The repo holds no code or notes for them.
- The root README diagram names "Python study notes" and "Code examples". The repo holds neither (R-06).
- Lab 03 Problem 5 refers to the university's grading criteria. The bands in the script are not in the manual, so they cannot be checked from the repo (R-07).
- Lab 05 Exercise 1 asks the student to explain how each test case is handled. The repo holds no such explanation.
