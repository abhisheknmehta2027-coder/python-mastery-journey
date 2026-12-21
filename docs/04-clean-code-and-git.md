# 04. Clean Code and Git Guide

[Back to Handbook Home](../README.md) | [Previous: Quick Reference Cheat Sheets](03-quick-reference-cheatsheet.md)

This chapter covers two practical engineering habits: writing Python that other humans can read and safely maintain, and managing your work with Git and GitHub.

## Contents

- [1. Writing Clean, Professional Python](#1-writing-clean-professional-python)
- [2. Bad vs. Improved Code Examples](#2-bad-vs-improved-code-examples)
- [3. Git and GitHub Fundamentals](#3-git-and-github-fundamentals)
- [4. Daily VS Code to GitHub Workflow](#4-daily-vs-code-to-github-workflow)
- [5. Common Git Commands Reference](#5-common-git-commands-reference)
- [6. Branches, Pull Requests, and Merge Conflicts](#6-branches-pull-requests-and-merge-conflicts)
- [7. Protecting Secrets and Company Code](#7-protecting-secrets-and-company-code)

---

## 1. Writing Clean, Professional Python

Clean code is not about clever tricks. It is about making your code easy to read, debug, test, and change weeks later.

Core standards based on [PEP 8](https://peps.python.org/pep-0008/):

- **Indentation:** Strictly **4 spaces** per level. Never mix tabs and spaces.
- **Naming:**
  - Variables and functions: `snake_case` (`user_age`, `calculate_total`)
  - Classes: `PascalCase` (`BankAccount`)
  - Constants: `UPPER_SNAKE_CASE` (`MAX_ATTEMPTS = 3`)
  - Avoid single-letter names except tiny loop counters (`i`, `j`) or coordinates (`x`, `y`).
  - Avoid shadowing built-ins (`sum`, `list`, `str`, `dict`, `input`).
- **Focused functions:** Each function should do one clear task. If a function needs a paragraph to explain, split it.
- **Avoid repetition:** If you copy-paste the same block twice, consider a loop or function.
- **Comments:** Use `#` to explain *why* something tricky is done, not *what* obvious code says (`# add 1 to x` is noise). Use triple-quoted `"""docstrings"""` to document functions, classes, and modules—not as regular multi-line comments.
- **Validation and errors:** Check invalid inputs (zero divisor, empty string, negative age) and raise or handle specific exceptions instead of failing silently.
- **Pythonic basics:**
  - Write `if age >= 18:` instead of `if (age >= 18):`.
  - Write `if not items:` instead of `if len(items) == 0:`.
  - Write `if is_valid:` instead of `if is_valid == True:`.
- **Testing:** Verify edge cases automatically using `pytest` once you finish Level 2.

---

## 2. Bad vs. Improved Code Examples

### Example 1: Naming, Condition Order, and Boundaries

**Before (hard to trust, unreachable branch):**
```python
a = int(input("Age:"))
if(a==19):
  print("ok")
elif(a>=25):
  print("careful")
elif(a>=30):
  print("experienced")
else:
  print("no")
```

**After (clear, valid ranges, 4-space PEP 8):**
```python
age = int(input("Enter your age: "))

if age < 0 or age > 120:
    print("Please enter a valid age.")
elif age < 18:
    print("Not eligible to drive.")
elif age < 25:
    print("Eligible to drive. Follow traffic rules.")
elif age < 30:
    print("Eligible to drive. Drive carefully.")
else:
    print("Eligible experienced driver.")
```

### Example 2: Built-in Shadowing and Redundant Conversion

**Before:**
```python
string = "28"
number = 12
sum = int(string) + int(number)
print("sum:", sum)
```

**After:**
```python
text_value = "28"
number_value = 12
total = int(text_value) + number_value
print(f"Total: {total}")
```

### Example 3: Unhandled Division by Zero & Hardcoded Calculator

**Before:**
```python
m = 5
n = 7
print("div", m / n)
```

**After:**
```python
def divide(dividend: float, divisor: float) -> float:
    if divisor == 0:
        raise ZeroDivisionError("Cannot divide by zero.")
    return dividend / divisor
```

---

## 3. Git and GitHub Fundamentals

- **Git:** Local version-control tool installed on your computer that tracks file history as snapshots.
- **GitHub:** Online platform hosting remote Git repositories for backup, sharing, and collaboration.
- **Repository (repo):** A project folder tracked by Git (contains a hidden `.git/` directory).
- **Working directory:** Your normal files currently being edited on disk.
- **Staging area (index):** Changes selected to be included in the next commit.
- **Commit:** A saved snapshot of staged changes with a unique ID and message.
- **Remote (`origin`):** The linked GitHub URL where you push/pull commits.
- **Save vs. Stage vs. Commit vs. Push:**
  - *Save (`Ctrl + S`):* writes file to disk only.
  - *Stage (`git add`):* picks which changes go into the next snapshot.
  - *Commit (`git commit`):* saves the snapshot locally.
  - *Push (`git push`):* uploads local commits to GitHub.
  - *Pull (`git pull`):* downloads and merges new remote commits locally.
  - *Clone (`git clone`):* copies an existing remote repository to your computer.

---

## 4. Daily VS Code to GitHub Workflow

1. **Pull first (if you ever edited on GitHub or another device):** `git pull`
2. **Practise and test:** Write Python code in VS Code, run it, test edge cases.
3. **Save files:** `Ctrl + S`.
4. **Review changes:** Open VS Code Source Control (`Ctrl + Shift + G`) or run `git status` and `git diff`. Check that no temporary junk or secrets are included.
5. **Stage only relevant files:** Click `+` beside each file (or `git add <file>`).
6. **Write a meaningful commit message:**
   - Good: `fix: reorder elif branches in greeting exercise`
   - Good: `feat: add CLI calculator with zero-division check`
   - Good: `docs: log boundary-case mistake in notes`
   - Avoid: `update`, `changes`, `done`, `final`
7. **Commit:** `git commit -m "..."` (or Commit button in VS Code).
8. **Push:** `git push`
9. **Verify:** Refresh GitHub in the browser and confirm your changes look right.

Do **not** enable automatic commit/push tools while learning. Manual review catches bugs and accidental secrets, and builds real engineering habit.

*(Quality rule: if you studied notes or watched a lecture without meaningful code changes, skip committing—do not make empty commits just for a green graph.)*

---

## 5. Common Git Commands Reference

| Command | What It Does |
| --- | --- |
| `git --version` | Checks if Git is installed |
| `git config --global user.name "Your Name"` | Sets commit author name |
| `git config --global user.email "you@example.com"` | Sets commit author email |
| `git init` | Initializes a new local Git repo in the current folder |
| `git status` | Shows modified, staged, and untracked files |
| `git diff` | Shows line-by-line unstaged changes |
| `git add <file>` | Stages a specific file |
| `git commit -m "message"` | Creates a commit from staged changes |
| `git log --oneline -n 10` | Shows the last 10 commits compactly |
| `git remote -v` | Shows linked remote repository URLs |
| `git remote add origin <url>` | Links local repo to a GitHub remote named `origin` |
| `git push -u origin main` | First push, linking local `main` to remote `main` |
| `git push` | Uploads new local commits |
| `git pull` | Fetches and integrates remote commits |
| `git clone <url>` | Copies a remote repository locally |

---

## 6. Branches, Pull Requests, and Merge Conflicts

Introduce these once your daily `add` / `commit` / `push` flow feels automatic:

- **Branch:** An isolated line of work so you can experiment without breaking `main`.
  - Create & switch: `git switch -c feature-task-manager`
  - Switch back: `git switch main`
- **Merge:** Combine changes from another branch into your current branch (`git merge feature-task-manager`).
- **Merge conflict:** Happens when the same line changed in two branches. Git pauses and inserts markers (`<<<<<<<`, `=======`, `>>>>>>>`). Read both sides, keep the right code, remove the markers, test the code, then `git add` and `git commit`.
- **Pull Request (PR):** A GitHub review workflow proposing to merge a branch into `main`. Used in teams to review code and run checks before merging.

---

## 7. Protecting Secrets and Company Code

**Never commit to a public repository:**
- API keys, passwords, tokens, database URLs
- `.env` files or credential JSON files
- Proprietary employer/internship source code, schemas, or client data
- Real personal details (phone numbers, home addresses, private DOB)
- Virtual environments (`.venv/`), caches (`__pycache__/`), or temporary files

**Starter `.gitignore` for Python projects:**
```gitignore
# Virtual environments
.venv/
venv/

# Python cache and build files
__pycache__/
*.py[cod]
.pytest_cache/

# Environment variables and secrets
.env
.env.*
*.pem
*.key

# OS and editor noise
.DS_Store
Thumbs.db
```

Note: `.gitignore` only ignores *untracked* files. If a secret was ever committed and pushed, assume it is compromised and **revoke/rotate the key immediately**.

---

[Previous: Quick Reference Cheat Sheets](03-quick-reference-cheatsheet.md) | [Next: DSA and Interview Preparation](05-dsa-and-interviews.md)
