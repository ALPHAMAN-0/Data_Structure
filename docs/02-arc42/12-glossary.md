# 12. Glossary

Terms are sorted alphabetically. They are used the same way in the code, the docs and the RTM.

| Term | Definition |
|------|------------|
| ADR | Architecture Decision Record. A short file that records one decision, its options and its reasons. See [ADR index](../04-adr/README.md). |
| arc42 | A template for architecture documentation, with twelve sections. This folder follows it. |
| C4 model | A way to draw architecture at four zoom levels: context, container, component and code. See [C4 model](../03-c4-model/README.md). |
| Cycle sort | A sort that places each value at its correct index, one cycle at a time. |
| Demo `main()` | A `main()` function that runs an example and prints the result. Only 19 of the 67 files have one. |
| Difficulty folder | A folder inside a topic, such as `Array/EASY/`. |
| Equilibrium index | An index where the sum on the left equals the sum on the right. |
| Floyd's cycle detection | A method with a slow and a fast pointer that finds a cycle. Used here to find a repeated value. |
| Frequency map | A hash map from each value to the number of times it appears. |
| Hash map | `std::unordered_map`. Stores key and value pairs with fast lookup. |
| Hash set | `std::unordered_set`. Stores unique keys with fast lookup. |
| Kadane's algorithm | A single-pass method for the maximum subarray sum. |
| MADR | Markdown Architectural Decision Records, the ADR format used in this repository. See [MADR](https://adr.github.io/madr/). |
| Mermaid | A text format for diagrams, rendered by GitHub. |
| Prefix sum | A running total of the elements from the start of the array. |
| Rotated sorted array | A sorted array that has been shifted by some number of positions. |
| RTM | Requirements traceability matrix. Links each requirement to its design, code and tests. See [RTM](../05-rtm/README.md). |
| Sliding window | A range of positions that moves across an array while it keeps a property. |
| Solution file | One `.cpp` file that solves one problem. |
| Stable partition | A partition that keeps the original order inside each group. |
| Subarray | A contiguous part of an array. |
| Test program | `tests/solutions_tests.cpp`. It includes solution files and checks their functions. |
| Topic folder | A top-level folder, such as `Array/` or `Hashing/`. |
| Two pointers | Two indexes that move through an array, often from both ends. |
| XOR trick | Using `x ^ x = 0` to cancel values. Used here to find a missing or repeated number. |
