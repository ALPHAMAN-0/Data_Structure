# ADR-0005: The test program includes solution files

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
Each solution is a standalone file with its own `main()` and global names. The files cannot be linked into one library. The repository has no package manifest and no test framework. The test program `tests/solutions_tests.cpp` is the only test. Its header says that each solution is included unchanged, inside its own namespace, with its `main()` renamed by a macro.

## Decision
One program, `tests/solutions_tests.cpp`, includes 46 solution files. Each include is inside its own namespace. The test program renames each `main()` with a macro, calls the functions and counts the checks that pass with a `CHECK` macro. It is built with `g++ -std=c++17`.

## Alternatives Considered
### Alternative 1: A test framework such as Google Test or Catch2
- **Pros**: Standard reporting and test discovery.
- **Cons**: A dependency and a build file are needed.
- **Why not**: The repository has no dependencies (inferred).

### Alternative 2: One test program per solution file
- **Pros**: A failure is isolated to one file.
- **Cons**: 46 programs to build and run.
- **Why not**: The README gives one command for all the tests (observed). The cost of many programs is high (inferred).

### Alternative 3: Build all solutions into one library
- **Pros**: One object file for the tests.
- **Cons**: Each file has its own `main()` and global names, which clash.
- **Why not**: The clashes are visible in the code (observed).

## Consequences
### Positive
- No dependency. One command runs the tests. The tests run the code as written.

### Negative
- Each solution file must include only headers that the test program already lists. The includes happen inside namespaces, so a missing header can break the build. The test program's header says so.
- 21 of the 67 solution files are not included in the test program.

### Risks
- A global name clash or a missing header breaks the whole test build. One failing include stops all the tests (inferred).
- The test program was not run for this document. Its results are not confirmed here.
