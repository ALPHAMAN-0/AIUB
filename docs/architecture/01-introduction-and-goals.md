# 1. Introduction and Goals

**Last updated:** 2026-12-05

## Purpose

The repository stores university coursework and study material for several
AIUB courses. Each top-level folder is one subject. The README describes the
repository as "academic materials, assignments, lab work, and study resources"
for "educational and personal learning purposes" (`README.md`).

## Key contents

- Lecture slides, notes and study guides as PDF, PPTX and DOCX files (per subject folder).
- AutoCAD drawings as DWG files (`AutoCAD`).
- Data Structures lab programs in C++ (`DS Lab`), 6 files.
- Object-oriented Java lab tasks 1 to 5, with handouts (`Lab Task`), 5 Java files.
- A CSV course report (`AIUB_COURSE/Offered_Course_Report.csv`). Its content is not described here.
- Short Markdown notes per subject at the repository root (for example `DS_Lab.md`).

The repository has 110 files in total. Eleven of them are source code.

## Top quality goals

1. **Clarity of exercises.** Each lab program is short and readable on its own. (Inferred from the code style, see [§10](10-quality-requirements.md).)
2. **Self-contained programs.** Each source file has its own `main` and needs no other project file. (Observed: every code file has its own entry point, see [§5](05-building-block-view.md).)
3. **Organised by subject.** A reader can find the material for one course in one folder. (From `README.md`.)
4. **No personal data or secrets in the repository.** This is a goal inferred from the review of this docs set. It is not stated in the repository. See [§11](11-risks-and-technical-debt.md).

## Stakeholders

| Stakeholder | Interest |
|-------------|----------|
| Repository maintainer | Keeps the course material and code together and up to date. |
| Course instructors and reviewers (inferred) | Read and mark the lab solutions. |
| Other students or readers (inferred) | Read the notes and the example programs. |

No end users, service consumers or operators exist. The programs run on a
local machine only.
