# Assignment 2 Answer Key — CLI and Professional Environment

## File Setup

- Work happens in the student's **forked** `python-intro-homework` repo (URL should read `github.com/their-username/...`, not `Code-the-Dream-School`), on an `assignment-2` branch, inside a `week-2/assignment-2/` folder.
- Six files: `read_first.txt`, plus five scripts run locally from the terminal: `warmup1.py`, `warmup2.py`, `warmup3.py`, `warmup4.py`, `mini_project.py`.
- Submitted as a **pull request** from `assignment-2` into `main` **on their own fork**. **URL1** = the PR link; URL2 = video (not assessed). If the PR URL contains `Code-the-Dream-School`, it's pointed at the wrong base.
- The warmups require students to **paste the terminal command(s) and output as comments** in the `.py` files. That pasted text is the proof-of-work — for warmups, verify it's plausible and matches what the script actually does.

---

## Read First: Terminal Error Messages — **Graded on the explanations**

Answers go in `read_first.txt`. For each command: the pasted message, which program reported it, and what went wrong. The exact text varies by operating system and terminal, so compare the meaning, not the wording. Sample messages:

| Command | bash / Git Bash | zsh (macOS default) | Reported by | What went wrong |
|---|---|---|---|---|
| `python not_a_real_file.py` | `python: can't open file '/full/path/not_a_real_file.py': [Errno 2] No such file or directory` | same | Python | There is no file with that name in the current folder. |
| `pyhton --version` | `bash: pyhton: command not found` | `zsh: command not found: pyhton` | the terminal | `pyhton` is misspelled, so no program has that name. |
| `cd week-9000` | `bash: cd: week-9000: No such file or directory` | `cd: no such file or directory: week-9000` | the terminal | There is no folder with that name in the current folder. |

On macOS, the Python message may start with a long path to the Python program (for example `/Library/Frameworks/Python.framework/.../Python:`). That path still means Python reported the error.

**Question 4** (the first error, for a file that does exist): the terminal is in a different folder from the file; the name is misspelled or has different capitalization; or the extension is different (`.txt` instead of `.py`). Any two real causes pass.

**Correct if:** all three commands have a message, a program, and an explanation, and question 4 has two causes.
**Common misses:** saying "Python" for all three. The word at the start of the message (`bash`, `zsh`, or the Python path) shows which program reported the error. Students who see this have learned the main point of the task.

---

## Warmup 1: Prove Python Is Working — **Objective**

Prints one line; command + output pasted as a comment at the top:

```python
# Command: python warmup1.py
# Output:  Python is working!
```
```python
print("Python is working!")
```

**Correct if:** script prints `Python is working!` and the comment block shows the `python warmup1.py` command with matching output.
**Common miss:** comment block missing, or pasted output doesn't match the actual `print()`.

## Warmup 2: Navigate with the CLI — **Objective** (with subjective proof-of-work)

Asks for today's date with `input()` and echoes it in a sentence; navigation commands pasted as a comment.

```
What is today's date? April 24, 2026
You said today is April 24, 2026.
```
```python
# Navigation commands I used:
# cd Desktop/python-intro-homework
# cd week-2/assignment-2
```

**Correct if:** uses `input("What is today's date? ")` and prints the entered date back in a sentence; comment shows plausible `cd`/`ls`/`pwd` commands landing in `week-2/assignment-2/`.
**Common miss:** hard-coding the date instead of using `input()`; navigation comment missing or clearly bogus (e.g. paths that don't reach the assignment folder).

## Warmup 3: First Git Commit — **Objective** (with subjective proof-of-work)

Pastes two `git status` outputs (before and after `git add .`) with a short description of the difference, then pastes `git log --oneline` output as a comment, and prints a short "what I learned" message.

```python
# git status before git add:
# On branch assignment-2
# Untracked files:
#   (use "git add <file>..." to include in what will be committed)
#     ./
# nothing added to commit but untracked files present (use "git add" to track)
#
# git status after git add:
# On branch assignment-2
# Changes to be committed:
#   (use "git restore --staged <file>..." to unstage)
#     new file:   read_first.txt
#     new file:   warmup1.py
#     new file:   warmup2.py
#
# What changed: before git add, Git saw the new files but was not
# going to save them. After git add, they are listed as changes to be committed.
```

```python
# git log --oneline output:
# a3f91bc Add warmup1 and warmup2 for week 2
```
```python
print("This week I learned how to run Python from the terminal and commit with Git.")
```

**`git status` reading — correct if:** both outputs are present and the description says the files moved from untracked to "changes to be committed" (any wording). Do not require the terms "staged" or "untracked"; they are taught in Week 3. Before `git add`, Git may list the folder (`./` or `week-2/`) instead of each file. That is correct.
**Correct if:** comment shows real-looking `git log --oneline` output (short hash + message) with at least one meaningful commit, and the script prints a learning message.
**Common miss:** no pasted log, or a placeholder/copy-paste of the example verbatim rather than their own commit.

## Warmup 4: Fix a Script You Did Not Write — **Graded on the explanations** (plus a script that runs)

Students copy a provided tip calculator with a planted bug: `int("40.50")` on line 3. They predict what prints, run it, read the error, explain it, and fix it.

```python
# 1. Prediction: I think "Starting the tip calculator" prints, then an error.
# 2. Error: ValueError: invalid literal for int() with base 10: '40.50'
# 3. Line 3. int() can only convert a string that looks like a whole number,
#    and "40.50" has a decimal point.
# 4. Python stopped at line 3, so lines 4-6 never ran. The tip and total
#    were never printed.
# 5. Output after the fix:
#    Starting the tip calculator
#    Tip: 8.10
#    Total: 48.60
print("Starting the tip calculator")
bill = "40.50"
bill = float(bill)
tip = bill * 0.2
print(f"Tip: {tip:.2f}")
print(f"Total: {bill + tip:.2f}")
```

**Correct if:** the file runs, the bill is still 40.50, the output is `Tip: 8.10` / `Total: 48.60`, and answers 3 and 4 explain the cause and why the later lines did not run. Do not grade the prediction.
**Common misses:** changing the bill to `"40"` so `int()` works (this hides the bug instead of fixing it); predicting that every line before the bug *and* after it prints. The lesson example has the bug on the last line, so "lines after the error never run" is the new idea here.

## Mini-Project: Temperature Converter — **Objective**

Prompts for Fahrenheit, converts with `celsius = (fahrenheit - 32) * 5 / 9`, prints the result rounded to one decimal via an f-string.

```
Enter a temperature in Fahrenheit: 72
72.0°F is 22.2°C.
```
```python
fahrenheit = float(input("Enter a temperature in Fahrenheit: "))
celsius = (fahrenheit - 32) * 5 / 9
print(f"{fahrenheit}°F is {celsius:.1f}°C.")
```

**Correct if:** input cast to a number, the given formula used (no library converter), and output rounded to exactly one decimal (`:.1f` or `round(celsius, 1)`) in an f-string. Check the math: 72 → 22.2, 32 → 0.0, 212 → 100.0.
**Common miss:** integer division or forgetting `float()` (breaks on decimal input); rounding to more/zero decimals; hard-coding a value instead of using `input()`.
