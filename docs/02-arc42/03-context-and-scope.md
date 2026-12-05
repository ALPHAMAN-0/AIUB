# 3. Context and scope

This section shows what the repository is connected to, and where its boundary lies.

## Business context

The repository is a personal archive of coursework. It holds lecture material, lab exercises and their solutions. There are no external customers, transactions or service levels. Its purpose is learning and reference (`README.md`).

| Partner | Sends to the repository | Gets back from the repository |
|---------|-------------------------|-------------------------------|
| Maintainer | Course files, lab solutions, notes, commits | Its own files, in git history |
| Reader (inferred: students, reviewers or instructors) | Requests to open files | Notes, handouts, source code to compile and run |

## Technical context

The repository is a set of files. Nothing calls it over a network. The programs run on a local computer with a C++ compiler or a JDK. The repository is shared on GitHub (inferred from the git history). The C4 view is in [Level 1: system context](../03-c4-model/01-system-context.md).

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Git commits | Git | Git over HTTPS to the git host (inferred) |
| Program input and output | Text typed in a console | Console (`cin` and `cout` in C++, `System.out` in Java) |
| Course files | PDF, PPTX, DOCX, DWG, JPEG, CSV, JSON, Markdown | Filesystem |

The Java programs print with `System.out`. The C++ programs read commands from the console only. No program reads a file or an environment variable.

## Data files

- `AIUB_COURSE/Offered_Course_Report.csv` is a data file. No code reads it. Its content is not described here.
- JSON files under `SRE/` (for example `SRE/SRE_chapter_1.json`) are study notes. No code reads them.

## Scope

- **Inside the repository:** course files, root notes, the eleven lab source files, and the `docs/` folder with these pages.
- **Outside the repository:** the C++ compiler and the Java JDK used to run the programs, and the git hosting service.

**Evidence:** `README.md`, `ARCHITECTURE.md`, `AIUB_COURSE/`, `SRE/`, `DS Lab/`, `Lab Task/`
