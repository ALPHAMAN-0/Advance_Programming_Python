# C4 Deployment: where the scripts run

This supplementary diagram shows where the scripts run. The repo has no hosting, no server and no build. The scripts run only on the learner's machine, from a clone of the repo, with a local Python 3 interpreter.

```mermaid
flowchart TB
    subgraph laptop ["Learner's computer [Deployment node: desktop or laptop]"]
        py["<b>Python 3 interpreter</b><br/>[Runtime: local install]<br/>Runs one script by its path"]
        scripts["<b>Lab Scripts</b><br/>[Container instances: Lab 02 to Lab 05 Scripts]<br/>Files in the cloned repo"]
    end

    py -->|"Runs a script using<br/>[local process]"| scripts

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class scripts c4container
    class py c4external
    style laptop fill:none,stroke:#444444
```

## Notes

- **Production hosting:** none. The repo has no `Dockerfile`, compose file, hosting configuration or CI workflow.
- **Run form:** `python3 Mid_Term/Lab_03/problem5_marks_to_grade.py` (inferred: the standard way to run one Python 3 script). It was not run during this documentation pass.
- **Network:** none. The scripts make no network call.

Evidence: `README.md`, `.gitignore`, `Mid_Term/Lab_03/problem5_marks_to_grade.py`
