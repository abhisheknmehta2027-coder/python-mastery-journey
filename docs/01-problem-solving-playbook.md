# 01. Problem-Solving and Debugging Playbook

[Back to Handbook Home](../README.md)

This chapter is your permanent checklist before, during, and after writing any Python program. Read it when you feel stuck instead of jumping straight to a solution or AI tool.

## Contents

- [1. How to Approach Any Python Program](#1-how-to-approach-any-python-program)
- [2. Complete Worked Examples](#2-complete-worked-examples)
- [3. Before Asking AI for Help](#3-before-asking-ai-for-help)
- [4. Troubleshooting Playbook: When You Get Stuck](#4-troubleshooting-playbook-when-you-get-stuck)
- [5. Debugging Tools Every Beginner Should Use](#5-debugging-tools-every-beginner-should-use)
- [6. Reading Common Python Errors](#6-reading-common-python-errors)

---

## 1. How to Approach Any Python Program

Never start by typing Python code immediately. Follow these eight steps in order.

### Step 1: Understand the problem

- Read the problem statement twice.
- Write down what the program must accomplish in one plain sentence.
- List the **inputs** (what data comes in, and what type is it?).
- List the **outputs** (what must be printed or returned?).
- Note **constraints and rules** (ranges, valid values, formatting rules, special cases).

### Step 2: Break the problem into smaller parts

- Split a big task into 2 to 5 small tasks.
- Check how each part connects to the next.
- Decide the exact order: get input -> validate -> process -> display output.

### Step 3: Think about the solution

- Solve the problem by hand using 2 or 3 small examples.
- Notice what decisions or repetitions your brain makes automatically.
- List possible edge cases: `0`, negative numbers, exact boundary values (`12`, `18`), empty strings, or unexpected text.
- If you see two approaches, pick the clearer one first. Optimize only when needed.

### Step 4: Write pseudocode

- Write the steps in simple English without worrying about Python syntax.
- Example: "Ask user for hour. If hour is less than 12, print Good Morning..."
- Check your pseudocode against every edge case from Step 3.

### Step 5: Implement the solution

- Choose descriptive variable names (`user_age`, not `a`).
- Pick the right data types (`int` for counts, `float` for decimals, `str` for text, `bool` for yes/no).
- Write clean, simple code with 4-space indentation.
- Move repeated or self-contained logic into functions once you have learned them.

### Step 6: Run and test

- Test **normal inputs** (the expected case).
- Test **edge cases** (boundaries like `0`, `12`, `17`, `23`).
- Test **invalid inputs** when relevant (letters when expecting a number, negative age).
- Compare actual output against what you solved by hand in Step 3.

### Step 7: Debug and improve

- Read the full error message if the program crashes.
- Find the root cause instead of guessing random edits.
- Fix one thing at a time and re-test.
- Remove dead code, unused variables, extra blank lines, and unclear names.

### Step 8: Review the solution

- Can I explain every line out loud?
- Can I rewrite the solution tomorrow without looking?
- Can I solve a slightly changed version of the same problem?
- Is there a simpler or cleaner way to write it?

---

## 2. Complete Worked Examples

### Example A: Time-Based Greeting (Fixing a Real Boundary Bug)

**Step 1 — Understand:**  
Print a greeting based on the current hour (0 to 23).  
- Input: integer hour from `0` to `23`.  
- Output: `"Good Morning"`, `"Good Afternoon"`, `"Good Evening"`, or `"Good Night"`.  
- Rules: 5–11 Morning, 12–16 Afternoon, 17–20 Evening, 21–23 or 0–4 Night.

**Step 2 — Break down:**  
1. Get current hour as an integer.  
2. Validate it is between 0 and 23.  
3. Check ranges without gaps or overlaps.  
4. Print the matching greeting.

**Step 3 — Think & edge cases:**  
If you write `elif hour > 12:` before `elif hour > 17:`, any hour like `18` matches `> 12` first, so `> 17` never runs.  
Exact boundary cases to test: `0`, `4`, `5`, `11`, `12`, `16`, `17`, `20`, `21`, `23`.

**Step 4 — Pseudocode:**  
```text
Read hour as integer
If hour is 5 to 11: print Good Morning
Else if hour is 12 to 16: print Good Afternoon
Else if hour is 17 to 20: print Good Evening
Else: print Good Night
```

**Step 5 — Implement:**
```python
def get_greeting(hour: int) -> str:
    if not 0 <= hour <= 23:
        raise ValueError("Hour must be between 0 and 23.")
    if 5 <= hour < 12:
        return "Good Morning"
    if 12 <= hour < 17:
        return "Good Afternoon"
    if 17 <= hour < 21:
        return "Good Evening"
    return "Good Night"


for test_hour in (0, 4, 5, 11, 12, 16, 17, 20, 21, 23):
    print(f"{test_hour:02d}:00 -> {get_greeting(test_hour)}")
```

**Step 6–8 — Test & review:**  
Notice that every single hour from `0` to `23` falls into exactly one branch—no dead code, no missing `hour == 12` case.

### Example B: Simple Word Frequency Counter

**Step 1 — Understand:**  
Count how many times each word appears in a sentence.  
- Input: string sentence.  
- Output: dictionary mapping lowercase word to its count.  
- Edge cases: empty sentence, mixed uppercase/lowercase (`"Python python"`).

**Step 4 — Pseudocode:**  
```text
Convert sentence to lowercase
Split sentence into words
Create empty dictionary counts
For each word in words:
    Increase its count by 1 (starting from 0 if not seen yet)
Return counts
```

**Step 5 — Implement:**
```python
sentence = "Python is simple and python is clear"
counts = {}

for word in sentence.lower().split():
    counts[word] = counts.get(word, 0) + 1

print(counts)
# {'python': 2, 'is': 2, 'simple': 1, 'and': 1, 'clear': 1}
```

---

## 3. Before Asking AI for Help

Spend **at least 10 to 15 focused minutes** running through this sequence before asking an AI tool or another person:

1. **Re-read the problem** — did I miss one small requirement or word?
2. **Read the traceback from bottom to top** — the last line states the error type and reason; the line above points to your file and line number.
3. **Check types and values** — print both the value and `type(x)` right before the failing line.
4. **Shrink the input** — test with 1 number, a 2-character string, or an empty list.
5. **Trace by hand** — act like Python and execute each line on paper, writing down variable values as they change.
6. **Test a small snippet in the Python shell** — run `python` in the terminal to check how a method like `rstrip()` or slicing works.
7. **Check official docs or search the exact error** — copy the error type (e.g., `python ValueError invalid literal for int`).
8. **Write your exact question** — even if you still need help, explain: *"I expected X, I got Y, I tried Z."* Often writing the question reveals the answer.

If you do ask AI, ask for a **hint or explanation of one line**, never the full rewritten program.

---

## 4. Troubleshooting Playbook: When You Get Stuck

### Situation 1: I cannot understand the question
- **Probably happening:** Too much information at once, or unfamiliar terms.
- **Do first:** Rewrite the question in your own words in 1–2 sentences. Cross out filler story words.
- **Ask yourself:** What goes in? What must come out? Can I invent one tiny example?
- **Investigate:** Check sample input/output if given. Look up any unknown math/domain term.
- **When to ask:** After trying to paraphrase twice and still having two different interpretations.

### Situation 2: I cannot decide which approach to use
- **Probably happening:** Trying to find the "smartest" solution immediately.
- **Do first:** Forget optimization. Ask: "How would I do this by hand with pen and paper?"
- **Try independently:** Build the simplest working version (brute force) first.
- **Next:** Only look for a better data structure or algorithm after the basic logic works.

### Situation 3: I cannot write the logic
- **Probably happening:** Skipping pseudocode and trying to think in Python syntax and logic at the same time.
- **Do first:** Close the editor and write numbered plain-English steps on paper.
- **Ask yourself:** What repeats? What changes each step? What decision splits the flow?
- **Try independently:** Turn one English line into Python at a time and test it.

### Situation 4: I do not know which loop to use
- **Quick rule:**
  - Use `for` when looping through a known collection (list, string, dictionary) or a fixed count (`range(5)`).
  - Use `while` when looping until a condition changes and you do not know how many iterations it will take (for example, keep asking until valid input is entered).
- **Try independently:** Ask, "Do I know how many times this runs before it starts?"

### Situation 5: I do not understand how to use a function
- **Probably happening:** Mixing up printing (`print()`) with returning (`return`), or confusing parameters with arguments.
- **Do first:** Write a 3-line function that takes one number and returns `number * 2`. Print the result outside the function.
- **Check docs:** Official Python tutorial section on defining functions.

### Situation 6: My code gives the wrong output (no crash)
- **Probably happening:** Logic bug, off-by-one error (`<` vs `<=`), wrong condition order, or wrong data type (`"5" + "7"` giving `"57"`).
- **Do first:** Print intermediate variables inside every step or branch.
- **Ask yourself:** Which exact line produces a value different from my hand trace?
- **Verify:** Check branch order (`if`/`elif`), boundary numbers, and variable types.

### Situation 7: My program is not executing
- **Do first:** Check whether you saved the file (`Ctrl + S`), check which file you actually ran in the terminal, and check whether an `input()` prompt is silently waiting for you to type something.
- **Also check:** Infinite `while` loop (press `Ctrl + C` in the terminal to stop it).

### Situation 8: I am getting an error / exception
- **Do first:** Read the **last line** of the error message carefully. Note the line number above it.
- **Check:** Did you introduce a typo, missing colon `:`, wrong indentation, wrong type, or missing quote?
- **Investigate:** Jump to [Section 6](#6-reading-common-python-errors).

### Situation 9: I understand the solution when reading it, but cannot write it myself
- **Probably happening:** Passive recognition is much easier than active recall.
- **Do first:** Close the solution completely. Write only the comments/steps from memory, then fill in the code.
- **Repeat:** Re-solve the same problem from a blank file 2 to 3 days later.

### Situation 10: I cannot solve without looking at the answer
- **Do first:** Scale down the difficulty. If a problem feels impossible, break off a smaller version (e.g., solve for 1 item before solving for a list of items).
- **When stuck for 25–30 minutes:** Use a small hint (not the full answer), then keep building. Take a 5–10 minute walk away from the screen—many logic bugs become obvious after a short break.

### Situation 11: I keep making the same mistake
- **Probably happening:** Fixing the symptom quickly without recording the pattern.
- **Do first:** Add it to your mistake notebook (template in [Chapter 06](06-revision-and-learning-system.md#2-the-mistake-notebook-template)).
- **Check:** Before finishing any new script, specifically scan for your top 3 past mistakes (for example: `elif` order, boundary `<` vs `<=`, built-in name shadowing).

---

## 5. Debugging Tools Every Beginner Should Use

1. **Print debugging:** Add temporary `print("DEBUG:", variable, type(variable))` statements at key steps. Remove them after fixing the bug.
2. **VS Code Debugger:**
   - Click just left of a line number to set a red **breakpoint**.
   - Press `F5` (or Run -> Start Debugging -> Python File).
   - Use **Step Over (`F10`)** to run one line at a time and inspect the **Variables** panel on the left.
   - Use this whenever loops or nested `if` statements confuse you.
3. **Python interactive shell (REPL):** Run `python` in the VS Code terminal to test one expression quickly (e.g., `"hello!".rstrip("!")`). Type `exit()` to leave.
4. **Small test cases:** Hardcode 2–3 tiny inputs inside a temporary test loop so you do not have to retype `input()` manually ten times.
5. **Official Python docs & search:** Search `"python <topic> docs"` or go directly to [docs.python.org/3](https://docs.python.org/3/). Prefer official docs over random copy-paste blog posts.

---

## 6. Reading Common Python Errors

| Error | What It Usually Means | What to Check First |
| --- | --- | --- |
| `SyntaxError` | Python cannot parse your grammar | Missing `:`, unclosed `(`, `[`, `"`, or wrong keyword spelling (often check the line *above* too) |
| `IndentationError` | Inconsistent or missing spaces after `:`, `if`, `for`, `def` | Use strictly 4 spaces everywhere; do not mix tabs and spaces |
| `NameError` | Variable or function name is not defined | Typo, wrong letter case (`Age` vs `age`), or using a variable before creating it |
| `TypeError` | Operation used on an incompatible type | Adding `str` and `int`, calling something that is not a function, wrong argument count |
| `ValueError` | Right type, invalid value | `int("abc")`, unpacking wrong number of items |
| `IndexError` | Sequence index out of range | Accessing `items[len(items)]` instead of `items[len(items) - 1]` |
| `KeyError` | Dictionary key does not exist | Check spelling or use `dict.get(key, default)` |
| `ZeroDivisionError` | Division or modulo by `0` | Validate denominator is not `0` before dividing |
| `AttributeError` | Object does not have that method or attribute | Typo in method name, or calling a string method on an `int`/`list` |

---

Next: [02. Python Learning Roadmap](02-python-roadmap.md)
