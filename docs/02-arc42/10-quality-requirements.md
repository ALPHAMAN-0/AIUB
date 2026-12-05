# 10. Quality requirements

This section turns the quality goals of [§1](01-introduction-and-goals.md) into a tree and into scenarios. The scenarios are targets, inferred from the purpose of the repository. The repository does not state them, and nothing measures them.

## Quality tree

```mermaid
flowchart LR
    Q["Quality"]
    Q --> P["Portability"]
    Q --> S["Security (privacy)"]
    Q --> U["Usability (findability)"]
    P --> QS01["QS-01 clarity of each file"]
    P --> QS02["QS-02 compiles alone"]
    S --> QS03["QS-03 no personal data"]
    U --> QS04["QS-04 one folder per subject"]
    Q --> T["Traceability"]
    T --> QS05["QS-05 RTM row per requirement"]
```

Each leaf is a scenario below. Portability is one characteristic in ISO 25010; the tree uses it for "runs on a standard toolchain".

## Quality scenarios

| ID | Quality | Scenario (source, stimulus, response) | Measure | Related requirement |
|----|---------|----------------------------------------|---------|---------------------|
| QS-01 | Portability (clarity) | A reader opens any `DS Lab` or `Lab Task` file and finds its data structure and its `main` in that file. | Met for all 11 code files (observed) | [NFR-01](../05-rtm/README.md#non-functional-requirements) |
| QS-02 | Portability | A reader compiles one code file with a GCC-style C++ compiler or a JDK, with no other repository file, and it builds. | Target not defined. The files were not compiled for this review. | [NFR-01](../05-rtm/README.md#non-functional-requirements), [NFR-02](../05-rtm/README.md#non-functional-requirements) |
| QS-03 | Security (privacy) | A reader clones the public repository and finds no full names, student IDs or local user paths in the code or file names. | Not met: at least one Java comment set, one C++ file name and one C++ comment hold such data. | [NFR-03](../05-rtm/README.md#non-functional-requirements) |
| QS-04 | Usability (findability) | A reader wants the material for one course and finds it in one folder with a note at the root. | Met for all subjects except `OS/`, which has no root note. | FR-01, FR-02 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-05 | Traceability | A new requirement gets a row in the RTM in the same commit (or pull request) as the change. | Process rule; not measurable from the repository. | Not applicable: process rule |

## Measures

- There are no performance, availability or capacity measures. Nothing runs as a service.
- There are no automated tests, so no coverage or pass rate exists.

**Evidence:** `DS Lab/`, `Lab Task/`, `README.md`, `ARCHITECTURE.md`, `docs/05-rtm/README.md`
