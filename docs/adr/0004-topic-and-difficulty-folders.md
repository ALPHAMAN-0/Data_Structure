# ADR-0004: Topic and difficulty folders

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The collection has two topics, Array and Hashing. Array is split into three difficulty folders: `Basic Array DS`, `EASY` and `Medium`. Hashing has one folder, `Easy`. The [README](../../README.md) contents table and the root `ARCHITECTURE.md` describe this layout. File names are problem titles, with spaces allowed.

## Decision
The top-level folder is the topic. Under each topic, a folder holds each difficulty level. Each file is named after its problem title.

## Alternatives Considered
### Alternative 1: One flat folder for all files
- **Pros**: No nesting.
- **Cons**: 67 files in one folder are hard to browse.
- **Why not**: The README groups problems by topic and difficulty (observed).

### Alternative 2: Folders by technique, such as two pointers or hashing
- **Pros**: Groups problems by idea.
- **Cons**: Many problems use more than one technique, so a file would need to be in several folders.
- **Why not**: The README gives the technique in a table column instead (observed). Folders by technique are not used (inferred).

## Consequences
### Positive
- A new problem has a clear place. `ARCHITECTURE.md` section 7 lists the steps.

### Negative
- Folder names are not consistent. Both `EASY` and `Easy` are used, and `Basic Array DS` has spaces.

### Risks
- Names with spaces and special characters need quoting in shell commands. The README quotes them in its examples.
