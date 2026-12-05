---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

The repo holds Python lab exercises. Several choices shape it: the language and its standard library, the folder layout, the way records are stored, and the console-only interface. None of these choices is written down in the repo, so a new reader must read every file to see why they were made. Decisions that are not recorded are easy to change by accident. How should decisions be recorded so they stay next to the code and are easy to review?

## Decision Drivers

* Decisions must stay in the repo, next to the code they describe (inferred)
* Records must be plain Markdown that renders on GitHub
* A record must show the options that were considered, not only the result

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* Keep decisions only in the root README
* A wiki page outside the repository

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, changes in the same commit (or pull request) as the code change, and has a known structure that records options and trade-offs.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new readers can see why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

A change that alters the structure or a decision adds a new ADR in the same commit (or pull request) as the code change. The [ADR index](README.md) lists every record. No automated check exists (inferred); the review checklist in the [Docs as Code guide](../01-docs-as-code/README.md) is the control.

## Pros and Cons of the Options

### Nygard-style ADRs

* Good, because a record is short: title, status, context, decision and consequences (inferred).
* Bad, because it has no standard place for the options that were considered (inferred).

### Keep decisions only in the root README

* Good, because there is one file and no extra folder.
* Bad, because the root README is a short overview with one diagram, so decisions would mix with usage notes (inferred).

### A wiki page outside the repository

* Good, because it is easy to edit in a browser.
* Bad, because it is not stored with the code and is not reviewed with code changes (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: git commit `fc1db56` (2026-12-05), which added `docs/`, and the earlier record `docs/adr/0001-record-architecture-decisions.md` in the older layout. This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed.

The first record of this decision is dated by its first git evidence. Nothing earlier in the history shows a decision about records, so the date stays 2026-12-05.
