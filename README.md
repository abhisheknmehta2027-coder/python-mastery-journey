# python-mastery-journey

## HOW TO LEARN ANY CONCEPT OF PYTHON

### Tera method

#### PHASE 1 — Watch

Video ko normal YouTube entertainment ki tarah mat dekh.

10–15 minute ke chunks mein dekh.

Jahan new concept aaye:

Pause.

Apne aap se pooch:
"Problem kya solve ho rahi hai?"

"Ye feature existing if-else se kya different kar raha hai?"

"Isko real program mein kahan use karunga?"

#### PHASE 2 — TYPE IT YOURSELF

Instructor ka code screen par hai?

Video pause.

VS Code mein khud type.

Copy-paste nahi.

Ye especially tere liye important hai kyunki tu touch typing bhi improve kar raha hai.

#### PHASE 3 — RUN

Code save karo.

Run karo.

Output dekho.

Agar expected output nahi aaya:

Don't immediately ask AI.

Pehle khud investigate.

#### PHASE 4 — CHANGE IT

Yahan average learner aur strong learner alag hote hain.

Instructor ka:

```python
x = 5
```

hai?

Tu usko:

```python
x = 10
```

kar.

Phir:

```python
x = "hello"
```

try kar.

Phir deliberately wrong input.

Phir dekho Python kya karta hai.

Code ko manipulate kar.

#### PHASE 5 — PREDICT BEFORE RUN

Ye habit tujhe genuinely strong banayegi.

Example:

```python
x = 10

if x > 5:
    print("A")
else:
    print("B")
```

Run karne se pehle notebook mein:

```text
Output = A
```

Phir run.

Correct? ✅

Wrong? ❌

Wrong hua to:
WHY?

Ye "why" hi learning hai.

#### PHASE 6 — CLOSE THE VIDEO

Ab video band.

Blank area.

Khud se same concept dobara likh.

Agar nahi likh paaya:

Great.

Ab pata chala ki actually kya yaad nahi hua.

Video khol → missing piece dekho → band karo → phir scratch.

#### PHASE 7 — CREATE YOUR OWN PROBLEM

Suppose video mein match-case use hua.

Instructor ka example mat repeat kar.

Khud ek situation choose kar:
"User number de aur program weekday bataye."

Ya:
"User menu choice de aur food item decide ho."

Ab implementation khud soch.

#### PHASE 8 — BREAK THE PROGRAM

Ye tera Top-1% training move hai.

Valid inputs:

```text
1
2
3
```

Phir invalid:

```text
0
10
-1
hello
```

Dekho program kaise behave karta hai.

Strong engineers sirf:
"Happy path"

nahi test karte.

#### PHASE 9 — EXPLAIN IT WITHOUT CODE

Notebook mein code copy nahi.

Bas apne words:
"Program pehle input leta hai, phir uski value ko cases se compare karta hai, matching case execute karta hai..."

Agar tu code dekhkar explain nahi, bina code dekhe explain kar paata hai, understanding stronger hai.

#### PHASE 10 — BUILD SOMETHING SMALL

Har 3–5 lessons ke baad ek mini-project.

For example:

Days 14–16 ke concepts ke baad:
Simple interactive decision program

Jisme:
- input
- type conversion
- if/else
- match-case
- strings
combine ho.

Yahan real integration start hoti hai.

#### Ab ek real-life example le

Maan le instructor aaj loops sikha raha hai.

Average learner:

```text
Video
 ↓
Code
 ↓
Output
 ↓
Next lecture
```

Tera process:

```text
Video
 ↓
Understand WHY
 ↓
Type manually
 ↓
Run
 ↓
Modify
 ↓
Predict outputs
 ↓
Break inputs
 ↓
Write from memory
 ↓
Solve new problem
 ↓
Explain
 ↓
Mini-project
```

Ye difference huge hai.

---

A personal Python programming handbook, revision reference, and practice repository maintained by Abhishek Mehta.

This repository serves two purposes:

1. **Practice record:** Python exercises, debugging fixes, and small programs written locally in VS Code.
2. **Personal operating manual:** Structured guides in `docs/` covering problem-solving, debugging, Python fundamentals to advanced topics, Data Structures and Algorithms (DSA), clean code, Git, and interview preparation.

Every topic listed as practiced reflects code written and run locally. Planned topics are marked separately until implemented and verified independently.

---

## Quick Navigation

| Section | Purpose |
| --- | --- |
| [01. Problem-Solving and Debugging Playbook](docs/01-problem-solving-playbook.md) | 8-step approach for any Python program, troubleshooting guide when stuck, debugging tools, and personal checklists |
| [02. Python Learning Roadmap](docs/02-python-roadmap.md) | Sequenced roadmap from Level 1 Foundations through Core Python, OOP, and Advanced Python with practice questions |
| [03. Quick Reference and Cheat Sheets](docs/03-quick-reference-cheatsheet.md) | Fast syntax revision with short working examples, when to use each feature, and common mistakes |
| [04. Clean Code and Git Guide](docs/04-clean-code-and-git.md) | PEP 8 basics, bad vs. improved code examples, Git fundamentals, daily workflow, and secret-safety rules |
| [05. DSA and Interview Preparation](docs/05-dsa-and-interviews.md) | When to start DSA, 5-stage sequence, 13-step DSA framework, 5-level hint system, and interview checklist |
| [06. Revision, Study, and AI Policy](docs/06-revision-and-learning-system.md) | Active recall, spaced repetition, mistake notebook template, course study method, and AI usage rules |

Jump straight to what you need right now:

- **Starting a new problem:** [8-Step Problem-Solving Workflow](docs/01-problem-solving-playbook.md#1-how-to-approach-any-python-program)
- **Stuck on a bug or error:** [Before Asking AI for Help](docs/01-problem-solving-playbook.md#3-before-asking-ai-for-help)
- **Revising forgotten syntax:** [Quick Reference Cheat Sheets](docs/03-quick-reference-cheatsheet.md)
- **Reviewing before a commit:** [Daily Git Workflow](docs/04-clean-code-and-git.md#4-daily-vs-code-to-github-workflow)
- **Deciding whether a topic is mastered:** [Mastery Checklist](#core-checklists)

---

## Current Workspace Status

Snapshot of the local folder (`D:\PYTHON_MASTERY`) as inspected before reorganization:

- **Environment:** Python 3.14.5, Git 2.54.0, VS Code on Windows 11
- **Editor setup:** Inline AI suggestions and GitHub Copilot disabled in `.vscode/settings.json`
- **Existing code:** 14 `.py` scripts currently stored in an initial scratch folder (`ABHISHEK_BAWAAL_HAI/`), plus empty `PRACTICE/` and `PROJECTS/` folders
- **Remote sync status:** Local documentation only; not yet committed or pushed to GitHub

### Topics Currently Practiced (Early Foundations)

These concepts appear in the initial 14 scripts. Presence in a script does not imply full mastery.

- Standard output, escape sequences, and `print()` formatting (`sep`)
- Variables, basic data types (`int`, `str`, `bool`), and `type()`
- Arithmetic operators and hardcoded calculations
- Implicit and explicit type conversion
- User input with `input()`
- Strings, indexing, slicing, and common string methods
- Conditional statements (`if`, `elif`, `else`, nested branches)
- Basic iteration over a string (`for` loop)
- Basic standard library usage (`time.strftime`)

### Active Revision Items Identified from Code Review

- Condition ordering and boundary cases (`<` vs. `<=`, unreachable `elif` branches)
- Avoiding built-in name shadowing (for example, not naming a variable `sum`)
- Consistent 4-space indentation (PEP 8) instead of mixing 2 and 4 spaces
- Descriptive variable and file names (avoiding parentheses or typos in filenames)
- Finishing or cleaning incomplete scripts and extra blank lines

### Not Started Yet

`range()` and `while` loops, lists, tuples, sets, dictionaries, functions, recursion, file handling, exception handling, OOP, testing (`pytest`), advanced Python, and DSA.

---

## Planned Repository Structure

The repository is planned to move from the initial scratch folder into the layout below without losing existing work:

```text
python-mastery-journey/
├── README.md                          # Handbook home and navigation hub
├── .gitignore                         # Excludes secrets, virtualenvs, cache, and local files
├── docs/                              # Detailed handbook chapters
│   ├── 01-problem-solving-playbook.md
│   ├── 02-python-roadmap.md
│   ├── 03-quick-reference-cheatsheet.md
│   ├── 04-clean-code-and-git.md
│   ├── 05-dsa-and-interviews.md
│   └── 06-revision-and-learning-system.md
├── 01_guided_exercises/               # Structured course exercises
├── 02_independent_practice/           # Problems solved without walkthroughs
├── 03_revision/                       # Re-implemented exercises and bug-fix passes
├── 04_mini_projects/                  # Small standalone CLI programs
├── 05_advanced_python/                # OOP, testing, internals, and advanced topics
└── notes/                             # Mistake log and weekly review notes
```

Course exercises are kept separate from independent practice so progress remains transparent.

---

## Core Checklists

<details>
<summary><strong>Before writing code</strong></summary>

- Do I understand what the problem is asking?
- Have I written down the inputs and expected outputs?
- Have I worked through at least two examples by hand?
- Have I listed edge cases (zero, negative values, empty strings, boundaries)?
- Have I written plain-English steps (pseudocode) before touching Python syntax?

</details>

<details>
<summary><strong>While writing code</strong></summary>

- Are my variable and function names clear?
- Am I using 4 spaces for indentation consistently?
- Am I solving the actual problem, not an extra one?
- Can this logic be simpler?

</details>

<details>
<summary><strong>After writing code</strong></summary>

- Did I test normal inputs, boundary values, and invalid inputs?
- Can I explain every line without looking at notes or AI output?
- Can I rewrite the key logic from a blank file later?
- Did I log any mistake or bug in my mistake notebook?

</details>

<details>
<summary><strong>When stuck</strong></summary>

- Did I read the full error message, especially the last line and line number?
- Did I isolate the failing line using `print()` or the debugger?
- Did I test with the smallest possible input?
- Did I check official documentation or the Python shell?
- Did I spend genuine effort debugging before asking for a hint?

</details>

<details>
<summary><strong>Before marking a topic mastered</strong></summary>

- Can I explain it simply in my own words?
- Can I write working code using it from memory?
- Can I solve a new problem using it without a tutorial?
- Can I find and fix bugs related to it?
- Can I choose when *not* to use it?

</details>

---

## AI-Assisted Learning Summary

AI tools are used as a review partner and hint source—not to generate solutions for practice problems. The full rules for avoiding dependency and verifying generated code are in [docs/06-revision-and-learning-system.md](docs/06-revision-and-learning-system.md#5-using-ai-without-becoming-dependent).

---

## Official References

- [Python 3 Documentation](https://docs.python.org/3/)
- [The Python Tutorial](https://docs.python.org/3/tutorial/)
- [PEP 8 — Style Guide for Python Code](https://peps.python.org/pep-0008/)
- [Git Documentation](https://git-scm.com/doc)
- [GitHub Documentation](https://docs.github.com/)
- [pytest Documentation](https://docs.pytest.org/)

---

## How to Use and Update This Handbook

1. **Before coding:** Open `01-problem-solving-playbook.md` and run through the 8-step checklist.
2. **During study:** Follow `02-python-roadmap.md` in order. Do not skip prerequisites.
3. **During revision:** Use `03-quick-reference-cheatsheet.md` only *after* trying to recall the syntax yourself.
4. **After solving problems:** Update the **Progress** section in this file and log recurring mistakes in `notes/`. Keep statuses honest: *Planned*, *In Progress*, *Needs Revision*, or *Independently Demonstrated*.

---

## Author

Abhishek Mehta — 4th-year B.Tech student, Artificial Intelligence and Machine Learning.  
GitHub: [github.com/abhisheknmehta2027-coder](https://github.com/abhisheknmehta2027-coder)
