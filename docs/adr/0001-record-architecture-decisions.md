# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The decision to keep records was made when this docs set was started. The original decision date is unknown.

## Context
The repository has a README and a few short notes in its root. The reasons behind the layout and the build style are not written down anywhere. Readers must infer them from the code. Decisions made in a pull request can be lost, and docs kept outside the repository drift from the code.

## Decision
We record architecture decisions as ADRs in `docs/adr/`. Each record is one Markdown file, numbered in order, in the Nygard format.

## Alternatives Considered
### Alternative 1: Keep decisions in the README only
- **Pros**: One file to read. No new folder.
- **Cons**: The README explains usage. Decision reasons would mix with usage notes and would be hard to find and update.
- **Why not**: The README already describes how to build and run solutions (inferred).

### Alternative 2: Keep decisions in an external wiki
- **Pros**: Easy to edit in a browser.
- **Cons**: Changes are not reviewed with the code. The wiki can drift from the repository.
- **Why not**: The docs-as-code rule keeps docs in the repository, next to the code (inferred from the rule set in `docs/README.md`).

## Consequences
### Positive
- Decisions are reviewed in the same pull request as the code they describe.
- New readers can find the reasons for the layout and the build style.

### Negative
- Each new decision needs a new file and an index row.

### Risks
- Records go stale if nobody updates them. The rules in `docs/README.md` and the RTM rule reduce this risk.
