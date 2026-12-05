# Architecture Decision Records

This folder records the significant technical decisions of the Data_Structure repository in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted. Most decisions were made before these records existed; their evidence is in the git history and the code, and each such record says so.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-cpp-standard-library-only.md) | Use C++ with the standard library only and no build system | accepted | 2026-03-25 |
| [0003](0003-one-standalone-file-per-problem.md) | One standalone file per problem | accepted | 2025-08-04 |
| [0004](0004-topic-and-difficulty-folders.md) | Topic and difficulty folders | accepted | 2025-08-07 |
| [0005](0005-tests-include-solution-files.md) | The test program includes solution files | accepted | 2026-11-25 |

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`. Never reuse a number.
2. Fill it in with `status: proposed`, and commit it with the code change (or in a pull request that contains the code change).
3. Set `status: accepted` when the change is merged. Add a row to this table and to [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to `superseded by ADR-NNNN`. Do not edit the old ADR's content.
