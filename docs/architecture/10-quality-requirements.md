# 10. Quality Requirements

**Last updated:** 2026-12-05

## Quality tree

- **Clarity**
  - Each exercise is readable on its own
  - Operations have clear names (`InsertIntoLast`, `sellQuantity`)
- **Self-containment**
  - Each source file has its own `main`
  - No file needs a build tool or another project file
- **Organisation**
  - One folder per subject
  - Exercises follow the course task numbering
- **Privacy**
  - No personal identifiers in code, comments or file names
  - No secrets in the repository
- **Traceability**
  - Requirements map to design, code and tests (see the [RTM](../requirements/traceability-matrix.md))

## Quality scenarios

The scenarios below are targets. They are inferred from the repository's
purpose. The repository does not state them, and nothing in it measures them.

| ID | Quality | Scenario | Status |
|----|---------|----------|--------|
| QS-01 | Clarity | A reader opens any `DS Lab` or `Lab Task` file and finds the data structure and its `main` in that file. | Met for all 11 code files (observed). |
| QS-02 | Self-containment | A reader compiles one code file with a GCC-style C++ compiler or a JDK, with no other repository file, and it builds. | Unverified. The files were not compiled for this review. |
| QS-03 | Privacy | A reader clones the public repository and finds no full names, student IDs or local user paths in the code. | Not met. See [§11](11-risks-and-technical-debt.md). |
| QS-04 | Organisation | A reader wants the material for one course and finds it in one folder with a note at the root. | Met for all subjects except `OS`, which has no root note. |
| QS-05 | Traceability | A new requirement gets a row in the RTM in the same pull request. | Process rule. Not measurable from the repository. |

## Measures

- There are no performance, availability or capacity measures. Nothing runs as a service.
- There are no automated tests, so no coverage or pass rate exists.
