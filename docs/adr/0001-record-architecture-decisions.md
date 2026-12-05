# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is
unknown; 2026-12-05 is the date this record was written.

## Context
The repository holds course material and about a dozen small programs. Several choices
shape it: the folder layout, the lack of a build system, the hand-written data structures and
the way notes are linked. None of these choices is written down in one place. The root
`ARCHITECTURE.md` describes the layout but not the reasons for it.

## Decision
We record architecture decisions as numbered ADRs in `docs/adr`, in the Nygard format.

## Alternatives Considered
### Alternative 1: Keep decisions only in `ARCHITECTURE.md`
- **Pros**: One file. Already exists at the root.
- **Cons**: It describes the layout, not the reasons. It has no status or history.
- **Why not**: It cannot show when a decision changes. (inferred)

### Alternative 2: Use a wiki outside the repository
- **Pros**: Easy to edit in a browser.
- **Cons**: Not reviewed with code changes. Can drift from the repository. (inferred)
- **Why not**: The repository is the single place that holds the docs. (inferred)

## Consequences
### Positive
- Decisions sit next to the code and the docs, and change in the same pull request.
- Each decision has a status and can be superseded.

### Negative
- Writing an ADR takes time for a small repository.

### Risks
- ADRs can be left out of date if nobody adds a new one when a decision changes.
