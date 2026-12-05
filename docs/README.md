# AIUB Repository Docs

**Last updated:** 2026-12-05

This folder documents the AIUB repository. The repository is a collection of
university course material. Most files are PDFs, slides and drawings. The
source code is a set of small standalone C++ and Java lab programs.

## What is in this folder

| Folder or file | Holds |
|----------------|-------|
| [architecture/README.md](architecture/README.md) | arc42 architecture documentation, split into 12 sections |
| [adr/README.md](adr/README.md) | Architecture Decision Records (ADRs) and the ADR template |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix (RTM) |

## Start here

1. Read [architecture/01-introduction-and-goals.md](architecture/01-introduction-and-goals.md) for the purpose of the repository.
2. Read [architecture/05-building-block-view.md](architecture/05-building-block-view.md) for the course folders and the code files.
3. Read [adr/README.md](adr/README.md) for the decisions behind the layout.
4. Check [requirements/traceability-matrix.md](requirements/traceability-matrix.md) for what is implemented and what is missing.

## Docs as code

These rules apply to every change in this repository.

- The docs live in the repository next to the code.
- The docs are Markdown. Diagrams use Mermaid.
- A change to the code and the docs that describe it go in the same pull request.
- A new architectural decision gets a new ADR. An accepted ADR is never rewritten. To change a decision, write a new ADR that supersedes it and update the status of the old one.
- Every new requirement gets a row in the RTM.
- Personal data and secrets never go into the docs or the code. Use placeholders.
