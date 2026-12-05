# 7. Deployment view

This section shows how the repository is built and run. It is not deployed anywhere: it has no server, no hosting target, no container image and no CI workflow. Readers use it on their own machine. The deployment diagram is in the [C4 model](../03-c4-model/05-deployment.md).

## Infrastructure

Not applicable: no deployment file exists (no `Dockerfile`, no compose file, no `vercel.json`, no Kubernetes manifest, no CI workflow in `.github/`). The repository is cloned from GitHub and built on the reader's computer.

## Environments

| Environment | Where it runs | How it is reached |
|-------------|---------------|-------------------|
| Developer machine | A reader's or maintainer's computer with a C++ compiler | Clone the repository, then run the commands below |
| Production | Not applicable: there is no hosting target | Not applicable |

## Build and run

The steps below come from the [README](../../README.md) and the header of `tests/solutions_tests.cpp`. They have not been run for this document.

Compile and run one solution from its folder:

```bash
g++ -o solution "Problem Name.cpp"
./solution
```

Build and run the test program from the repository root:

```bash
g++ -std=c++17 tests/solutions_tests.cpp -o tests/solutions_tests.out && ./tests/solutions_tests.out
```

```mermaid
flowchart LR
  Src["Solution file .cpp"]
  Gpp["C++ Compiler (g++)"]
  Bin["Executable solution"]
  Run["Terminal run"]
  Src -->|"compile"| Gpp
  Gpp -->|"link"| Bin
  Bin -->|"execute"| Run
```

## Configuration

Not applicable: no environment variable is read and no configuration file exists. The table of configuration values is empty for this reason.

| Environment variable | Purpose | Required |
|----------------------|---------|----------|
| None | Not applicable | Not applicable |

## Environment

- A C++ compiler. The [README](../../README.md) recommends GCC 7 or later. The test program needs C++17.
- No container file, no hosting file and no CI workflow exist in the repository.

## Build output

The `.gitignore` file ignores object files (`*.o`), test output files with the `.out` extension, Windows executables with the `.exe` extension, macOS debug symbol folders (`*.dSYM/`) and any file named `solution`. Build output is not committed.

**Evidence:** `README.md`, `tests/solutions_tests.cpp`, `.gitignore`, `git ls-files`
