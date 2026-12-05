# 3. Context and Scope

**Last updated:** 2026-12-05

## Business context

The repository is a personal archive of coursework. It holds lecture material,
lab exercises and their solutions. There are no external customers, no
transactions and no service levels. Its purpose is learning and reference
(`README.md`).

| Partner | Input | Output |
|---------|-------|--------|
| Repository maintainer | Course files, lab solutions, notes | Commits to the repository |
| Reader (student, reviewer or instructor, inferred) | Opens files to read notes or code | Reads the material and runs the programs locally |

## Technical context

The repository is a set of files. Nothing calls it over a network. Programs run
on a local machine with a C++ or Java compiler. The repository itself is hosted
on GitHub as a public repository.

```mermaid
flowchart LR
    maintainer["Repository maintainer"]
    reader["Reader (inferred)"]
    repo["AIUB repository (files)"]
    gh["GitHub hosting"]
    cpp["Local C++ compiler (inferred)"]
    jdk["Local Java JDK (inferred)"]

    maintainer -->|"adds and edits files"| repo
    repo -->|"pushed to"| gh
    reader -->|"reads notes and code"| repo
    reader -->|"compiles and runs DS Lab files"| cpp
    reader -->|"compiles and runs Lab Task files"| jdk
```

## External interfaces

- No API, database, queue or external service is used by any file.
- The only file-format interfaces are the course file formats: PDF, PPTX, DOCX, DWG, JPEG, CSV and JSON.
- `AIUB_COURSE/Offered_Course_Report.csv` is a data file. No code reads it.
- `SRE/SRE_chapter_1.json`, `SRE/SRE_complete_content.json` and similar JSON files are notes. No code reads them.
