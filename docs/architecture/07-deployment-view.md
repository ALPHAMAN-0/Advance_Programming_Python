# 7. Deployment View

## How it is built

Not applicable: there is no build step. The repo has no package manifest, no Dockerfile, no compose file, no CI workflow and no hosting configuration.

## How it is run

Each script runs on its own with a local Python 3 interpreter. Lab 02 Problem 1 of the manual gives python.org as the download page.

```
python3 Mid_Term/Lab_03/problem5_marks_to_grade.py
```

The command above shows the form of the run. It was not executed during this documentation pass.

```mermaid
flowchart LR
    Clone["Clone of the repo"] --> Py["Local Python 3 interpreter"]
    Py --> Run["Run one script by its path"]
    Run --> Console["Console output"]
```

## Environment variables

None. The code reads no environment variables.

## Hosting and infrastructure

Not applicable: the scripts run only on the learner's machine. There is no server, no cloud service and no database.

Previous: [6. Runtime view](06-runtime-view.md). Next: [8. Crosscutting concepts](08-crosscutting-concepts.md).
