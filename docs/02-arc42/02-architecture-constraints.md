# 2. Architecture constraints

These constraints limit the design. Each one has a source in the repository.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Solutions are C++ source files. | [README](../../README.md) and the folders `Array/` and `Hashing/` |
| The compiler is a C++ compiler. GCC 7 or later is recommended. | [README](../../README.md) prerequisites |
| The test program is built with `g++ -std=c++17`. | [README](../../README.md) "How to Use", header of `tests/solutions_tests.cpp` |
| There is no package manifest and no build system. No CMake, Makefile, `package.json` or similar file exists. | Repository listing; [ADR-0002](../04-adr/0002-cpp-standard-library-only.md) |
| Solutions use the C++ standard library. Exceptions: three files include the GCC-only header `bits/stdc++.h`, one file includes a Boost header and one file uses the GCC name `__gcd`. | Reading of all solution files; risk R-10 |
| There is no database, no network call and no external service. | Reading of all solution files |
| Input and output happen only in the `main()` demo functions, through `std::cout`. | Reading of all solution files |

## Organisational constraints

- There is no CI workflow, no contribution guide and no lint or format configuration in the repository.
- The tests are not run by any automated process in the repository. Someone must build and run them by hand.

## Convention constraints

| Convention | Background / evidence |
|------------|-----------------------|
| One problem per `.cpp` file. | [ADR-0003](../04-adr/0003-one-standalone-file-per-problem.md) |
| Topic folder, then difficulty folder. | [ADR-0004](../04-adr/0004-topic-and-difficulty-folders.md) |
| File names are problem titles. Spaces are allowed. Some names contain typos, such as `wiht` and `elemnts`. The names are kept as they are. | `git ls-files` |
| Each file has a comment block with the problem, the approach and, most of the time, the time and space complexity. | Reading of the files; no formatter enforces it |
| A solution file must include only standard headers that the test program already includes. The test program includes each solution inside its own namespace, so a header missing from the list can break the build. | [ADR-0005](../04-adr/0005-tests-include-solution-files.md) |
| Function and class names are the ones the test program calls. Changing a name breaks the test program. | `tests/solutions_tests.cpp` |

**Evidence:** `README.md`, `tests/solutions_tests.cpp`, `git ls-files`, the solution files in `Array/` and `Hashing/Easy/`
