# 10. Quality Requirements

This section lists the quality scenarios for the scripts, with the quality they test and the requirement they relate to.

## Quality tree

```mermaid
flowchart LR
    Q["Quality"] --> Port["Portability"]
    Q --> Func["Functional suitability"]
    Q --> Rel["Reliability"]
    Q --> Maint["Maintainability"]
    Port --> QS01["QS-01"]
    Func --> QS02["QS-02, QS-03, QS-05"]
    Rel --> QS04["QS-04"]
    Maint --> NoScen["No scenario yet"]
```

## Quality scenarios

The expected results below were read from the code. None was run during this documentation pass, so every status is Unverified except QS-04, which is a known gap. The requirement IDs link to the [RTM](../05-rtm/README.md).

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Portability | A learner runs one Lab 03 script with valid input on a plain Python 3 install. | Target not defined. Expected from the code: the script prints its result and exits without an error. | [NFR-02](../05-rtm/README.md#non-functional-requirements) |
| QS-02 | Functional suitability | A student record with the marks 80, 80 and 80 is passed to the report. | Target not defined. Expected line: `ID: <id>, Name: <name>, Average: 80.00, Performance: Excellent`. | [FR-14](../05-rtm/README.md#functional-requirements) |
| QS-03 | Functional suitability | A student record has the mark 120. | Target not defined. Expected line: `ID: <id>, Name: <name>, Error: Invalid mark 120`. | [FR-14](../05-rtm/README.md#functional-requirements) |
| QS-04 | Reliability | A learner types text where a number is asked. | Target not defined. Today the script stops with a `ValueError` traceback, and no message explains the input problem. Gap. | None: no NFR is stated for input errors (see [R-02](11-risks-and-technical-debt.md)) |
| QS-05 | Functional suitability | A resource has quantity 0. | Target not defined. Expected: the line shows `Quantity: 0` and the resource appears in the unavailable list. | [FR-13](../05-rtm/README.md#functional-requirements) |

Previous: [9. Architecture decisions](09-architecture-decisions.md). Next: [11. Risks and technical debt](11-risks-and-technical-debt.md).

**Evidence:** `Mid_Term/Lab_03/problem1_swap_two_variables.py`, `Mid_Term/Lab_05/problem1_campus_resource_tracker.py`, `Mid_Term/Lab_05/problem2_student_marks_investigator.py`
