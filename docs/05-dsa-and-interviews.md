# 05. DSA and Interview Preparation

[Back to Handbook Home](../README.md) | [Previous: Clean Code and Git Guide](04-clean-code-and-git.md)

This chapter explains **when** to start Data Structures and Algorithms (DSA) in Python, the right learning order, how to solve unfamiliar DSA questions, and how to balance technical interviews with core engineering fundamentals.

## Contents

- [1. When and How to Start DSA Using Python](#1-when-and-how-to-start-dsa-using-python)
- [2. Sequenced DSA Roadmap (5 Stages)](#2-sequenced-dsa-roadmap-5-stages)
- [3. How to Attempt Any DSA Question (13 Steps)](#3-how-to-attempt-any-dsa-question-13-steps)
- [4. Structured 5-Level Hint System](#4-structured-5-level-hint-system)
- [5. Placement and Interview Preparation Reference](#5-placement-and-interview-preparation-reference)

---

## 1. When and How to Start DSA Using Python

**Do not start heavy DSA on Day 1.** Fighting Python syntax *and* algorithmic thinking at the same time wastes effort and builds frustration.

### Minimum Python Prerequisites Before Starting DSA

Check every box below without looking up tutorials:

- [ ] Variables, data types, `if`/`elif`/`else`, boundary conditions
- [ ] `for` and `while` loops, `range()`, `break`, `continue`, nested loops
- [ ] Strings, slicing, common methods
- [ ] Lists, tuples, sets, dictionaries (iteration, `.get()`, membership checks)
- [ ] Functions with parameters, `return` values, and basic scope
- [ ] Tracing code by hand and reading error tracebacks

### Time Split as You Transition

| Phase | Python & Projects | DSA Practice |
| --- | --- | --- |
| **During Level 1 Foundations** | 90% | 10% (only basic logic: loops, strings, digits) |
| **During Level 2 Core Python** | 70% | 30% (arrays, strings, hash maps, complexity basics) |
| **Once Core Python is solid** | 50–60% | 40–50% (consistent daily 1–2 problems + backend/projects) |

Start with easy problems where you can trace every step by hand. Focus on explaining *why* your solution works before chasing problem counts.

---

## 2. Sequenced DSA Roadmap (5 Stages)

Do not jump ahead. Each stage depends on the previous one.

### Stage 1: Foundations
- Time complexity (counting how work grows with input size `n`)
- Space complexity (counting extra memory used)
- Big O notation: `O(1)`, `O(log n)`, `O(n)`, `O(n log n)`, `O(n^2)`
- Basic math (modulo, division, primes, GCD, digit manipulation)

*Prerequisite:* Loops and functions.

### Stage 2: Basic Data Structures
- Arrays and Python `list` (append vs. insert/pop at front costs)
- Strings (immutability; using list + `"".join()` instead of repeated `+=` in loops)
- Tuples (fixed records, hashable keys)
- Dictionaries / Hash maps (`dict`, `collections.Counter`, `defaultdict`)
- Sets (uniqueness, `O(1)` average lookup)
- Stacks (LIFO — using `list.append()` / `list.pop()`)
- Queues (FIFO — using `collections.deque`, not `list.pop(0)`)

*Prerequisite:* Stage 1.

### Stage 3: Core Algorithms and Patterns
- Linear search and Binary search (on sorted data and answer ranges)
- Sorting basics (conceptually understand bubble/selection/insertion, know merge/quick sort ideas, use Python's `sorted()` / `.sort()` fluently)
- Two pointers
- Sliding window
- Prefix sums
- Recursion (base case + recursive leap + call stack)
- Backtracking (subsets, permutations, constraint checks)

*Prerequisite:* Stage 2.

### Stage 4: Advanced Data Structures
- Linked lists (single/double, pointer reversal, slow/fast pointers)
- Trees and Binary trees (traversals: preorder, inorder, postorder, level order)
- Binary Search Trees (BST invariants, insert/search)
- Heaps / Priority queues (`heapq`)
- Hashing internals (collisions, hashable keys)
- Graphs (adjacency list representation)
- Tries (prefix trees — study after trees)

*Prerequisite:* Stage 3 (especially recursion, stacks, and queues) + basic OOP classes for nodes.

### Stage 5: Advanced Algorithms
- Breadth-First Search (BFS — shortest path in unweighted graphs)
- Depth-First Search (DFS — connectivity, cycles, backtracking)
- Greedy algorithms (recognizing when local optimum works)
- Dynamic Programming (memoization top-down -> tabulation bottom-up)
- Shortest path algorithms (Dijkstra for non-negative weights)
- Topological sort / Union-Find (as needed for interviews)

*Prerequisite:* Stage 4.

---

## 3. How to Attempt Any DSA Question (13 Steps)

Use this routine on every problem:

1. **Read carefully:** Understand what the problem asks. Highlight constraints (`n <= 100` vs. `n <= 10^5`).
2. **Identify inputs and outputs:** Exact types, return format, whether in-place edits are allowed.
3. **Trace examples by hand:** Draw at least 2 normal examples and 1 tricky edge case (empty input, 1 element, duplicates, negative values).
4. **Check constraints:** They tell you what complexity can pass (for `n = 10^5`, `O(n^2)` is usually too slow).
5. **Find a brute-force solution first:** Even a slow correct solution proves you understand the problem.
6. **Analyze brute-force complexity:** State its time and space complexity honestly.
7. **Look for repeated work or bottlenecks:** Ask what makes brute force slow (often nested scans or repeated lookups).
8. **Pick a fitting data structure or pattern:** Hash map for fast lookup? Two pointers for sorted array? Sliding window for contiguous subarray?
9. **Write pseudocode:** Plain-English steps + invariants before syntax.
10. **Implement in Python:** Clean variable names, small readable logic, no premature tricks.
11. **Test edge cases by hand:** Empty, single element, all same, min/max bounds, invalid cases.
12. **Verify final complexity:** Time and space complexity of your final code (including hidden costs like `in list`, slicing copies, or sorting).
13. **Review and summarize:** Write 2 lines on the core pattern used and one mistake you avoided.

### Quick Complexity Sanity Check

| Typical `n` | Usually Acceptable Time Complexity |
| --- | --- |
| `n <= 20` | `O(2^n)`, backtracking |
| `n <= 1000` | `O(n^2)` |
| `n <= 10^5` | `O(n log n)` or `O(n)` |
| `n <= 10^7` | `O(n)` or `O(log n)` |

*(Rough competitive/interview rule of thumb; exact limits depend on language and operation cost.)*

---

## 4. Structured 5-Level Hint System

When stuck for **20–25 minutes**, stop guessing randomly and unlock **only one hint at a time**:

- **Hint 1 (Concept):** What general idea applies here? (Example: "Can you store previously seen values?")
- **Hint 2 (Pattern):** Which problem-solving pattern fits? (Example: "Try a sliding window / two pointers.")
- **Hint 3 (Data structure):** Which structure removes the bottleneck? (Example: "A dictionary gives O(1) lookup.")
- **Hint 4 (Algorithm outline):** High-level step order without code.
- **Hint 5 (Full solution):** Read only after making a genuine attempt. Close the solution, then rewrite it from scratch without peeking.

### Revisit Rule for Failed Problems

If you needed Hint 3, 4, or 5 to solve a problem, mark it **Retry** and re-solve it from a blank file **3 days later**, then **14 days later**. Only mark it *Solved Independently* when you pass without hints and can explain complexity.

---

## 5. Placement and Interview Preparation Reference

Focus on **Now vs. Later** so interview prep supports your fundamentals instead of distracting from them.

### Learn Now (While Building Foundations & Core Python)
- **Python fundamentals interviews ask constantly:**
  - Mutable vs. immutable types (`list` vs. `tuple`/`str`)
  - `==` vs. `is`
  - List copying (aliasing vs. shallow copy vs. deep copy)
  - `dict` / `set` lookup vs. `list` lookup
  - `return` vs. `print`, default arguments, `*args` / `**kwargs`
  - Local vs. global scope, exceptions (`try`/`except`/`else`/`finally`)
- **Code explanation:** Practice walking through your own code line by line out loud in simple, clear English.
- **Git basics:** Explaining branches, commits, and how you track changes.

### Learn Next (After Core Python + OOP)
- **OOP interview topics:** Classes/objects, `__init__`, `self`, inheritance vs. composition, encapsulation (`@property`), polymorphism, abstraction, dunder basics (`__str__`, `__repr__`).
- **SQL fundamentals:** `SELECT`, `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`, `JOIN`s (INNER/LEFT), primary/foreign keys, basic indexes, transactions.
- **Backend/API basics (for Python/AI-app roles):** HTTP methods (`GET`, `POST`, `PUT`, `DELETE`), status codes, JSON, REST APIs, FastAPI, input validation, authentication basics, unit testing with `pytest`.
- **CS fundamentals (essentials):** Processes vs. threads, basic memory/stack vs. heap, how HTTP/DNS work at a high level.
- **Core DSA:** Stages 1–3 fluently, plus linked lists, trees, BFS/DFS, basic DP from Stages 4–5.

### Project & Communication Checklist Before Interviews
- Be able to explain **what problem** a project solves, **why** you chose each tool, **one real bug** you hit and fixed, and **one limitation** you would improve next.
- Never claim a library or concept on your resume that you cannot write small working examples for live.
- During live coding: clarify edge cases first, explain your brute-force idea briefly, talk through your logic while coding, and trace your own code with an example before saying "done".

---

[Previous: Clean Code and Git Guide](04-clean-code-and-git.md) | [Next: Revision, Study, and AI Policy](06-revision-and-learning-system.md)
