# Docs as Code: how this documentation is maintained

This documentation is treated like code. It lives in this repository next to the files it describes, is written in Markdown with Mermaid diagrams, is versioned by git, and changes in the same commit (or pull request) as the change it describes.

## Principles

1. **Same repository, same commit.** A change that alters structure, a decision or a requirement updates the docs in the same commit (or pull request).
2. **Plain text only.** Markdown for text, Mermaid for diagrams. No Word files and no images of diagrams that cannot be edited.
3. **Single source of truth.** Each fact lives in one place and is linked from elsewhere. Diagrams live in `03-c4-model/`; arc42 links to them instead of copying them.
4. **Decisions are history.** An accepted ADR is never rewritten. A new decision supersedes it.
5. **Traceable requirements.** Every requirement has an ID in the RTM, and that ID never changes or gets reused.
6. **Reviewed like code.** Docs changes get the same review as code changes.
7. **Truthful and current.** Docs describe the files as they are. Anything inferred is marked `(inferred)`. Outdated docs are a bug.
8. **No secrets and no personal data.** Docs name files and roles, never personal names, student IDs or secret values.

## Where things live

| Folder | Pillar | Contents |
|--------|--------|----------|
| [02-arc42](../02-arc42/README.md) | arc42 | The architecture in 12 sections |
| [03-c4-model](../03-c4-model/README.md) | C4 model | Context, container, component, code and deployment diagrams |
| [04-adr](../04-adr/README.md) | ADR (MADR) | One file per architectural decision |
| [05-rtm](../05-rtm/README.md) | RTM | Requirements traceability matrix |

## When the repository changes, update the docs

| Change in the repository | Update |
|--------------------------|--------|
| New course subject (a new top-level folder) | RTM: FR-01 and FR-02 rows. arc42 §5 and §3. C4 Level 2. Root note and a line in `README.md`. |
| New lab task or exercise file | RTM: a row or a path in an existing row. arc42 §5. C4 Level 3. |
| New or changed program behaviour | RTM: the requirement's status. arc42 §6 if it adds an important flow. |
| New build file, dependency or runtime | New ADR. arc42 §2, §4 and §7. C4 Level 2 and deployment. |
| Change to the layout rules in `ARCHITECTURE.md` | New ADR, or update of ADR-0002 and ADR-0003 (never rewrite an accepted ADR's decision). arc42 §4. |
| File with personal data or a secret added | Remove it from the repository first. Then arc42 §11, and RTM NFR-03. |
| New domain term | arc42 §12 glossary. |

## Workflow

1. Make the change to the files, and the affected docs (table above), in the same commit or pull request.
2. For an architectural decision, copy [`../04-adr/template.md`](../04-adr/template.md) to the next number, set `status: proposed`, and include it.
3. Review the change with the checklist below.
4. When the change is on `main`, the ADR status becomes `accepted`.

The owner commits straight to `main`. Where a pull request is needed, use one; otherwise the same commit carries the code change and its docs.

## Writing an ADR

- Write one when a decision is hard to reverse, affects structure or quality, or someone will later ask "why did we do it this way?".
- File name: `NNNN-short-title-in-kebab-case.md`, next free number, never reused.
- Use the MADR template. Keep it readable in about two minutes.
- Status flow: `proposed` → `accepted` (or `rejected`) → later `deprecated` or `superseded by ADR-NNNN`.
- Never edit the content of an accepted ADR. Write a new one and mark the old one superseded.
- Add the new ADR to the [ADR index](../04-adr/README.md) and to [arc42 §9](../02-arc42/09-architecture-decisions.md).

## Updating the RTM

- New requirement: a new row with the next free `FR-` or `NFR-` number.
- Fill Design (arc42 or ADR link), Implementation (repository paths) and Verification (test paths, or the plain words None (no automated test)).
- Status: `Implemented`, `Partial`, `Not implemented`, `Unverified` or `Removed`.
- Update the coverage summary and the gaps list.

## Diagrams

- Mermaid code blocks only, so diagrams render on GitHub and diff in reviews.
- Follow the C4 notation in [`../03-c4-model/README.md`](../03-c4-model/README.md): every box has a name, type, technology and one-line responsibility; every arrow has a label.
- Use the same names for the same things in every diagram and page.

## Style guide

- Plain English, short sentences, present tense.
- Relative links between docs files. Repository paths in backticks, for example `DS Lab/TicketManagement.cpp`.
- Mark anything not confirmed by the files as `(inferred)`.
- No secrets, personal names, private emails or phone numbers. Use roles.
- If a section does not apply, write `Not applicable:` and the reason.

## Review checklist (for every change)

- [ ] Docs affected by this change are updated (see the table above).
- [ ] A new decision has a new ADR; no accepted ADR was rewritten.
- [ ] New or changed requirements are in the RTM with their paths.
- [ ] Diagrams still match the files; names are consistent.
- [ ] All links work and all paths in the RTM exist.
- [ ] No secrets or personal data (check file names and comments too).

## Automated checks

Not set up yet. The repository runs no checks: there is no CI workflow and no build file. Optional tools that fit this setup:

| Check | Tool | Command |
|-------|------|---------|
| Markdown style | markdownlint-cli2 | `npx markdownlint-cli2 "docs/**/*.md"` |
| Broken links | lychee | `lychee docs/` |
| Diagram syntax | mermaid-cli | `npx -p @mermaid-js/mermaid-cli mmdc -i <file>.md -o <out>.md` |
| Leaked secrets | gitleaks | `gitleaks dir docs` |
