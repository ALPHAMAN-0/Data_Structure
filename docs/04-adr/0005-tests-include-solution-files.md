---
status: accepted
date: 2026-11-25
decision-makers: project maintainers
---

# The test program includes solution files

## Context and Problem Statement

Each solution is a standalone file with its own `main()` and global names, so the files cannot be linked into one library. The repository has no package manifest and no test framework. How can the solutions be tested with the code exactly as written?

## Decision Drivers

* The solution files should not change for testing.
* No dependency or test framework to install.
* One command should run the checks.

## Considered Options

* One test program that includes 46 solution files, each inside its own namespace, with its `main()` renamed
* A test framework such as Google Test or Catch2
* One test program per solution file
* Build all solutions into one library

## Decision Outcome

Chosen option: "One test program that includes 46 solution files, each inside its own namespace, with its `main()` renamed", because it needs no dependency, one command runs the checks, and the tests run the code as written.

### Consequences

* Good, because there is no dependency, and one command runs the tests.
* Good, because the tests exercise the solution files unchanged.
* Bad, because each solution file must include only headers that the test program already lists. A missing header can break the whole test build.
* Bad, because 21 of the 67 solution files are not included in the test program (risk R-12 in [arc42 §11](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

`tests/solutions_tests.cpp` contains 46 `#include` lines for solution files, each inside a namespace, and `#define main solutionDemoMain` renames the demo `main()` functions. The `CHECK` macro counts the checks, and the program prints the passed total. The README gives the `g++ -std=c++17` command. This documentation set did not build or run the program.

## Pros and Cons of the Options

### A test framework such as Google Test or Catch2

* Good, because it gives standard reporting and test discovery.
* Bad, because a dependency and a build file are needed (inferred).

### One test program per solution file

* Good, because a failure is isolated to one file.
* Bad, because 46 programs must be built and run (inferred).

### Build all solutions into one library

* Good, because there is one object file for the tests.
* Bad, because each file has its own `main()` and global names, which clash (observed in `reverse`, `merge`, `sort` and `partition`).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `tests/solutions_tests.cpp` (first added in commit `54faf11` on 2026-11-25), `README.md` (test command). The original reasoning was not recorded; points marked (inferred) are reconstructed. Related: [ADR-0002](0002-cpp-standard-library-only.md), [ADR-0003](0003-one-standalone-file-per-problem.md).
