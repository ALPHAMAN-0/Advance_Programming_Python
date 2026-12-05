# 7. Deployment View

This section describes how the scripts are built, run and configured.

## Infrastructure

The scripts run only on the learner's machine, from a clone of the repo, with a local Python 3 interpreter. There is no server, no cloud service and no database. The C4 deployment diagram is [C4 Deployment](../03-c4-model/05-deployment.md).

## Build

Not applicable: there is no build step. The repo has no package manifest, no Dockerfile, no compose file and no CI workflow.

## Run

Each script runs on its own by its path, with a local Python 3 interpreter:

```
python3 Mid_Term/Lab_03/problem5_marks_to_grade.py
```

The command shows the form of the run (inferred). It was not executed during this documentation pass. Lab 02 Problem 1 of the manual gives python.org as the download page for the latest Python.

## Environments

Only the local environment exists. The repo has no preview, test or production environment.

## Configuration

| Environment variable | Purpose | Required |
|----------------------|---------|----------|
| None | The code reads no environment variables. | Not applicable |

Previous: [6. Runtime view](06-runtime-view.md). Next: [8. Crosscutting concepts](08-crosscutting-concepts.md).

**Evidence:** `README.md`, `.gitignore`, `Mid_Term/Lab_03/problem5_marks_to_grade.py`, `LAB PDF/Python_Lab_Manual_Fall_2026_27 .pdf`
