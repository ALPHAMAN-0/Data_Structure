---
status: accepted
date: 2026-03-25
decision-makers: project maintainers
---

# Use C++ with the standard library only and no build system

## Context and Problem Statement

The repository holds C++ solutions to data structure problems. The [README](../../README.md) names a C++ compiler as the only prerequisite and gives `g++` commands for one solution and for the test program. The repository has no package manifest, no CMake file and no Makefile. How should the solutions be built so that a reader needs nothing beyond a compiler?

## Decision Drivers

* A reader can compile and run one solution with one command.
* No package to install and no external library to fetch (inferred).
* The test program needs no dependency beyond the C++17 flag.

## Considered Options

* C++ with the standard library only, one `g++` command per file
* A CMake project
* Python solutions
* C++ with third-party libraries such as Boost

## Decision Outcome

Chosen option: "C++ with the standard library only, one `g++` command per file", because the README gives this as the whole setup, and each file builds with one command.

### Consequences

* Good, because each file builds with one command and no setup beyond a compiler.
* Good, because the test program has no dependency.
* Bad, because the rule is not kept everywhere. One file includes a Boost header, three files include the GCC-only header `bits/stdc++.h`, and one file uses the GCC name `__gcd`. See risk R-10 in [arc42 §11](../02-arc42/11-risks-and-technical-debt.md).

### Confirmation

No manifest or build file exists at the repository root (`git ls-files` shows none). The non-standard includes were found by reading the solution files. No automated check enforces the rule; a continuous integration job that compiles each file would (see R-13).

## Pros and Cons of the Options

### A CMake project

* Good, because it is a standard way to build many targets.
* Bad, because it adds a tool to install, and one target per problem makes the list long (inferred).

### Python solutions

* Good, because the code is short and quick to run (inferred).
* Bad, because the README and the existing code are in C++ (observed).

### C++ with third-party libraries such as Boost

* Good, because ready-made helper types and functions are available (inferred).
* Bad, because the reader must install the library before building. Only one file uses Boost, and the README does not mention it (observed).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `README.md` (the `g++` commands, first added in commit `4195850` on 2026-03-25), `Hashing/Easy/Count maximum points on same line.cpp` (Boost header), `Hashing/Easy/Max Distance Between Two Occurrences.cpp` and `Array/EASY/Rearrange array such that even positioned are greater than odd.cpp` (`bits/stdc++.h`). The original reasoning was not recorded; points marked (inferred) are reconstructed. Related: [ADR-0003](0003-one-standalone-file-per-problem.md), [ADR-0005](0005-tests-include-solution-files.md).
