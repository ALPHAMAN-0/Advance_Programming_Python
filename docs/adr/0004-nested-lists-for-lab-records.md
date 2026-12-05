# ADR-0004: Store lab records as nested lists

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

The Lab 05 manual says each resource has an ID, a name, a category and a quantity. Each student record has an ID, a name and marks from three assessments. The manual allows "a list or a list of dictionaries if dictionaries have already been covered". The sample data in both Lab 05 scripts is a list of lists. The functions read fields by position, for example `resource[3]` for the quantity.

## Decision

We store each resource and each student as a list with fixed positions. For a resource, index 0 is the ID, 1 the name, 2 the category and 3 the quantity. For a student, index 0 is the ID, 1 the name and 2 the list of marks.

## Alternatives Considered

### Alternative 1: List of dictionaries

- **Pros**: fields have names, for example `resource["quantity"]`.
- **Cons**: the manual allows it only when dictionaries are already covered. The Lab 05 topics list lists, indexing and loops.
- **Why not**: (inferred) the lab sequence did not cover dictionaries before this exercise.

### Alternative 2: Classes with attributes

- **Pros**: named fields and methods.
- **Cons**: classes are not among the Lab 05 topics.
- **Why not**: (inferred) classes do not appear in the lab topics.

## Consequences

### Positive

- The code matches the manual's sample data.
- The structure is simple for beginners to read.

### Negative

- Positional indexes such as `resource[3]` are hard to read.
- Changing the field order breaks every function that reads the record.

### Risks

- A wrong index gives wrong output and no error.
