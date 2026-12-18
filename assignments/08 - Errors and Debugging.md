# Assignment 8 — Errors & Debugging

## Submission Instructions

1. **Make sure main is up to date:** 
      a. If your assignment last week was successful, be sure that you have merged your open Pull Request.  This will update the `main` branch with your `assignment-7` work so your main branch has a record of all your completed assignments to date. 
      b. In your terminal, use the `git pull origin main` command so your local `main` matches your GitHub `main`.
2. **Create your branch:** From `main`, create a new `assignment-8` branch in your `python-intro-homework` repo.
3. **Create your folder:** Inside `week-8/`, create a new `assignment-8/` folder and do all your work there.
4. **Submit two links in CTD Learns:**
   - **URL1:** A link to your pull request from `assignment-8` into `main`
   - **URL2:** A link to your video reflection

The PR URL should look like `github.com/your-username/python-intro-homework/pull/[number]`, *not the link to your repo homepage*.

---

## Read First: Errors You Cannot See, and a Test Report

This week you will read a program that hides its own errors, and a report from `pytest`, a testing tool you will install later in this assignment.

Write your answers in a plain text file named `read_first.txt` in your `assignment-8/` folder. For Task A, copy the code into a new practice file in the same folder to run it. You do not need to submit the practice file. Task B is reading only.

### Task A: The program that never complains

This function should add up the amounts in a list of rows. Copy it exactly as written:

```python
def total_amount(rows):
    total = 0
    for row in rows:
        try:
            total += float(row["amount"])
        except:
            pass
    return total


rows = [
    {"name": "Alice", "amount": "12.50"},
    {"name": "Bob", "amount": "8.75"},
    {"name": "Cleo", "amount": "abc"},
    {"name": "Dev", "ammount": "20.00"},
]

print("Total:", total_amount(rows))
```

1. **Predict.** What will the program print?
2. **Run.** Run the program and write the real output.
3. **Explain.** Two rows were not counted. For each one, name the row and the error that the `except` block caught and hid. Read the rows carefully.
4. **Fix.** Change the `except` block so that it catches only `ValueError` and prints a message that names the skipped row. Run the program again and paste the new output.
5. **Judge.** Your fixed program now crashes on one of the rows. Is that crash better or worse than the original program, which printed a total and never crashed? Explain your answer in two or three sentences.

### Task B: Read a test report

A student wrote this function and these tests. They are shown here so you can read them. You do not need to run them.

```python
# discount.py
def apply_discount(price, percent):
    """Return the price after taking off a percent (for example, 20 means 20% off)."""
    return price - percent / 100
```

```python
# test_discount.py
from discount import apply_discount


def test_no_discount():
    assert apply_discount(50, 0) == 50


def test_twenty_percent_off():
    assert apply_discount(50, 20) == 40
```

When the student ran `pytest`, they saw this report:

```
============================= test session starts ==============================
platform darwin -- Python 3.12.0, pytest-8.3.4, pluggy-1.7.0
rootdir: /Users/you/python-intro-homework/week-8/assignment-8
collected 2 items

test_discount.py .F                                                      [100%]

=================================== FAILURES ===================================
___________________________ test_twenty_percent_off ____________________________

    def test_twenty_percent_off():
>       assert apply_discount(50, 20) == 40
E       assert 49.8 == 40
E        +  where 49.8 = apply_discount(50, 20)

test_discount.py:9: AssertionError
=========================== short test summary info ============================
FAILED test_discount.py::test_twenty_percent_off - assert 49.8 == 40
========================= 1 failed, 1 passed in 0.01s ==========================
```

Use the "Reading a Failing Test" section of the `pytest` lesson to help you read it. Answer these questions:

1. How many tests passed, and how many failed?
2. What is the name of the test that failed?
3. What value did `apply_discount(50, 20)` return, and what value did the test expect?
4. Is the bug in `discount.py` or in `test_discount.py`? Explain how you know.
5. `test_no_discount` passed, but the function has a bug. Why did that test pass?
6. Write a corrected `return` line for `apply_discount`.

> You are not graded on whether your predictions are correct. You are graded on your explanations, your fixes, and your judgment.

---

## Part 1: Warmup Exercises

Complete each of the following short exercises as a separate file. Data files for this week are in the `week-8/data/` folder — reference them from your `assignment-8/` working directory using the path `../data/filename`.

---

### Warmup 1: Safe Division Function

Write a function `safe_divide(numerator, denominator)` that returns the result of dividing `numerator` by `denominator`. Inside the function, use `try`/`except ZeroDivisionError` so that dividing by zero returns `None` instead of crashing.

Below the function, write a short program that asks the user for two numbers, calls `safe_divide`, and prints either the result or a friendly message when the result is `None`. Put this program inside an `if __name__ == "__main__":` block, so that `pytest` can import your function in Warmup 4 without running the `input()` lines. The example sessions below show the format — your numbers and message wording might differ:

```
Enter the numerator: 10
Enter the denominator: 0
Can't divide by zero — please try a non-zero denominator.
```

```
Enter the numerator: 10
Enter the denominator: 4
10.0 ÷ 4.0 = 2.5
```

**Save as:** `warmup1.py`

---

### Warmup 2: Handle a Missing File

Write a script that attempts to open `../data/missing.txt` (this file does not exist). Use `try`/`except FileNotFoundError` to catch the error and print a helpful message rather than a traceback. The example below shows the format — your message wording might differ:

```
Error: "missing.txt" was not found. Please check the file path and try again.
```

**Save as:** `warmup2.py`

---

### Warmup 3: Install `pytest`

Your `python-intro-homework` repository has a `requirements.txt` file at its top level. It lists the packages for this course, including `pytest`.

1. Activate your virtual environment. Check that you see `(.venv)` at the start of your terminal prompt.
2. Go to the top level of your `python-intro-homework` folder and run `pip install -r requirements.txt`.
3. Run `pytest --version` and `pip freeze`.
4. Write a short script that imports `pytest` and prints its version with `pytest.__version__`. At the top of the script, paste the output of `pytest --version` and the output of `pip freeze` as comments.

The example below shows the format — your version numbers and package list will differ:

```python
# pytest --version output:
# pytest 8.3.4
#
# pip freeze output:
# iniconfig==2.0.0
# packaging==24.2
# pluggy==1.5.0
# pytest==8.3.4
import pytest

print("pytest version:", pytest.__version__)
```

> If you see `command not found: pytest`, your virtual environment is not active, or you installed `pytest` while a different environment was active. The Common Problems table in the `pytest` lesson can help.

**Save as:** `warmup3.py`

---

### Warmup 4: Test Your Safe Division Function

Create a test file named `test_warmup1.py` in your `assignment-8/` folder. Import `safe_divide` from `warmup1` and write at least three test functions:

- At least two tests for the **success path**. Use at least one division that does not give a whole number, such as `10 / 4`.
- At least one test for the **failure path**: dividing by zero returns `None`.

Give each test a name that starts with `test_` and describes what it checks. Run `pytest` from your `assignment-8/` folder, and paste the last line of the report (the summary line) as a comment at the top of `test_warmup1.py`. All of your tests should pass.

Then check that your tests can fail. Change the `return` line in `safe_divide` so that it gives a wrong answer, run `pytest`, and read the failure report. Change the line back before you submit.

**Save as:** `test_warmup1.py`

---

## Part 2: Mini-Project — Defensive CSV Reader

The file `../data/messy_data.csv` contains a mix of valid and invalid rows. Each row should have three fields — `name`, `category`, and `amount` — but some rows have problems: missing values, non-numeric amounts, or extra columns.

Write a script that reads this file defensively and produces a clean summary. Your program must:

1. Wrap the file opening in `try`/`except FileNotFoundError`. If the file is missing, print an error message and stop.
2. Read the file with `csv.DictReader`.
3. Process each row inside a `try`/`except` block. Catch at minimum:
   - `ValueError` — when `amount` can't be converted to `float`
   - `KeyError` — in case a row is missing an expected column. Include this clause even if it never runs while you test: `csv.DictReader` usually fills a missing column with `None` instead of raising, so a `KeyError` may not come up with this data. Catching it is still good defensive practice.
4. Collect successfully parsed rows into a list of dictionaries.
5. Print a summary at the end:

```
=== CSV Report ===
Rows attempted:  14
Rows parsed:      9
Rows skipped:     5

Skipped rows:
  Row 3: ValueError — could not convert '' to float
  Row 5: ValueError — could not convert 'not_a_number' to float
  Row 7: extra column detected — skipped
  Row 11: ValueError — could not convert '' to float
  Row 13: ValueError — could not convert 'fifteen' to float

Clean data:
  Alice | Food | $12.50
  Bob | Transport | $8.75
  ...
```

> **Hint 1:** You can track skipped rows by storing a description of each failure, then printing them at the end. Use `enumerate(reader, start=1)` to get row numbers as you loop, so your first data row is row 1 like the example above.

> **Hint 2:** `csv.DictReader` handles extra fields by storing them under a `None` key rather than raising an exception, so you will need to check if `None in row` as a separate guard before the `try/except`. 

**Save as:** `mini_project.py`

---

## Video Reflection

Record a short video (3–5 minutes) on YouTube, Loom, or a similar platform and share the link in your submission.

Your video should address the following questions. You don't need to cover every sub-point in depth — aim for clear, conversational explanations over a polished script.

1. What is the difference between a syntax error and a runtime error? Give one example of each from your experience this week.
2. Walk through your row-by-row error handling in the mini-project. What exception are you catching, and why does catching it row-by-row (rather than once around the whole loop) matter?
3. Show your virtual environment setup and explain why `requirements.txt` matters when sharing or submitting code.

**Requirements:**
- Keep it to 3–5 minutes
- Use screen sharing to walk through your code when relevant
- Speak in your own words — no need to read from a script

Include the video link in the `URL2` field in the submission form.

---

## Need a GitHub Review?

<details>
<summary>Weekly Git workflow reference (click to expand)</summary>

## Review: The GitHub Cycle

This is your repeatable workflow for every assignment. Wherever you see `assignment-N`, replace `N` with the current assignment number (e.g. `assignment-8`) and use the same branch name in every command for that assignment. 

**Get a clean starting point:**

```bash
git checkout main
git pull origin main
git checkout -b assignment-N   # replace N: e.g. assignment-8
```

`origin` is your fork. `git pull origin main` syncs your local main with your fork on GitHub; it's normal to see "Already up to date."

**Save your progress:**

```bash
git status                    # see what's changed (run this often)
git add .                     # stage all changes
git commit -m "describe what you did and why"
git push origin assignment-N  # send your branch to GitHub
```

Repeat `add → commit → push` as often as you like. Committing often gives you more points to return to if something goes wrong.

**Open your pull request:**

On GitHub, open a pull request from `assignment-N` into main. Confirm the base repository is your own fork (`your-username/python-intro-homework`), not `Code-the-Dream-School`.

**Submit your assignment:**

Use the button on the bottom of your lesson page to submit the link to your pull request.

**Close the loop:**

Assignment successful? You can merge your Pull Request.  

Assignment needs revisions?  Make your corrections on your local branch, and be sure to add, commit, and push them.  No need for a new pull request, when you push the changes your open pull request will reflect those new changes.  Resubmit your work the same way you first submitted - same pull request link too! - and you should see success.  

Problems?  Remember to connect with 1:1 mentors if you are experiencing any trouble with this GitHub Cycle.

Once you merge your pull request, be sure your local `main` branch also gets updated by running the following locally in your terminal:

```bash
git checkout main
git pull origin main          # bring the merged changes back to your local machine
```

**If something looks off:**

* Committed to main by accident? (You forgot to create your branch first.) Make the branch now: `git checkout -b assignment-N` carries your latest commits with it, then continue. Your work isn't lost.
* `git push` says your branch has "no upstream"? You haven't pushed this branch before. Run `git push origin assignment-N` to create it on your fork.
</details>

---

<details>
<summary>Rubric (for AirHub reviewer and mentors)</summary>

### Required Deliverables/Tasks

Work happens in the student's forked `python-intro-homework` repo, on an
`assignment-8` branch, with files inside a `week-8/assignment-8/` folder, reading
the provided data files in `week-8/data/` (reached as `../data/<filename>` from the
working folder). `Example — adapt to your own layout`: the folder path and
repo location are organizational conventions — do NOT fail correct code for
sitting in a different folder or path; the reviewer cannot see the student's
filesystem. **Any path form is acceptable** as long as the right file is opened.
Do not fail a path, and do not fail anything that depends on seeing the provided
data files, since the reviewer cannot read them. Submission mechanics (branch, PR
base) are not graded from the code. This repo is cumulative — folders from earlier
weeks are expected to remain; do not tell the student to remove prior-week work.
Expected files: `read_first.txt`, `warmup1.py`, `warmup2.py`, `warmup3.py`,
`test_warmup1.py`, and `mini_project.py`. Students may also include a practice
file for Read First Task A. Do NOT fail a submission for including it or leaving
it out. This assignment has four warmups, and the fourth one is the test file
`test_warmup1.py`, not `warmup4.py`. The old "Validate Numeric Input" and
"Virtual Environment Setup" (`requests`) warmups were removed; do NOT ask for
them.

- **Read First — Task A: The program that never complains (`read_first.txt`)**
  — five answers. **Grade the explanations, the fix, and the judgment, not the
  prediction.** Do NOT fail a student because a prediction was wrong. The real
  output is `Total: 21.25`. (3) The two rows not counted are Cleo, whose amount
  `"abc"` is not a number (a `ValueError`), and Dev, whose key is misspelled as
  `"ammount"` (a `KeyError`). (4) The fix uses `except ValueError:` and prints a
  message naming the row; the new output prints a message for Cleo, and then the
  program stops with `KeyError: 'amount'` on Dev's row. Accept any message
  wording. (5) This is a judgment question with no single right answer. A sound
  answer says that the crash is better, or at least more useful, because it
  reveals a real bug (the misspelled key) that the original program hid while
  printing a wrong total. An answer that argues the crash is worse passes only
  if it also recognizes that the original total of 21.25 was wrong and that the
  student would not have known.
- **Read First — Task B: Read a test report (`read_first.txt`)** — six answers.
  (1) 1 passed, 1 failed. (2) `test_twenty_percent_off`. (3) It returned `49.8`;
  the test expected `40`. (4) The bug is in `discount.py`: 20% off 50 is 40, so
  the test's expected value is correct, and the function's result is wrong. (5)
  With a 0 percent discount, subtracting `0 / 100` gives the right answer by
  chance, so the bug does not show. (6) A correct line, such as
  `return price - price * percent / 100` or `return price * (1 - percent / 100)`.
  Task B is reading only; do not require evidence that the student ran the code.
- **Warmup 1 — Safe Division Function** — a function
  `safe_divide(numerator, denominator)` that returns the result, catches
  `ZeroDivisionError` inside the function, and returns `None` for a zero
  denominator; then a program inside an `if __name__ == "__main__":` block that
  asks for two numbers, calls the function, and prints the result or a friendly
  message. `Use exactly as written`: the function name `safe_divide`, its two
  parameters, `except ZeroDivisionError` (not a bare `except`), and `None` as the
  zero-denominator return value (Warmup 4's tests depend on these). Required: the
  `input()` calls are inside the `if __name__ == "__main__":` block. `Example —
  adapt to your own layout`: the parameter names may differ as long as there are
  two in that order, and the sample numbers, the `÷` symbol, and all message
  wording are the student's own.
- **Warmup 2 — Handle a Missing File** — attempts to open a file that does not
  exist and catches `FileNotFoundError`, printing a message instead of a
  traceback. `Use exactly as written`: `except FileNotFoundError`. `Example —
  adapt to your own layout`: the message wording — the assignment asks for "a
  helpful message," so any clear message passes; do not require the sample text.
  Required: the script runs to completion without showing a traceback.
- **Warmup 3 — Install `pytest`** — a script that imports `pytest` and prints
  `pytest.__version__`, with the pasted output of `pytest --version` and
  `pip freeze` as comments at the top. Required: `pytest` is imported, its
  version is printed, and both pasted outputs are present, with `pytest` listed in
  the `pip freeze` output. `Example — adapt to your own layout`: **every version
  number and the exact package list depend on the student's machine and install
  date. Do not fail a different version or different packages.** The `pip
  freeze` output may also list other packages the student installed earlier. The
  virtual environment cannot be seen by the reviewer; do not fail its absence.
- **Warmup 4 — Test Your Safe Division Function (`test_warmup1.py`)** — a test
  file that imports `safe_divide` from `warmup1` and has at least three test
  functions whose names start with `test_`: at least two success-path tests, one
  of them with a result that is not a whole number, and at least one
  failure-path test that checks that a zero denominator returns `None`, plus the
  pasted `pytest` summary line as a comment at the top. Required: the tests use
  `assert`, and the pasted summary shows no failures (for example `3 passed`).
  `Example — adapt to your own layout`: test names, test values, and the number of
  tests above three are the student's own. Accept `is None` or `== None` in the
  failure-path test. The "check that your tests can fail" step is practice; do not
  require evidence of it.
- **Mini-Project — Defensive CSV Reader (`mini_project.py`)** — reads a messy CSV
  defensively and prints a summary. Required, because the assignment states each
  step: the file opening is wrapped in `try`/`except FileNotFoundError` (printing
  an error and stopping if missing), `csv.DictReader` reads the file, **each row is
  processed inside its own `try`/`except` inside the loop** (not one `try` wrapped
  around the whole loop), `ValueError` and `KeyError` are both caught, successfully
  parsed rows are collected into a list of dictionaries, and a summary is printed
  at the end. The summary must report rows attempted, rows parsed, rows skipped, a
  list of the skipped rows with a reason for each, and the clean data. `Example —
  adapt to your own layout`: the counts (14 / 9 / 5), the specific skipped-row
  reasons, the row contents, and all labels, spacing, and separators — these come
  from a data file the reviewer cannot read, so check that the summary reports
  each of those five things, not that the numbers or formatting match. Note on
  `KeyError`: `csv.DictReader` usually fills a missing column with `None` rather
  than raising, so a correct submission may have an `except KeyError` clause that
  never fires — require the clause to be present, but do not require evidence
  that it triggered, and do not fail a student for also guarding extra columns
  with a `None in row` check (Hint 2 tells them to).
- **Video reflection (URL2)** — a required submission, but it is not part of the
  code and is not assessed here. Do not fail the code submission for anything
  about the video.

### Optional Deliverables/Tasks

**None.**

</details>
