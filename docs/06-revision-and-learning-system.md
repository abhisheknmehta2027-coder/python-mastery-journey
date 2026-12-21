# 06. Revision System, Course Strategy, and AI Policy

[Back to Handbook Home](../README.md) | [Previous: DSA and Interview Preparation](05-dsa-and-interviews.md)

Watching a tutorial feels productive, but lasting skill comes from **active recall**, **spaced repetition**, **fixing real bugs**, and **independent practice**.

## Contents

- [1. How to Revise Python Effectively](#1-how-to-revise-python-effectively)
- [2. The Mistake Notebook Template](#2-the-mistake-notebook-template)
- [3. Weekly Review Template](#3-weekly-review-template)
- [4. Using a Structured Video Course Effectively](#4-using-a-structured-video-course-effectively)
- [5. Using AI Without Becoming Dependent](#5-using-ai-without-becoming-dependent)

---

## 1. How to Revise Python Effectively

Do **not** revise by passively rereading old code or notes. Your brain recognizes familiar lines and tricks you into thinking you remember them.

### The 6-Step Learning Loop

1. **Learn:** Watch or read one small concept.
2. **Practise:** Type and modify examples yourself; break them on purpose to see what happens.
3. **Recall without notes:** Close everything and explain the concept or write a tiny example from memory.
4. **Solve a new problem:** Apply it to a slightly different task you have not seen before.
5. **Review mistakes:** Log any bug, confusion, or wrong assumption.
6. **Revisit later:** Test yourself again using the schedule below.

### Simple Spaced-Repetition Schedule

| Review Checkpoint | What to Do | Time Needed |
| --- | --- | --- |
| **Same day (end of session)** | Write 2–3 lines from memory: what did I learn and what tripped me up? | 5 min |
| **Day 3** | Rewrite 1 key exercise or fix from a blank file without looking. | 10–15 min |
| **Day 7 (weekly review)** | Solve 1 new short problem mixing this week's topics + last week's topics. | 20–30 min |
| **Day 21–30** | Re-check weak items from your mistake notebook. | 15–20 min |

### Balancing New Learning vs. Revision

- **Normal session:** Spend ~70% on new practice and ~30% recalling/fixing older topics.
- **If you forget more than half of last week's topic:** Pause new lessons for one day, revise actively, and re-solve 2 small problems.
- **Minimum viable day (busy days):** Even 20 minutes of revising or solving 1 small problem protects continuity better than a multi-month gap.

---

## 2. The Mistake Notebook Template

Create a file such as `notes/mistakes.md` and log every *repeated* or *surprising* mistake. Keep each entry short and concrete:

```markdown
### YYYY-MM-DD — Short title (e.g., Unreachable elif branch)
- **File / topic:** 14_if-else.py (conditionals)
- **What went wrong:** Placed `elif age >= 25` before `elif age >= 30`, so ages 30+ never reached the second branch.
- **Why it happened:** Did not test boundary values (25, 30, 35) or think about top-down evaluation.
- **Fix / rule to remember:** Order ranges cleanly from most specific (or lowest-to-highest) without overlaps, and test every boundary.
- **Re-tested independently?** No -> [YYYY-MM-DD]
```

Review your top 3–5 recent entries right before solving new exercises.

---

## 3. Weekly Review Template

Run this once a week (for example, Sunday, 30–60 minutes):

```markdown
## Week of YYYY-MM-DD

### 1. What I practiced
- Topics covered:
- Files written / bugs fixed:

### 2. Active recall check (no notes, no AI)
- Topic 1: Could I write a working snippet from memory? (Yes / Partial / No)
- Topic 2: Could I write a working snippet from memory? (Yes / Partial / No)

### 3. Mistakes logged this week
- 

### 4. Status updates (be honest)
- Moved to *Independently Demonstrated*:
- Needs revision next week:

### 5. Single focus for next week
- 
```

---

## 4. Using a Structured Video Course Effectively

Stick to **one** primary structured playlist until you complete Core Python. Switching resources constantly resets progress without deepening skill.

*(Applies directly to a 100-day style Python playlist such as CodeWithHarry's 100 Days of Python Code, or any single structured track you commit to.)*

### How to Handle Each Lesson

1. **Avoid passive watching:** Never watch 5 videos in a row without coding. Stop after **one** lesson (or one sub-topic).
2. **Pause before the solution:** When an exercise appears, pause immediately and follow the [8-step workflow](01-problem-solving-playbook.md#1-how-to-approach-any-python-program) yourself.
3. **Type every line—never copy-paste:** Typing forces you to notice colons, quotes, indentation, and names.
4. **Modify the example:** Change inputs, test boundary cases, and intentionally trigger one error to learn what the traceback looks like.
5. **Take brief notes in your own words:** Write *why* something works and *one common mistake*—do not transcribe slides word for word.
6. **Time ratio target:** Roughly **1 part watching : 2–3 parts coding and experimenting**.
7. **When to move to the next lesson:** Only when you can run the exercise, modify one requirement on your own, and explain every line without replaying the video.
8. **Turn guided exercises into real skill:** Keep course exercises in `01_guided_exercises/`. After every 3–5 lessons, invent or pick 1 small variation and solve it inside `02_independent_practice/` with the video closed.

---

## 5. Using AI Without Becoming Dependent

AI coding assistants (ChatGPT, Antigravity, Gemini, Claude, etc.) are powerful review partners—but they can quietly destroy beginner learning if used to skip thinking.

### Allowed Uses (Builds Independence)
- Asking for a **directional hint** after 10–15 minutes of trying on your own.
- Asking for a **simple explanation** of a concept or error message you read first.
- Asking for a **code review** of code *you already wrote* (naming, bugs, edge cases, readability).
- Asking for **2–3 fresh practice problems** at your current level (without solutions).
- Asking **why** one approach differs from another (for example, `list` vs. `set` lookup).

### Avoid These Habits (Creates Dependency)
- Generating complete practice solutions before attempting them yourself.
- Pasting an error message without reading the last line first.
- Accepting generated code without tracing every line and testing edge cases.
- Using AI autocomplete during foundational practice.

### How to Verify AI-Generated Code or Suggestions

Never trust AI output blindly. Check every snippet for:

1. **Correctness:** Does it pass normal inputs *and* edge cases (0, empty input, boundaries, invalid types)?
2. **Logic order:** Are `if`/`elif` conditions ordered safely with no unreachable branches?
3. **Built-ins & compatibility:** Does it shadow built-ins (`sum`, `list`), use deprecated syntax, or invent methods that do not exist?
4. **Simplicity:** Is it using advanced tricks when a clear loop or condition would be easier to read and maintain?
5. **Security & privacy:** Never paste company proprietary code, API keys, `.env` values, passwords, or private data into external AI prompts.

### The Re-Implementation Rule

If you ever had to look at a solution (from a video or AI) to finish an exercise:

1. Understand *why* every single line is there.
2. Close the solution completely.
3. Write the program again from a blank file.
4. Put it on your **Day 3 revision list** and solve it once more without help.
5. Label any work in your notes honestly: *Independent*, *Hint-Assisted*, or *Needs Revision*.

---

[Previous: DSA and Interview Preparation](05-dsa-and-interviews.md) | [Back to Handbook Home](../README.md)
