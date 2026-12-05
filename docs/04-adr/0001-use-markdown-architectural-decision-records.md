---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this repository were not written down, so the reasons behind the folder layout, the build style and the test approach are hard to recover. Readers must infer them from the code. How should decisions be recorded so that they stay next to the code and are easy to review?

## Decision Drivers

* Decisions must be reviewable together with the code they shape.
* A new reader should find the reasons for the layout without asking.
* The records should be plain text that needs no tool to read (inferred).

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, changes in the same commit (or pull request) as the code, and has a known structure that records the options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

A change that alters the folder layout, the build style or the test approach comes with a new ADR in the same commit (or pull request). The [ADR index](README.md) lists every record, and [arc42 §9](../02-arc42/09-architecture-decisions.md) links each one.

## More Information

This record replaces the Nygard-format record `0001-record-architecture-decisions.md`, written on 2026-12-05. The decision, to keep the records in the repository, is unchanged. The format is now MADR 4.0. Decisions made before this record were backfilled from the code on 2026-12-05 and converted to MADR on 2026-12-06. See the [ADR index](README.md). MADR: https://adr.github.io/madr/
