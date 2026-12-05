# ADR-0001: Record architecture decisions

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown. No file in the repo shows when the decision was made.

## Context

The repo holds Python lab exercises. Several choices shape it: the language and its standard library, the folder layout, the way records are stored, and the console-only interface. None of these choices is written down in the repo. A new reader cannot see why they were made without reading every file. Decisions that are not recorded are easy to change by accident.

## Decision

We record architecture decisions as short Markdown files in `docs/adr/`. Each file has a number, and it follows the format in `docs/adr/template.md`. We keep ADRs in this repo so they change in the same pull request as the code.

## Alternatives Considered

### Alternative 1: Keep decisions only in the root README

- **Pros**: one file and no extra folder.
- **Cons**: the root `README.md` is a short overview with one diagram. Decisions would mix with usage notes.
- **Why not**: (inferred) the root README is meant as a short overview only.

### Alternative 2: Keep decisions in a wiki or issue tracker

- **Pros**: easy to edit in a browser.
- **Cons**: not stored in the repo, and not reviewed with code changes.
- **Why not**: (inferred) the docs-as-code rules keep docs in the same pull request as the code.

## Consequences

### Positive

- The reasons behind the main choices are visible to readers.
- New decisions go through the same review as the code.

### Negative

- Someone must write an ADR for each new decision.

### Risks

- ADRs written after the fact may miss the original reasons. That is why ADRs 0002 to 0005 are marked as backfilled.
