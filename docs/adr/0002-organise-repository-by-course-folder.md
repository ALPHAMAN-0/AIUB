# ADR-0002: Organise the repository by course folder

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is
unknown.

## Context
The repository collects material from several AIUB courses. The files are PDFs, slides,
drawings, CSV and Java or C++ programs. `README.md` lists one folder per subject. `ARCHITECTURE.md`
says each folder is "an independent, self-contained subject archive". Each folder is named
after its course.

## Decision
We keep one top-level folder per course subject. Each folder holds that course's material and code.

## Alternatives Considered
### Alternative 1: Group files by type (`pdf/`, `code/`, `slides/`)
- **Pros**: Easy to find all Java files.
- **Cons**: A course is split across several folders.
- **Why not**: (inferred) The layout follows how the material is used, which is by course.

### Alternative 2: One repository per course
- **Pros**: Each course can be shared or archived on its own.
- **Cons**: More repositories to manage.
- **Why not**: (inferred) The repository is one place for all study material.

## Consequences
### Positive
- A reader finds one course in one folder. `README.md` gives the index.
- New subjects are added as a new folder and a line in `README.md`.

### Negative
- Shared material, such as the same lecture topic in two courses, is stored twice or not at all.

### Risks
- Folder names with spaces and symbols (for example `C#`) can cause problems with some tools.
