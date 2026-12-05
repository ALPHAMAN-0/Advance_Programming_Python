# Documentation

This folder documents the repo Advance_Programming_Python. The repo holds Python exercise solutions for the lab problems of CSC 4162 Programming in Python. Start with the root [README](../README.md) for the overview.

Last checked against the code: 2026-12-05.

## What is in this folder

| Folder or file | What it holds |
|----------------|---------------|
| [architecture/](architecture/README.md) | Architecture documentation in the 12-section arc42 template |
| [adr/](adr/README.md) | Architecture Decision Records, with the template in [adr/template.md](adr/template.md) |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix: each requirement, its design, code, tests and status |

## Docs as code

- Docs live in the repo, next to the code they describe.
- Docs are Markdown files. Diagrams are Mermaid, so they render on GitHub.
- A change to code and the docs that describe it goes in the same pull request.
- A new architectural decision gets a new ADR. Never rewrite an accepted ADR. Supersede it with a new ADR and mark the old one as superseded.
- Every new requirement gets a row in the traceability matrix.
- Paths in backticks must be real repo-relative paths.
