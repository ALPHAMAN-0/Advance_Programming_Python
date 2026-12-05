# 8. Crosscutting Concepts

| Concept | How the repo handles it |
|---------|-------------------------|
| Authentication and authorisation | Not applicable: there are no users, accounts or network access. |
| Input validation | Partial. Input goes through `int()` or `float()` with no check. Lab 03 Problem 5 and `check_marks` in Lab 05 Problem 2 check that marks are from 0 to 100. Lab 05 Problem 1 shows "Invalid" for a negative quantity. |
| Error handling | None. There is no `try` or `except` in any script. Bad input stops the script with a traceback. A missing set of marks is reported as "No marks found". |
| Logging | Not applicable: output is `print()` only. No logging module is used. |
| Persistence | Not applicable: data is written as literals in each file. Nothing is saved. |
| Configuration | Not applicable: no environment variables, config files or command-line options. |
| Text and language | English text in prompts and output. No translation layer. |
| Comments and documentation in code | None. The 15 scripts have no comments and no docstrings. |
| Naming | `snake_case` for variables and functions. File names give the problem number and topic. |
| Testing | Lab 05 scripts print demo cases labelled Test 1 to Test 5. The scripts check nothing automatically. See [10. Quality requirements](10-quality-requirements.md). |

## Data handling in the sample data

Each Lab 05 script holds its sample data as a list at module level. Each record is a list with fixed positions ([ADR-0004](../adr/0004-nested-lists-for-lab-records.md)).

Previous: [7. Deployment view](07-deployment-view.md). Next: [9. Architecture decisions](09-architecture-decisions.md).
