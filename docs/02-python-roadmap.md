# 02. Python Learning Roadmap (Beginner to Advanced)

[Back to Handbook Home](../README.md) | [Previous: Problem-Solving Playbook](01-problem-solving-playbook.md)

This roadmap lists Python topics in strict dependency order. Finish one level's core skills before moving to the next.

## Contents

- [Level 1: Python Foundations](#level-1-python-foundations)
- [Level 2: Core Python](#level-2-core-python)
- [Level 3: Object-Oriented Programming](#level-3-object-oriented-programming-oop)
- [Level 4: Intermediate and Advanced Python](#level-4-intermediate-and-advanced-python)

---

## Level 1: Python Foundations

**Goal:** Write small, working, bug-free terminal programs independently.  
**Readiness gate to enter Level 2:** Build a menu-driven CLI tool (for example, a number guessing game or basic expense logger) without following a tutorial.

### 1. Setup and Running Programs
- **What:** Installing Python and running `.py` files via VS Code or terminal (`python script.py`).
- **Why:** Lets you write, test, and debug real scripts locally.
- **When to use:** Every time you write code.
- **Example:** `python hello.py` in terminal.
- **Common mistake:** Running the wrong file or forgetting to save before running.
- **Practice:** Run a script from terminal without clicking the VS Code Play button.

### 2. Variables
- **What:** Named labels that point to values stored in memory.
- **Why:** Avoid repeating values and make code readable.
- **When to use:** Whenever you need to store or reuse a value.
- **Example:**
  ```python
  user_name = "Abhishek"
  score = 42
  ```
- **Common mistake:** Using vague names (`a`, `x`) or shadowing built-in names (`sum`, `list`, `str`).
- **Practice:** Store a product's name, price, and quantity, then print the total cost.

### 3. Data Types
- **What:** The kind of value a variable holds (`int`, `float`, `str`, `bool`, `NoneType`).
- **Why:** Python behaves differently for each type (`5 + 5` is `10`, `"5" + "5"` is `"55"`).
- **When to use:** Every time you handle data or debug unexpected output.
- **Example:**
  ```python
  count = 10        # int
  price = 99.5      # float
  name = "Python"   # str
  is_ready = True   # bool
  result = None     # NoneType
  print(type(count), type(price), type(name), type(is_ready))
  ```
- **Common mistake:** Forgetting that `input()` always returns a `str`.
- **Practice:** Create one variable of each primitive type and print both value and `type()`.

### 4. Type Conversion (Typecasting)
- **What:** Converting one data type to another (`int()`, `float()`, `str()`, `bool()`).
- **Why:** Necessary for math on user input or formatting numbers in text.
- **When to use:** Reading numbers with `input()`, cleaning string data.
- **Example:**
  ```python
  age = int("21")
  print(age + 1)  # 22
  ```
- **Common mistake:** Calling `int("12.5")` directly (causes `ValueError`; use `float()` first).
- **Practice:** Ask the user for two decimal numbers and print their sum and average.

### 5. Input and Output
- **What:** Taking data with `input()` and showing output with `print()`.
- **Why:** Allows programs to interact with users.
- **When to use:** CLI tools, exercises, quick debugging.
- **Example:**
  ```python
  city = input("Enter city: ")
  print(f"City: {city}")
  ```
- **Common mistake:** Reading input into variables and forgetting to use or print them.
- **Practice:** Read a user's name and birth year, calculate approximate age, and display a formatted sentence.

### 6. Operators
- **What:** Symbols for math (`+`, `-`, `*`, `/`, `//`, `%`, `**`), comparison (`==`, `!=`, `<`, `>`, `<=`, `>=`), and logic (`and`, `or`, `not`).
- **Why:** Core building blocks for calculations and decisions.
- **When to use:** Arithmetic, checking conditions, even/odd tests (`n % 2 == 0`).
- **Example:**
  ```python
  print(10 / 4)   # 2.5 (true division)
  print(10 // 4)  # 2   (floor division)
  print(10 % 4)   # 2   (remainder)
  ```
- **Common mistake:** Writing `=` (assignment) instead of `==` (comparison).
- **Practice:** Check whether a given number is even and divisible by both 2 and 3.

### 7. Strings and Basic String Operations
- **What:** Sequences of characters inside quotes. Strings are **immutable** (cannot be changed in place).
- **Why:** Almost all user input, files, and API payloads involve text.
- **When to use:** Formatting messages, parsing text, cleaning whitespace.
- **Example:**
  ```python
  text = "  Python Basics  "
  print(text.strip().lower())   # "python basics"
  print(text.strip()[0:6])      # "Python"
  ```
- **Common mistake:** Thinking `text.upper()` modifies `text` in place (it returns a new string).
- **Practice:** Take a full name, remove extra spaces, convert to title case, and print the initials.

### 8. Conditional Statements (`if`, `elif`, `else`)
- **What:** Lets your program choose different paths based on conditions.
- **Why:** Programs must react differently to different inputs.
- **When to use:** Validation, grading systems, menus, time-based logic.
- **Example:**
  ```python
  marks = 78
  if marks >= 90:
      grade = "A"
  elif marks >= 75:
      grade = "B"
  elif marks >= 50:
      grade = "C"
  else:
      grade = "F"
  print(grade)
  ```
- **Common mistake:** Wrong `elif` order causing dead/unreachable branches, and forgetting exact boundary cases (`>=` vs `>`).
- **Practice:** Write a calculator that reads two numbers and an operator (`+`, `-`, `*`, `/`) and handles division by zero.

### 9. Loops (`for`, `while`, `break`, `continue`)
- **What:** Repeat a block of code multiple times.
- **Why:** Avoids copy-pasting the same code and processes collections of any size.
- **When to use:** `for` for known sequences/counts; `while` until a condition becomes false; `break` to stop early; `continue` to skip one iteration.
- **Example:**
  ```python
  for i in range(1, 6):
      if i == 3:
          continue
      print(i)  # prints 1, 2, 4, 5
  ```
- **Common mistake:** Forgetting to update the counter in a `while` loop (causes an infinite loop), or off-by-one bugs (`range(1, 5)` stops at `4`).
- **Practice:**
  1. Print multiplication tables from 1 to 10.
  2. Build a password prompt allowing up to 3 attempts using `while` and `break`.
  3. Find the sum of digits of a positive integer without converting it to a string.

### 10. Basic Problem-Solving
- **What:** Combining input, conditions, loops, and strings to solve unfamiliar short questions.
- **Why:** Knowing syntax alone does not make you a programmer; combining concepts does.
- **Practice:**
  - Check if a string is a palindrome (ignoring spaces and case).
  - Count vowels and consonants in a sentence.
  - Find the largest and second-largest number from 5 user inputs.

---

## Level 2: Core Python

**Prerequisites:** Solid Level 1 control flow and loops.  
**Readiness gate to enter Level 3:** Build a file-backed task or expense manager using functions, dictionaries, JSON/text file storage, and proper exception handling.

| Topic | Why It Matters | Key Things to Learn |
| --- | --- | --- |
| **Lists** | Ordered, mutable collections | Indexing, slicing, `append`, `pop`, `extend`, sorting, aliasing vs. copying |
| **Tuples** | Ordered, immutable collections | Packing/unpacking, returning multiple values, dict keys |
| **Sets** | Unordered unique items | Deduplication, fast membership (`in`), union/intersection/difference |
| **Dictionaries** | Fast key-value lookup | `.get()`, `.items()`, iterating, nested dicts, counting pattern |
| **Functions** | Reusable, testable building blocks | `def`, parameters vs. arguments, default args, `*args`/`**kwargs`, `return` vs. `print` |
| **Scope** | Avoids accidental variable bugs | Local vs. global (LEGB rule), avoiding mutable default arguments |
| **Recursion** | Function calling itself | Base case, recursive case, call stack basics (required later for trees/DFS) |
| **Comprehensions** | Concise list/dict/set creation | When they improve readability and when a plain `for` loop is clearer |
| **Lambda functions** | Small one-expression functions | Mainly with `sorted(..., key=...)`, not for complex logic |
| **Modules & packages** | Organize multi-file programs | `import`, `from ... import`, `if __name__ == "__main__":` |
| **File handling** | Persist data beyond program exit | `with open(...)`, reading/writing text and CSV, `pathlib.Path` |
| **Exception handling** | Fail safely instead of crashing | `try` / `except` / `else` / `finally`, catching specific exceptions, `raise` |

---

## Level 3: Object-Oriented Programming (OOP)

**Prerequisites:** Comfortable with functions, dictionaries, and modules.  
**Readiness gate to enter Level 4:** Model a small system (for example, a library or banking account tracker) with clear classes, validation, and separation of responsibilities.

| Concept | Simple Meaning | Real-World Use |
| --- | --- | --- |
| **Class & Object** | Blueprint (`class`) and real instance (`object`) | `User`, `Order`, `Product` models in web apps |
| **Constructor (`__init__`)** | Runs automatically when creating an object | Initializing required fields with validation |
| **Instance vs. Class variables** | Per-object data vs. shared class-wide data | Each account has its own `balance`; bank may share `interest_rate` |
| **Instance / Class / Static methods** | Behavior using `self`, `cls`, or neither | Factory methods (`from_dict`), utility checks |
| **Encapsulation** | Protecting internal state behind methods/properties | Validating balance cannot go negative directly (`@property`) |
| **Inheritance** | Child class reusing a parent class | Specialized exception classes, framework base classes |
| **Polymorphism** | Different classes sharing the same method interface | Different payment processors implementing `.charge(amount)` |
| **Abstraction** | Hiding details behind a clear contract (`abc.ABC`) | Swapping storage backends without changing business logic |
| **Composition** | Building objects *out of* other objects ("has-a") | `Order` *has* `Customer` and `list[OrderItem]` (often preferred over deep inheritance) |

---

## Level 4: Intermediate and Advanced Python

**Prerequisites:** Solid Level 2 and Level 3 plus practical Git and debugging habits. Do **not** study these before you can build clean multi-file programs.

### Phase 4A — Practical Engineering Essentials (Learn First)
- **Virtual environments & `pip`:** Isolating project dependencies (`python -m venv .venv`, `requirements.txt`).
- **JSON & `pathlib`:** Reading/writing structured data and cross-platform file paths.
- **Type hints:** Making function contracts clear and catching mistakes early (`def add(a: int, b: int) -> int:`).
- **Logging (`logging`):** Replacing debug `print()` calls in real applications.
- **Testing with `pytest`:** Writing automated checks so changes do not silently break old features.
- **Debugging mastery:** Breakpoints, call stacks, watch expressions.

### Phase 4B — Deeper Python Language Features (Learn Second)
- **Closures & Decorators:** Functions wrapping functions (used heavily in FastAPI/Flask routes, timing, auth).
- **Iterators & Generators (`yield`):** Processing large data lazily without wasting memory.
- **Context managers (`with`, `__enter__`/`__exit__`):** Safe resource cleanup (files, DB connections, locks).
- **Dataclasses & Enums (`dataclasses`, `enum`):** Clean data containers and fixed sets of constants.
- **Regular expressions (`re`):** Pattern matching and validation when string methods are not enough.
- **Advanced comprehensions & `itertools`/`functools`:** `lru_cache`, `partial`, grouping, chaining.

### Phase 4C — Systems, Performance, and Scale (Learn Long Term)
- **Memory management:** References, mutability, reference counting, garbage collection.
- **Performance optimization:** Profiling first (`timeit`, `cProfile`), choosing right data structures before micro-tweaking.
- **Concurrency vs. Parallelism:**
  - `threading`: I/O-bound tasks (network calls)
  - `asyncio`: high-concurrency async I/O (modern API servers)
  - `multiprocessing`: CPU-bound tasks (heavy computation)

*(Backend frameworks like FastAPI and SQL are built on top of Phase 4A fundamentals.)*

---

[Previous: Problem-Solving Playbook](01-problem-solving-playbook.md) | [Next: Quick Reference Cheat Sheets](03-quick-reference-cheatsheet.md)
