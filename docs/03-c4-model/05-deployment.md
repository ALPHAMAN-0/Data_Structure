# C4 deployment: where the files are built and run

This supplementary diagram shows how the collection reaches a reader and where it is built. The repository has no hosting target, no server and no CI workflow, so the only run environment visible in the repository is the developer's own machine. Production hosting is unknown: there is none to document.

```mermaid
flowchart TB
    subgraph github ["GitHub [Deployment node: git hosting]"]
        repo["<b>Repository</b><br/>[Container: git repository]<br/>Holds the solution files and the test program"]
    end
    subgraph machine ["Developer machine [Deployment node: local C++ toolchain]"]
        gppI["<b>C++ Compiler (g++)</b><br/>[External System: GCC]"]
        solutionsI["<b>Solution Files</b><br/>[Container: C++ source files]"]
        testsI["<b>Test Program</b><br/>[Container: C++17 program]"]
    end

    repo -->|"Is cloned to the machine using<br/>[git clone over HTTPS]"| solutionsI
    gppI -->|"Builds one file, then runs it, using<br/>[g++ -o solution]"| solutionsI
    gppI -->|"Builds the test program using<br/>[g++ -std=c++17]"| testsI
    testsI -->|"Includes the solution files using<br/>[C++ #include]"| solutionsI

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class repo,solutionsI,testsI c4container
    class gppI c4external
    style github fill:none,stroke:#444444
    style machine fill:none,stroke:#444444
```

## Environments

| Environment | Where it runs | How it is reached | Evidence |
|-------------|---------------|-------------------|----------|
| Developer machine | A reader's or maintainer's computer with a C++ compiler | Clone and run the `g++` commands from the README | `README.md` |
| Production | Not applicable: no hosting target, server or deployment file exists in the repository | Not applicable | Repository listing |

**Evidence:** `README.md` (clone and build steps), `tests/solutions_tests.cpp` (test build command). No `Dockerfile`, CI workflow or hosting configuration exists (`git ls-files`).
