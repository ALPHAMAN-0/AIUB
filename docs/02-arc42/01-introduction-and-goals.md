# 1. Introduction and goals

This section states what the repository is for, what it contains and the quality goals that shape it.

## Requirements overview

The repository is a study archive. Its features, as listed in the [RTM](../05-rtm/README.md), are:

- Study material for each subject kept in one top-level folder (FR-01).
- A short root note for each subject, linking to its folder (FR-02).
- Data structure programs in C++: singly and doubly linked lists, conversion between them, an exam list and stack, a visa ticket queue, and a demo of a circular queue and a binary search tree (FR-03 to FR-08).
- Object-oriented programs in Java: accounts and students, a book with stock checks, two book subclasses with a discount rate, and an array of books (FR-09 to FR-12).
- Lab handouts kept next to their source files (FR-13), and lecture and reference files for each subject (FR-14, FR-15).

The full list, with status, is in the [requirements traceability matrix](../05-rtm/README.md).

## Quality goals

| Priority | Quality goal | Motivation |
|----------|--------------|------------|
| 1 | Portability | Each program is one file with its own `main` and needs only a standard compiler or JDK (NFR-01, NFR-02). The motivation is inferred from the code layout. |
| 2 | Security (privacy) | The repository is public, so it should hold no personal data or secrets (NFR-03, status Not implemented). The motivation is inferred; the repository does not state it. |
| 3 | Usability (findability) | A reader finds the material for one course in one folder with one note at the root (FR-01, FR-02). `README.md` states the subject organisation. |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Maintainer | Keeps the course material and the programs together and current |
| Reader (inferred: students, reviewers or instructors) | Finds the notes and runs the programs |
| Course instructor (inferred) | Reads the solutions for the course exercises |

No end user, service consumer or operator exists. The programs run on a local machine only.

**Evidence:** `README.md`, `ARCHITECTURE.md`, `DS Lab/`, `Lab Task/`, `docs/05-rtm/README.md`
