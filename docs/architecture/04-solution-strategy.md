# 4. Solution Strategy

**Last updated:** 2026-12-05

The repository is organised as a course archive, not as an application. The
strategy below is what the repository shows. Each choice links to its decision
record in [§9](09-architecture-decisions.md).

| Choice | Why (as visible in the repo) | Decision |
|--------|------------------------------|----------|
| One folder per course subject | `README.md` and `ARCHITECTURE.md` describe each folder as an independent subject archive. | [ADR-0002](../adr/0002-organise-repository-by-course-folder.md) |
| No build system. Each program is one source file that is compiled by hand. | No manifests. Each code file has its own `main`. | [ADR-0003](../adr/0003-no-build-system-standalone-source-files.md) |
| Data structures written by hand in C++ | `DS Lab` files define their own `Node` structs and pointer logic instead of using STL containers. | [ADR-0004](../adr/0004-hand-written-data-structures-in-cpp.md) |
| Short Markdown notes at root, with tags and wiki-links | Root files such as `SRE.md` and `ARCHITECTURE.md` use YAML frontmatter and `[[wiki-link]]` syntax. | [ADR-0005](../adr/0005-obsidian-style-root-notes.md) |
| Original course binaries kept in git | Many PDF, PPTX, DWG and image files are committed. Only `node_modules` is ignored (`.gitignore`). | [ADR-0006](../adr/0006-commit-course-files-to-git.md) |
| Record decisions in this repository | The docs set uses ADRs in Nygard format. | [ADR-0001](../adr/0001-record-architecture-decisions.md) |

## Quality approach

- Clarity comes from one concept per file and short `main` functions. (Inferred.)
- Correctness is checked by running the programs by hand. No tests exist.
- There is no performance, scale or availability work, because nothing runs as a service.
