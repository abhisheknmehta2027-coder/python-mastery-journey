# 03. Python Quick Reference and Cheat Sheets

[Back to Handbook Home](../README.md) | [Previous: Python Roadmap](02-python-roadmap.md)

Use this page **after** trying to recall syntax on your own. All snippets target Python 3.10+.

## Contents

- [Variables, Types, and Operators](#variables-types-and-operators)
- [Strings](#strings)
- [Lists, Tuples, Sets, and Dictionaries](#lists-tuples-sets-and-dictionaries)
- [Conditions and Loops](#conditions-and-loops)
- [Functions and Recursion](#functions-and-recursion)
- [Comprehensions](#comprehensions)
- [File Handling and Exceptions](#file-handling-and-exceptions)
- [OOP Basics](#oop-basics)
- [Useful Built-ins and Standard Library Modules](#useful-built-ins-and-standard-library-modules)

---

## Variables, Types, and Operators

```python
count = 10               # int
price = 49.99            # float
name = "Python"          # str
active = True            # bool
empty = None             # NoneType

print(10 / 4)            # 2.5 (float division)
print(10 // 4)           # 2   (floor division)
print(10 % 4)            # 2   (remainder)
print(2 ** 3)            # 8   (power)
print(5 == 5, 5 != 3)    # True True
print(1 < 3 < 5)         # True (chained comparison)
```

- **When to use `//` and `%`:** Splitting minutes into hours/minutes, checking even/odd (`n % 2 == 0`), digit extraction.
- **Common mistakes:**
  - `input()` returns `str`, so convert with `int()` / `float()` before math.
  - Using `=` instead of `==` inside `if`.
  - Naming variables `sum`, `list`, `dict`, `str`, `id`, or `max`.

---

## Strings

```python
text = "  Hello, Python!  "
clean = text.strip()                 # "Hello, Python!"
print(clean.lower(), clean.upper())  # "hello, python!" "HELLO, PYTHON!"
print(clean.replace("Python", "World"))
print(clean.split(", "))             # ["Hello", "Python!"]
print("-".join(["a", "b", "c"]))     # "a-b-c"
print(clean[0:5], clean[::-1])       # "Hello" "!nohtyP ,olleH"

lang = "Python"
version = 3.14
print(f"{lang} {version:.2f}")       # "Python 3.14"
```

- **When to use f-strings:** Almost always for formatting strings with variables.
- **Common mistakes:**
  - Strings are immutable; `text.lower()` returns a new string and does not change `text`.
  - `find("z")` returns `-1`; `index("z")` raises `ValueError`.
  - Slicing `s[0:5]` excludes index `5`.

---

## Lists, Tuples, Sets, and Dictionaries

### Quick comparison

| Type | Syntax | Ordered | Mutable | Duplicates | Best For |
| --- | --- | --- | --- | --- | --- |
| `list` | `[1, 2, 3]` | Yes | Yes | Yes | Sequences you add, remove, or sort |
| `tuple` | `(1, 2)` | Yes | No | Yes | Fixed records, coordinates, dict keys |
| `set` | `{1, 2, 3}` | No | Yes | No | Unique items, fast `x in s`, set math |
| `dict` | `{"a": 1}` | Yes (3.7+) | Yes | Keys unique | Key-value mapping, fast lookup |

### Lists
```python
nums = [3, 1, 2]
nums.append(4)          # [3, 1, 2, 4]
last = nums.pop()       # returns 4, nums is [3, 1, 2]
nums.sort()             # sorts in place -> [1, 2, 3]
sorted_copy = sorted(nums, reverse=True)  # returns new list
```
- **Common mistake:** `copy = nums` does *not* copy the list—both point to the same list. Use `nums.copy()` or `nums[:]`. Also `nums = nums.sort()` sets `nums` to `None`.

### Tuples
```python
point = (10, 20)
x, y = point            # unpacking
single = (42,)          # comma is required for a 1-element tuple
```
- **Common mistake:** Writing `(42)` without a comma—that is just the integer `42`.

### Sets
```python
seen = {1, 2, 2, 3}     # {1, 2, 3}
seen.add(4)
print(3 in seen)        # True (average O(1) lookup)
a, b = {1, 2, 3}, {2, 3, 4}
print(a & b, a | b, a - b)  # intersection, union, difference
```
- **Common mistake:** Writing `{}` thinking it is an empty set—`{}` creates an empty **dict**. Use `set()`.

### Dictionaries
```python
user = {"name": "Abhishek", "role": "learner"}
user["level"] = 1
print(user.get("email", "not provided"))

for key, value in user.items():
    print(f"{key}: {value}")
```
- **Common mistake:** Using `user["missing"]` when the key might not exist (raises `KeyError`). Use `.get()` or check `if key in user:`.

---

## Conditions and Loops

```python
score = 82
if score >= 90:
    grade = "A"
elif score >= 75:
    grade = "B"
else:
    grade = "C"

for index, value in enumerate(["a", "b", "c"], start=1):
    print(index, value)

attempts = 0
while attempts < 3:
    attempts += 1
    if attempts == 2:
        break
```

- **When to use `enumerate()`:** Whenever you need both index and item in a `for` loop.
- **Common mistakes:**
  - Broad condition before specific condition (`>= 25` before `>= 30` makes `>= 30` unreachable).
  - Modifying a list while iterating over it directly.
  - Forgetting to update the loop condition inside `while`.

---

## Functions and Recursion

```python
def calculate_area(width: float, height: float = 1.0) -> float:
    """Return the area of a rectangle."""
    if width < 0 or height < 0:
        raise ValueError("Dimensions must be non-negative.")
    return width * height


def factorial(n: int) -> int:
    if n < 0:
        raise ValueError("n must be non-negative.")
    if n <= 1:
        return 1
    return n * factorial(n - 1)
```

- **When to use functions:** When logic repeats or represents one clear job worth naming and testing.
- **Common mistakes:**
  - Returning nothing when a caller expects a value (implicit `return None`).
  - Using mutable defaults like `def add(item, items=[])` — always use `items=None` and create `[]` inside.
  - Forgetting the **base case** in recursion (`RecursionError`).

---

## Comprehensions

```python
squares = [n * n for n in range(1, 6)]
evens = [n for n in range(10) if n % 2 == 0]
lengths = {word: len(word) for word in ["py", "code", "git"]}
```

- **When to use:** Simple, readable transformations or filters.
- **Common mistake:** Nesting multiple loops and conditions into one unreadable line—use a normal `for` loop instead.

---

## File Handling and Exceptions

```python
from pathlib import Path
import json

path = Path("data.json")
payload = {"topic": "files", "done": True}

try:
    path.write_text(json.dumps(payload, indent=2), encoding="utf-8")
    loaded = json.loads(path.read_text(encoding="utf-8"))
except (OSError, json.JSONDecodeError) as error:
    print(f"File operation failed: {error}")
```

Classic context manager form:
```python
with open("notes.txt", "r", encoding="utf-8") as file:
    for line in file:
        print(line.strip())
```

- **When to use `with`:** Always for files, locks, and connections—it closes resources even if an error occurs.
- **Common mistakes:**
  - Using bare `except:` (hides bugs and even blocks `Ctrl+C`). Catch specific exceptions.
  - Forgetting `encoding="utf-8"` on Windows.

---

## OOP Basics

```python
class BankAccount:
    def __init__(self, owner: str, balance: float = 0.0) -> None:
        if balance < 0:
            raise ValueError("Initial balance cannot be negative.")
        self.owner = owner
        self._balance = balance

    def deposit(self, amount: float) -> None:
        if amount <= 0:
            raise ValueError("Deposit must be positive.")
        self._balance += amount

    @property
    def balance(self) -> float:
        return self._balance
```

- **When to use classes:** When data and the operations on that data naturally belong together and enforce rules/invariants.
- **Common mistakes:**
  - Forgetting `self` as the first parameter of instance methods.
  - Writing classes when a simple function or dictionary is clearer.

---

## Useful Built-ins and Standard Library Modules

**Built-ins:** `len`, `range`, `enumerate`, `zip`, `sum`, `min`, `max`, `abs`, `round`, `sorted`, `any`, `all`, `isinstance`, `type`, `dir`, `help`.

**Standard library modules worth knowing early:**

| Module | What It Helps With |
| --- | --- |
| `math` | Square roots, rounding (`floor`, `ceil`), `gcd`, constants |
| `datetime` / `time` | Dates, timestamps, durations (`datetime.now()`) |
| `random` | Random choices, shuffling, numbers (not for passwords—use `secrets`) |
| `pathlib` | Clean cross-platform file and folder paths |
| `json` | Encoding and decoding JSON data |
| `csv` | Reading and writing CSV spreadsheets |
| `collections` | `Counter`, `defaultdict`, `deque` (great for DSA) |
| `re` | Pattern matching (regular expressions) |

---

[Previous: Python Roadmap](02-python-roadmap.md) | [Next: Clean Code and Git Guide](04-clean-code-and-git.md)
