# 6. Runtime view

This section shows the runtime behaviour. The repository has no long-running process. The scenarios below are taken from the code and the README.

## Scenario 1: compile and run one solution

A reader builds one file and runs it. This works only for files that have a `main()` function, which is 19 of the 67 files. Most files do not have one (risk R-02 in [§11](11-risks-and-technical-debt.md)).

```mermaid
sequenceDiagram
  participant Learner
  participant Shell as Terminal
  participant Gpp as "C++ Compiler (g++)"
  participant File as Solution Files

  Learner->>Shell: g++ -o solution with the file name
  Shell->>Gpp: compile the file
  Gpp->>File: read source and standard headers
  Gpp-->>Shell: executable named solution
  Learner->>Shell: run ./solution
  Shell->>File: start main
  File-->>Learner: printed example output
```

## Scenario 2: run the test program

The test program includes 46 solution files, calls their functions and counts the checks that pass. The steps come from the header of `tests/solutions_tests.cpp`. This document does not show a test result, because the test program was not run.

```mermaid
sequenceDiagram
  participant Maintainer
  participant Gpp as "C++ Compiler (g++)"
  participant Harness as Test Program
  participant Sol as Solution Files

  Maintainer->>Gpp: g++ -std=c++17 on the test program
  Gpp->>Harness: preprocess the file
  loop each included solution file
    Harness->>Sol: include inside its own namespace, main renamed
  end
  Gpp-->>Maintainer: test executable
  Maintainer->>Harness: run the test executable
  Harness->>Sol: call functions and compare results
  Harness-->>Maintainer: passed and total checks, FAIL lines on error
```

## Scenario 3: find a duplicate within k positions

This follows `checkDuplicatesWithinK` in `Array/EASY/Duplicate within k distance in an array.cpp`. It keeps a sliding window of the last k values in a hash set.

```mermaid
sequenceDiagram
  participant Caller
  participant Fn as checkDuplicatesWithinK
  participant Set as unordered_set

  Caller->>Fn: array and k
  loop each index i
    Fn->>Set: find arr at i
    alt value already in set
      Fn-->>Caller: true
    else value not in set
      Fn->>Set: insert arr at i
      Fn->>Set: erase arr at i minus k when i is k or more
    end
  end
  Fn-->>Caller: false when no duplicate is found
```

**Notable points**

- Scenario 3 has no input check on the array size: an empty array is not handled (risk R-08).
- The test program stops nothing on a failed check. It prints a `FAIL` line and counts the failure, then the program returns a non-zero status when any check failed.

**Evidence:** `README.md`, `tests/solutions_tests.cpp`, `Array/EASY/Duplicate within k distance in an array.cpp`
