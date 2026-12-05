# ADR-0005: Obsidian-style root notes with tags and wiki-links

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is
unknown.

## Context
Eight short Markdown files sit at the root, one per subject (for example `DS_Lab.md`). Each is
about seven lines long. The two read in full (`DS_Lab.md` and `Lab_Task.md`) have YAML frontmatter
with `tags` and a link such as `- Back: [[ARCHITECTURE]]`. `ARCHITECTURE.md` also uses frontmatter
and wiki-links. `CLAUDE.md` does not.

## Decision
We keep one short note per subject at the root, with YAML frontmatter tags and `[[wiki-link]]`
links, so the notes work in Obsidian.

## Alternatives Considered
### Alternative 1: A plain `README.md` in each subject folder
- **Pros**: Renders on GitHub. Standard.
- **Cons**: Does not give a graph or links across subjects.
- **Why not**: (inferred) The notes are meant to link across subjects.

### Alternative 2: Normal Markdown links only
- **Pros**: Works on GitHub and in any editor.
- **Cons**: No frontmatter tags for Obsidian.
- **Why not**: (inferred) Wiki-links only help when the notes are read in Obsidian.

## Consequences
### Positive
- The notes give a quick index of the repository in Obsidian.

### Negative
- GitHub shows `[[...]]` as plain text, not as links.

### Risks
- The notes can drift from the folder content. See [§11](../architecture/11-risks-and-technical-debt.md), R-15.
