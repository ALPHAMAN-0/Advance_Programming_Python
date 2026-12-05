# 10. Quality Requirements

## Quality tree

```mermaid
flowchart TB
    Q["Quality"] --> Read["Readability"]
    Q --> Run["Runs on a plain install"]
    Q --> Correct["Matches the lab manual"]
    Read --> Read1["Simple constructs for beginners"]
    Run --> Run1["Each script runs with one command"]
    Correct --> Correct1["Output matches the problem text"]
```

## Quality scenarios

The expected outputs below come from reading the code. None was run during this documentation pass.

| ID | Scenario | Expected result (from reading the code) | Status |
|----|----------|------------------------------------------|--------|
| QS-01 | A learner runs a Lab 03 script with valid input on a plain Python 3 install. | The script prints its result and exits without an error. | Unverified |
| QS-02 | A student with marks 80, 80 and 80 is passed to the report. | `ID: 205, Name: Tania, Average: 80.00, Performance: Excellent` | Unverified |
| QS-03 | A student record has the mark 120. | `ID: 208, Name: Rafi, Error: Invalid mark 120` | Unverified |
| QS-04 | A learner types text where a number is asked. | The script stops with a `ValueError` traceback. No message explains the input problem. | Gap |
| QS-05 | A resource has quantity 0. | The line shows `Quantity: 0` and the resource appears in the unavailable list. | Unverified |

Previous: [9. Architecture decisions](09-architecture-decisions.md). Next: [11. Risks and technical debt](11-risks-and-technical-debt.md).
