# Architecture Decision Records

This folder records the significant technical decisions of the AIUB study repository in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-06 |
| [0002](0002-organise-repository-by-course-folder.md) | Organise the repository by course folder | accepted | 2024-12-01 |
| [0003](0003-no-build-system-standalone-source-files.md) | No build system; standalone source files | accepted | 2024-12-01 |
| [0004](0004-hand-written-data-structures-in-cpp.md) | Hand-written data structures in C++ | accepted | 2025-05-16 |
| [0005](0005-obsidian-style-root-notes.md) | Obsidian-style root notes with tags and wiki-links | accepted | 2026-09-06 |
| [0006](0006-commit-course-files-to-git.md) | Commit course files to git | accepted | 2024-12-01 |

Dates for ADRs 0002 to 0006 are the earliest git evidence for each decision (backfilled on 2026-12-05, see each file's More Information section). ADR-0001 was rewritten in MADR format on 2026-12-06, replacing the 2026-12-05 Nygard-format record.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed`, and commit it in the same commit (or pull request) as the code change it describes.
3. Set `status: accepted` once the change is on `main`, and add a row to this table and to [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to `superseded by ADR-NNNN`. Do not edit the old ADR's content.
