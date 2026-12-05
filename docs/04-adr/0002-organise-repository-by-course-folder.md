---
status: accepted
date: 2024-12-01
decision-makers: project maintainers
---

# Organise the repository by course folder

## Context and Problem Statement

The repository collects material from several AIUB courses: PDFs, slides, drawings, CSV data, and Java or C++ programs. A reader who wants the material for one course needs to find it quickly. How should the top-level folders be arranged?

## Decision Drivers

* A reader finds all material for one course in one place.
* New subjects can be added without changing existing folders.

## Considered Options

* One top-level folder per course subject
* Group files by type (`pdf/`, `code/`, `slides/`)
* One repository per course

## Decision Outcome

Chosen option: "One top-level folder per course subject", because `README.md` already lists one folder per subject, and a reader finds one course in one folder with an index at the root.

### Consequences

* Good, because a reader finds one course in one folder, and `README.md` gives the index.
* Good, because a new subject is a new folder plus a line in `README.md`.
* Bad, because shared material, such as one lecture topic used in two courses, is stored twice or not at all.
* Bad, because folder names with spaces and symbols (for example `C#`) can cause problems with some tools.

### Confirmation

The root `README.md` lists one folder per subject, and every top-level course folder (`AIUB_COURSE/`, `AutoCAD/`, `C#/`, `DS Lab/`, `Lab Task/`, `Math/`, `OOAD/`, `OS/`, `SRE/`) matches an entry in that list. `ARCHITECTURE.md` states the same rule for new subjects.

## Pros and Cons of the Options

### Group files by type (`pdf/`, `code/`, `slides/`)

* Good, because all Java files are in one place (inferred).
* Bad, because a course is split across several folders.

### One repository per course

* Good, because each course can be shared or archived on its own.
* Bad, because more repositories to manage.
* Neutral, because the repository is one place for all study material (inferred reason for not choosing it).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `README.md`, `ARCHITECTURE.md`, `Lab Task/` (first subject folder, added 2024-12-01), `DS Lab/` (added 2025-05-16), `OS/` (added 2026-11-07). The original reasoning was not recorded; points marked (inferred) are reconstructed.
