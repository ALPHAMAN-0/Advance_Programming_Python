# 8. Crosscutting Concepts

This section lists the concepts that cut across the scripts: input, errors, output, sample data and testing.

## Input validation

Partial. Input goes through `int()` or `float()` with no check. Lab 03 Problem 5 and `check_marks` in Lab 05 Problem 2 check that marks are from 0 to 100. Lab 05 Problem 1 shows "Invalid" for a negative quantity. See [R-02](11-risks-and-technical-debt.md).

## Error handling

None. There is no `try` or `except` in any script. Bad input stops the script with a traceback. A missing set of marks is reported as "No marks found". An empty resource list is reported as "No resources found".

## Output

All output is `print()`. No logging module is used, so there is no log level and no log file (logging: not applicable).

## Persistence

Not applicable: data is written as literals in each file. Nothing is saved between runs.

## Configuration

Not applicable: no environment variables, config files or command-line options.

## Authentication and authorisation

Not applicable: there are no users, accounts or network access.

## Text and language

English text in prompts and output. No translation layer.

## Naming and code style

`snake_case` for variables and functions. File names give the problem number and topic. The scripts have no comments and no docstrings (inferred from reading them, see [R-09](11-risks-and-technical-debt.md)).

## Sample data

Each Lab 05 script holds its sample data as a list at module level. Each record is a list with fixed positions ([ADR-0004](../04-adr/0004-nested-lists-for-lab-records.md)). The data is copied from the lab manual and is not a real data set.

## Testing approach

None automated. The Lab 05 scripts print demo cases labelled Test 1 to Test 4 (Problem 1) and Test 1 to Test 5 (Problem 2). The scripts check nothing automatically. The expected results are read by hand. See [10. Quality requirements](10-quality-requirements.md).

Previous: [7. Deployment view](07-deployment-view.md). Next: [9. Architecture decisions](09-architecture-decisions.md).

**Evidence:** `Mid_Term/Lab_03/problem5_marks_to_grade.py`, `Mid_Term/Lab_05/problem1_campus_resource_tracker.py`, `Mid_Term/Lab_05/problem2_student_marks_investigator.py`, `docs/04-adr/0004-nested-lists-for-lab-records.md`
