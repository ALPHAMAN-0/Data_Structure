# 2. Architecture constraints

## Technical constraints

| Constraint | Source |
|------------|--------|
| Solutions are C++ source files. | [README](../../README.md), `Array/` and `Hashing/` |
| The compiler is a C++ compiler. GCC 7 or later is recommended. | [README](../../README.md) prerequisites |
| The test program is built with `g++ -std=c++17`. | [README](../../README.md) "How to Use", header of `tests/solutions_tests.cpp` |
| There is no package manifest and no build system. No CMake, Makefile, package.json or similar file exists. | Repository listing, `ARCHITECTURE.md` section 1 |
| Solutions use the C++ standard library. Exceptions are listed in [risks](11-risks-and-technical-debt.md): three files include the GCC-only header bits/stdc++.h, one file includes a Boost header and one file uses the GCC name `__gcd`. | Reading of all solution files |
| There is no database, no network call and no external service. | Reading of all solution files |
| Input and output happen only in the `main()` demo functions, through `std::cout`. | Reading of all solution files |

## Organisational constraints

- There is no CI workflow, no contribution guide and no lint or format configuration in the repository.
- The tests are not run by any automated process in the repository. Someone must build and run them by hand.

## Convention constraints

- One problem per `.cpp` file. See [ADR-0003](../adr/0003-one-standalone-file-per-problem.md).
- Topic folder, then difficulty folder. See [ADR-0004](../adr/0004-topic-and-difficulty-folders.md).
- File names are problem titles. Spaces are allowed. Some names contain typos, such as `wiht` and `elemnts`. The names are kept as they are.
- Each file has a comment block with the problem, the approach and, most of the time, the time and space complexity.
- A solution file must include only the standard headers that the test program already includes. The test program includes each solution inside its own namespace, so a header that is missing from the list can break the build. See [ADR-0005](../adr/0005-tests-include-solution-files.md).
