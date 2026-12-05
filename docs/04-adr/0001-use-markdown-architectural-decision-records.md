---
status: accepted
date: 2026-12-06
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this repository were not written down, so the reasons behind the current layout are hard to recover. `ARCHITECTURE.md` describes the layout but not why it was chosen. How should decisions be recorded so they stay next to the files and are easy to review?

## Decision Drivers

* Records must live in the repository and change with the files they describe.
* Records must be readable as plain text, without special tools.
* The reasons for a choice matter as much as the choice itself.

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, is reviewed with the code, and has a standard structure that records options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the layout is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

The same commit (or pull request) as a change to the layout includes a new ADR. The [ADR index](README.md) lists every record, and each ADR file in `docs/04-adr/` appears in it.

## More Information

This record replaces the Nygard-format record `0001-record-architecture-decisions.md`, which the earlier run wrote on 2026-12-05. The decision itself is unchanged; only the format moved to MADR 4.0. Earlier decisions were backfilled from the code on 2026-12-05 and converted to MADR on 2026-12-06. Evidence: `ARCHITECTURE.md`, `README.md`. MADR: https://adr.github.io/madr/
