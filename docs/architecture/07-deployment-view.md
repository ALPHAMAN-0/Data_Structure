# 7. Deployment view

Not applicable: the repository is not deployed. It has no server, no hosting target, no container image and no CI workflow. Readers use it on their own machine.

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
  Gpp["g++ compiler"]
  Bin["Executable solution"]
  Run["Terminal run"]
  Src -->|"compile"| Gpp
  Gpp -->|"link"| Bin
  Bin -->|"execute"| Run
```

## Environment

- A C++ compiler. The [README](../../README.md) recommends GCC 7 or later. The test program needs C++17.
- No environment variables are read. Not applicable: no configuration values are used.
- No container file, no hosting file and no CI workflow exist in the repository.

## Build output

The `.gitignore` file ignores object files, test output files with the `.out` extension, Windows executables with the `.exe` extension, macOS debug symbol folders and any file named `solution`. Build output is not committed.
