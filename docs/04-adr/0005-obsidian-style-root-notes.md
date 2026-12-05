---
status: accepted
date: 2026-09-06
decision-makers: project maintainers
---

# Obsidian-style root notes with tags and wiki-links

## Context and Problem Statement

Eight short Markdown notes sit at the repository root, one per subject (for example `DS_Lab.md`). Each has a few lines, and the notes link to each other and to `ARCHITECTURE.md`. How should these notes be written so they show the repository structure and its links?

## Decision Drivers

* The notes should link across subjects.
* The notes should show tags for each subject.

## Considered Options

* One short note per subject at the root, with YAML front matter and `[[wiki-link]]` links
* A plain `README.md` in each subject folder
* Normal Markdown links only

## Decision Outcome

Chosen option: "One short note per subject at the root, with YAML front matter and `[[wiki-link]]` links", because the notes are meant to link across subjects and to work as an index in Obsidian.

### Consequences

* Good, because the notes give a quick index of the repository in Obsidian.
* Bad, because GitHub shows `[[...]]` as plain text, not as links.
* Bad, because the notes can drift from the folder content. See [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-15.

### Confirmation

Each root note (`AIUB_COURSE.md`, `AutoCAD.md`, `CSharp.md`, `DS_Lab.md`, `Lab_Task.md`, `Math.md`, `OOAD.md`, `SRE.md`) starts with YAML front matter and has a `Back:` link to `[[ARCHITECTURE]]`. No check enforces this.

## Pros and Cons of the Options

### A plain `README.md` in each subject folder

* Good, because it renders on GitHub and is the standard.
* Bad, because it gives no graph or links across subjects (inferred reason for not choosing it).

### Normal Markdown links only

* Good, because it works on GitHub and in any editor.
* Bad, because it has no front matter tags for Obsidian (inferred reason for not choosing it).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `DS_Lab.md`, `Lab_Task.md`, `ARCHITECTURE.md`, `CLAUDE.md`; these were first committed on 2026-09-06 (commit `6134a9f`). The original reasoning was not recorded; points marked (inferred) are reconstructed.
