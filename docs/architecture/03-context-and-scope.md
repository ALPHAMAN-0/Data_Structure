# 3. Context and scope

## Business context

The repository gives readers working solutions to data structure problems. It has no users, accounts or transactions.

| Partner | Gives | Gets |
|---------|-------|------|
| Reader or learner | Compiles and runs a solution, or reads the code | Solution code, a comment that explains the approach, printed output from `main()` |
| Maintainer | Adds or edits problem files, runs the test program | Test output with the count of passed checks and any `FAIL` lines |

**In scope:** solutions for the listed problems, their comments, the test program and the repository notes.

**Out of scope:** running services, data storage, user accounts, and any problem that is not in the repository.

## Technical context

```mermaid
flowchart LR
  Reader["Reader or maintainer"]
  Repo["Repository files"]
  Gpp["g++ with C++ standard library"]
  Harness["Test program tests solutions_tests.cpp"]
  Out["Terminal output"]

  Reader -->|"reads and edits"| Repo
  Reader -->|"runs compile command"| Gpp
  Repo -->|"source files"| Gpp
  Gpp -->|"builds program"| Out
  Repo -->|"contains"| Harness
  Harness -->|"includes solution files"| Repo
  Gpp -->|"builds and runs tests"| Harness
```

## External interfaces

| Interface | Direction | Form |
|-----------|-----------|------|
| Compiler command line | In | `g++` commands from the [README](../../README.md) |
| Standard output | Out | Values printed by `main()` in each demo |
| C++ function calls | In | Functions with `vector<int>`, `int` or `int[]` parameters. The test program calls them directly. |
| Test output | Out | A line with passed and total checks. Failed checks print `FAIL line` on standard error. |

No external system is used. No environment variables are read.
