# 10. Quality requirements

## Quality tree

```mermaid
flowchart TD
  Quality["Quality"]
  Correctness["Correctness"]
  Learn["Learnability"]
  Self["Self-contained files"]
  Nav["Easy to find"]
  Port["Portability"]

  Quality --> Correctness
  Quality --> Learn
  Quality --> Self
  Quality --> Nav
  Quality --> Port
```

## Quality scenarios

"Measure" says how the scenario can be checked. "Current state" describes what the static reading found. No runtime measurement was made for this document.

| ID | Quality | Scenario | Measure | Current state |
|----|---------|----------|---------|---------------|
| QS-01 | Correctness | A maintainer changes a solution that the test program covers. They build and run the test program with the command in [deployment](07-deployment-view.md). | Passed and total checks; `FAIL` lines on error | The harness covers 46 of 67 files. It was not run for this document. |
| QS-02 | Learnability | A reader opens an `EASY` file and reads the comment block at the top. | The comment states the problem, the approach and the complexity. | Most files do this. `Hashing/Easy/Remove minimum elemnts such that no common elements exist in two arrays.cpp` has no comment block. |
| QS-03 | Self-contained files | A reader wants one solution. They compile that one file with `g++ -o solution` and run it. | The file builds into a program and prints output. | Holds only for files with a `main()`. 19 of 67 files have one. |
| QS-04 | Portability | A reader with a standard C++17 compiler on another system compiles any file. | The file builds with no change. | Not guaranteed. Three files include the GCC-only header bits/stdc++.h, one file includes a Boost header and one file uses `__gcd`. |
| QS-05 | Navigability | A contributor adds a new easy array problem. | The file goes to `Array/EASY/` with a problem-title name. | The layout supports this. See [ADR-0004](../adr/0004-topic-and-difficulty-folders.md). |

The requirements behind these scenarios are in the [traceability matrix](../requirements/traceability-matrix.md).
