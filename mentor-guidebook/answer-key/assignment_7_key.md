# Assignment 7 Answer Key — Text Data and Modules

## File Setup

- Forked `python-intro-homework` repo, `assignment-7` branch, work in a `week-7/assignment-7/` folder. PR from `assignment-7` into `main`. **URL1** = PR link; URL2 = video (not assessed).
- Seven files expected: `read_first.txt`, `warmup1.py`–`warmup4.py`, `mini_project.py`, and the generated `food_report.txt`. A practice file and the Read First output files (`quiz_scores.csv`, `visits.txt`) may or may not be present; either is fine.
- Data files (provided in `week-7/data/`, referenced as `../data/...`): `notes.txt`, `students.csv`, `expenses.csv`. These are not in the student's folder — paths use `../data/`.
- `argparse` and `try/except` are **deferred**. File-existence guarding is done with `os.path.exists()`, not exception handling. Flag a student who wraps `open()` in `try/except` — not wrong, but ahead of the curriculum; the intended tool is `os.path.exists()`.

---

## Read First — Task A: Who has the top score? — **Graded on the explanations and fixes**

Uses a student-created `quiz_scores.csv` (`name,score` / `Ana,9` / `Ben,10` / `Cleo,7`).

| Stage | Output |
|---|---|
| As written | `Top student: name with score` |
| After `next(reader)` | `Top student: Ana with 9` |
| After converting to `int` | `Top student: Ben with 10` |

**First bug:** `csv.reader` returns the header row as a normal row. The string `"score"` is greater than `""`, and letters sort after digits, so the header "wins."
**Second bug:** the scores are strings. Strings are compared character by character, so `"10"` < `"9"` because `"1"` comes before `"9"`.
**Final fix:**

```python
import csv

best_name = ""
best_score = -1
with open("quiz_scores.csv") as file:
    reader = csv.reader(file)
    next(reader)
    for row in reader:
        score = int(row[1])
        if score > best_score:
            best_name = row[0]
            best_score = score

print("Top student:", best_name, "with", best_score)
```

**Common misses:** adding `int()` but leaving `best_score = ""`, which causes a `TypeError` (`'>' not supported between instances of 'int' and 'str'`). That is a good thing for a student to hit and explain. Switching to `csv.DictReader` is also fine if the rest of the code matches.

## Read First — Task B: Where did the visitors go? — **Graded on the explanations and fix**

Real output: `Cleo` only.
**Explanation:** `"w"` mode overwrites the file every time it opens, so each call erased the previous name.
**Fix:** `"a"` instead of `"w"`. Output: `Ana`, `Ben`, `Cleo`.
**Second run:** the file now has six lines (the three names twice), because `"a"` adds to whatever is already there, including the first run's names.
**Mentor note:** question 5 is the judgment part: append mode is right for a log, but it means a test run leaves data behind. Students who notice this are thinking about how the program will really be used.

---

## Warmup 1: Read a Text File Line by Line — **Objective**

`with open('../data/notes.txt')`, iterate, `.strip()`, print numbered lines:

```
Line 1: Python is great for working with files.
Line 2: You can read, write, and append text.
Line 3: The 'with' statement keeps things clean.
Line 4: Always close your files when you're done.
```

**Correct if:** uses a `with` block, strips the trailing newline, and prepends a line number.
**Common miss:** no `.strip()` → blank lines between rows (double-spaced output); manual line counter off by one, or `enumerate` starting at 0.

## Warmup 2: Parse a CSV with a Function, and Test It — **Objective**

```python
import csv

def load_students(path):
    students = []
    with open(path) as file:
        reader = csv.DictReader(file)
        for row in reader:
            row["score"] = int(row["score"])
            students.append(row)
    return students

students = load_students("../data/students.csv")

assert len(students) == 5
assert students[0]["name"] == "Jazmine"
assert students[0]["score"] == 88

for student in students:
    print(f"{student['name']}: {student['score']}")
```

**Correct if:** the function returns the list (does not print it), converts `score` with `int()` inside the function, there are at least three asserts (count, first name, first score as the integer `88`), and the file runs without an `AssertionError`. The provided CSV has 5 data rows.
**Common misses:** counting the header row (`assert len(students) == 6`); converting the score in the print loop instead of inside the function, so the score test fails; writing `assert students[0]["score"] == "88"`, which tests for the string and would pass without the conversion. That last one is the important one to catch: a test that passes with the bug present is not testing anything.

## Warmup 3: Use the os Module — **Objective**

Three prints in one script:

```
/absolute/path/to/assignment-7        # from os.getcwd(), student-specific
expenses.csv found.
../data/expenses.csv
```

**Correct if:** all three run — `os.getcwd()`, an `os.path.exists('../data/expenses.csv')` check printing the found/not-found message, and `os.path.join('..', 'data', 'expenses.csv')`.
**Common miss:** hard-coding the "found" message instead of branching on `os.path.exists()`; building the join path by string concatenation instead of `os.path.join()`. The exact `getcwd()` output is machine-specific — don't grade its value.

## Warmup 4: Use the datetime Module — **Objective**

`datetime.now()` + `.strftime("%B %d, %Y")`:

```
Today is April 24, 2026.
```

(Date will match the day they ran it.)

**Correct if:** uses `.strftime` with full month name (`%B`), numeric day, four-digit year, wrapped in the sentence with trailing period.
**Common miss:** manual date string; wrong format codes (`%m`/`%M` mix-up, `%y` two-digit year). A zero-padded day (`April 04`) is acceptable.

## Part 2: Mini-Project — Expense Report Generator — **Objective** (with minor subjective formatting)

Guard with `os.path.exists()`, read `../data/expenses.csv` with `csv.DictReader` into a list of dicts, cast `amount` to `float`, filter to `category == "Food"`, sum, and write `food_report.txt`:

```
Food Expense Report — generated August 10, 2026
2024-03-01: $54.3
2024-03-03: $8.75
2024-03-05: $42.0
2024-03-07: $67.2
2024-03-09: $13.4
Total: $185.65
```

(From the shipped `expenses.csv`: five Food rows, total **$185.65**. The generated-date line reflects the run day. Per-line amounts show as raw floats — `$54.3` not `$54.30` — unless the student applies `:.2f`; see the per-line trap below.)

**Correct if:** existence check happens **before** opening; rows read via `DictReader`; `amount` converted with `float()`; only `Food` rows written; total computed (not hard-coded) and formatted to 2 decimals (`:.2f`).

**Common miss:**
- **Per-line amount trap:** printing the raw float gives `$54.3`, not `$54.30`. The header/total spec forces 2 decimals on the total; a careful student also formats each line with `:.2f`. Accept either, but note if line amounts drop trailing zeros.
- Filtering on the string before casting is fine; forgetting `float()` → `TypeError` or string-concatenated "sum".
- **`None`-key / extra-column trap:** `expenses.csv` has a `description` column the report ignores. If a student uses `csv.reader` with positional indexes and miscounts columns, `amount` (index 3) gets misread. With `DictReader`, a trailing blank line in the CSV yields an empty/`None`-valued row — casting `float(None)`/`float('')` will crash; a robust solution skips empties. Watch for this if the file ends with a newline.
- No existence guard, or opening the file first and only then checking.

**Formatting (subjective):** exact spacing, em-dash vs hyphen in the header, and whether the report ends with a newline are free — accept any clean, readable layout matching the three-part structure.

**Extension (ungraded):** generalizing to any category (e.g. `transport_report.txt`) is optional — do not weight it.
