# 3. Context and scope

This section says who uses the collection, what goes in and out of it, and what lies outside it.

## Business context

The repository gives readers working solutions to data structure problems. It has no users, accounts or transactions.

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Learner (reader) | Compiles and runs a solution, or reads the code | Solution code, a comment that explains the approach, printed output from `main()` |
| Maintainer | Adds or edits problem files, runs the test program | Test output with the count of passed checks, and any `FAIL` lines |

**In scope:** solutions for the listed problems, their comments, the test program and the repository notes.

**Out of scope:** running services, data storage, user accounts, and any problem that is not in the repository.

## Technical context

The diagram of the whole system is in [C4 Level 1: System context](../03-c4-model/01-system-context.md).

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Compiler command line | `g++` commands from the [README](../../README.md) | Terminal |
| Standard output | Text printed by `main()` in each demo | Terminal |
| C++ function calls | Functions with `vector<int>`, `int` or `int[]` parameters. The test program calls them directly. | In-process |
| Test output | A line with passed and total checks. Failed checks print `FAIL line` on standard error. | Terminal |
| Source repository | `git clone` over HTTPS, from the [README](../../README.md) | GitHub |

No external system is used by the code. No environment variables are read.

## Scope

- **Inside the system:** the 67 solution files, the test program, and the notes and docs in the repository root and in `docs/`.
- **Outside the system:** the C++ compiler, the standard library and the git hosting service, which the reader uses. Problems that are not in the repository are not covered.

**Evidence:** `README.md`, `tests/solutions_tests.cpp`, `git ls-files`
