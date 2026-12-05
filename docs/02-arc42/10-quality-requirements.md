# 10. Quality requirements

This section turns the quality goals of [§1](01-introduction-and-goals.md) into scenarios that can be checked. The requirement IDs are in the [RTM](../05-rtm/README.md#non-functional-requirements).

## Quality tree

```mermaid
flowchart LR
  Quality["Quality"]
  Correctness["Correctness"]
  Learn["Learnability"]
  Self["Self-contained files"]
  Port["Portability"]
  Nav["Navigability"]
  QS01["QS-01"]
  QS02["QS-02"]
  QS03["QS-03"]
  QS04["QS-04"]
  QS05["QS-05"]

  Quality --> Correctness
  Quality --> Learn
  Quality --> Self
  Quality --> Port
  Quality --> Nav
  Correctness --> QS01
  Learn --> QS02
  Self --> QS03
  Port --> QS04
  Nav --> QS05
```

## Quality scenarios

"Measure" says how the scenario can be checked. "Current state" describes what the static reading found. No runtime measurement was made for this document.

| ID | Quality | Scenario | Measure | Current state | Related requirement |
|----|---------|----------|---------|---------------|---------------------|
| QS-01 | Correctness | A maintainer changes a solution that the test program covers. They build and run the test program with the command in [§7](07-deployment-view.md). | Passed and total checks; `FAIL` lines on error | The harness covers 46 of 67 files. It was not run for this document. | FR-09; NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-02 | Learnability | A reader opens an `EASY` file and reads the comment block at the top. | The comment states the problem, the approach and the complexity. | Most files do this. `Hashing/Easy/Remove minimum elemnts such that no common elements exist in two arrays.cpp` has no comment block. | FR-08; NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-03 | Self-contained files | A reader wants one solution. They compile that one file with `g++ -o solution` and run it. | The file builds into a program and prints output. | Holds only for the 19 files with a `main()`. | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-04 | Portability | A reader with a standard C++17 compiler on another system compiles any file. | The file builds with no change. | Not guaranteed. Three files include the GCC-only header `bits/stdc++.h`, one file includes a Boost header and one file uses `__gcd`. | NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-05 | Navigability | A contributor adds a new easy array problem. | The file goes to `Array/EASY/` with a problem-title name. | The layout supports this. See [ADR-0004](../04-adr/0004-topic-and-difficulty-folders.md). | FR-02 ([RTM](../05-rtm/README.md#functional-requirements)) |

**Evidence:** `tests/solutions_tests.cpp`, `README.md`, the solution files, `git ls-files`
