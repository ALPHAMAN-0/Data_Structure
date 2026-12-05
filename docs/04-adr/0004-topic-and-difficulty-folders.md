---
status: accepted
date: 2025-08-07
decision-makers: project maintainers
---

# Topic and difficulty folders

## Context and Problem Statement

The collection holds 67 solution files on two topics, Array and Hashing. The [README](../../README.md) groups them by topic and difficulty, and the layout must let a contributor place a new problem without guessing. How should the files be arranged in folders?

## Decision Drivers

* A reader can find a problem by its topic and its difficulty.
* A new problem has one obvious place.
* Folder names follow the problem titles, which may contain spaces.

## Considered Options

* Topic folder, then difficulty folder (`Array/EASY/`, `Hashing/Easy/`)
* One flat folder for all files
* Folders by technique, such as two pointers or hashing

## Decision Outcome

Chosen option: "Topic folder, then difficulty folder", because the README contents table uses this grouping, and it makes a new problem easy to place.

### Consequences

* Good, because each problem has a clear place, and the README table matches the folders.
* Good, because the layout is simple to browse on GitHub.
* Bad, because folder names are not consistent. Both `EASY` and `Easy` are used, and `Basic Array DS` has spaces.

### Confirmation

The folders in the repository are `Array/Basic Array DS/`, `Array/EASY/`, `Array/Medium/` and `Hashing/Easy/`, as `git ls-files` shows. A new topic follows the same pattern (see the steps in [arc42 §5](../02-arc42/05-building-block-view.md)). The layout is not checked automatically.

## Pros and Cons of the Options

### One flat folder for all files

* Good, because there is no nesting.
* Bad, because 67 files in one folder are hard to browse (inferred).

### Folders by technique

* Good, because problems are grouped by idea.
* Bad, because many problems use more than one technique, so a file would belong to several folders (inferred). The README gives the technique in a table column instead (observed).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: the `Hashing/Easy/` folder first appears in commit `f203b7e` on 2025-08-07, and `Array/EASY/` and `Array/Medium/` in 2025-08-07 as well; `README.md` (contents table). The original reasoning was not recorded; points marked (inferred) are reconstructed. Related: [ADR-0003](0003-one-standalone-file-per-problem.md).
