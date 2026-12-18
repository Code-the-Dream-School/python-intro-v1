# Assignment 8 Answer Key — Errors and Debugging

## File Setup

- Forked `python-intro-homework` repo → `assignment-8` branch off `main` → work in `week-8/assignment-8/`.
- Files expected: `read_first.txt`, `warmup1.py`, `warmup2.py`, `warmup3.py`, `test_warmup1.py`, `mini_project.py`. A practice file for Read First Task A may or may not be present; either is fine.
- Changes from the previous version: "Validate Numeric Input" was removed (it repeated Week 5's input-validation warmup). The `requests` virtual-environment warmup became "Install `pytest`", which installs from the homework repo's `requirements.txt` (Week 9 still installs `requests` itself). Safe Division is now a function, so Warmup 4 can test it with `pytest`.
- **URL1** = PR link (`assignment-8` → `main`, into their own fork); URL2 = video (not assessed).

---

## Read First — Task A: The program that never complains — **Graded on the explanations, fix, and judgment**

Real output: `Total: 21.25` (Alice 12.50 + Bob 8.75).

**Rows not counted:**
- Cleo: `"abc"` cannot be converted, so `float()` raises `ValueError`. This is the bad input the programmer expected.
- Dev: the key is misspelled `"ammount"`, so `row["amount"]` raises `KeyError`. This is a bug in the data that someone needs to know about.

**Fix:**

```python
        except ValueError:
            print("Skipping", row["name"], "- amount is not a number")
```

The fixed program prints `Skipping Cleo - amount is not a number`, then stops with `KeyError: 'amount'` on Dev's row.

**Judgment (question 5):** there is no single right answer, but a strong answer says the crash is more useful: the original program printed a wrong total with total confidence, and nobody would know Dev's 20.00 was missing. The crash points straight at the misspelled key. Students who argue "the crash is worse for the user" should also see that the silent total was wrong. This is the course's first judgment call, so reward clear reasoning more than the side chosen.
**Common misses:** naming only Cleo (missing the typo); fixing the typo in the data instead of changing the `except` block (that fixes this data but not the hidden-error problem).

## Read First — Task B: Read a test report — **Objective**

1. 1 passed, 1 failed.
2. `test_twenty_percent_off`.
3. Returned `49.8`; expected `40`.
4. The bug is in `discount.py`. 20% off a price of 50 is 40, so the test's expected value is right and the function's result is wrong.
5. `apply_discount(50, 0)` computes `50 - 0 / 100`, which is 50, so the wrong formula gives the right answer when the percent is 0.
6. `return price - price * percent / 100` (or `return price * (1 - percent / 100)`).

**Common misses:** reading `assert 49.8 == 40` backwards (the left side is what the code returned); blaming the test.

---

## Warmup 1: Safe Division Function (`warmup1.py`) — **Objective**

```python
def safe_divide(numerator, denominator):
    try:
        return numerator / denominator
    except ZeroDivisionError:
        return None


if __name__ == "__main__":
    a = float(input("Enter the numerator: "))
    b = float(input("Enter the denominator: "))
    result = safe_divide(a, b)
    if result is None:
        print("Can't divide by zero — please try a non-zero denominator.")
    else:
        print(f"{a} ÷ {b} = {result}")
```

**Correct if:** `safe_divide` catches `ZeroDivisionError` inside the function and returns `None`; the `input()` lines are inside the `if __name__ == "__main__":` block.
**Common misses:** printing the message inside `safe_divide` instead of returning `None` (Warmup 4's failure-path test then has nothing to check); `input()` at the top level, which makes `pytest` fail with `OSError: pytest: reading from stdin while output is captured!` in Warmup 4.

---

## Warmup 2: Handle a Missing File (`warmup2.py`) — **Objective**

Attempt to open `../data/missing.txt`; catch `FileNotFoundError`.

Expected output:
```
Error: "missing.txt" was not found. Please check the file path and try again.
```

**Correct if:** `open()` wrapped in `try`/`except FileNotFoundError`; prints a helpful message, no traceback.
**Common miss:** catching `IOError`/`OSError`/`Exception` broadly (acceptable but less precise); reads the file inside `try` but prints error outside the `except`; forgetting the file is intentionally absent and "fixing" it by creating it.

---

## Warmup 3: Install `pytest` (`warmup3.py`) — **hybrid (Objective output / Subjective setup)**

Activate the venv, run `pip install -r requirements.txt` from the top of the homework repo, then paste `pytest --version` and `pip freeze` output as comments in a script that prints `pytest.__version__`.

Expected output (version depends on the pin in the homework repo's `requirements.txt`, currently `pytest==8.3.4`):

```
pytest version: 8.3.4
```

**Correct if:** the script imports `pytest` and prints `pytest.__version__`; the pasted `pip freeze` output includes `pytest` and its dependencies (`iniconfig`, `packaging`, `pluggy`).
**Common misses:** hardcoding the version string; `pip freeze` output without `pytest` (installed outside the active venv); committing the `.venv/` folder.
**Env gotchas:** the venv from Week 2 lives in the student's `working/` folder, not inside the homework repo. That is fine: an active venv stays active when they `cd` into the homework repo. `command not found: pytest` almost always means the venv is not active.

---

## Warmup 4: Test Your Safe Division Function (`test_warmup1.py`) — **Objective**

```python
# 3 passed in 0.01s
from warmup1 import safe_divide


def test_whole_number_result():
    assert safe_divide(10, 2) == 5


def test_decimal_result():
    assert safe_divide(10, 4) == 2.5


def test_divide_by_zero_returns_none():
    assert safe_divide(10, 0) is None
```

**Correct if:** at least three `test_` functions, at least two on the success path (one with a non-whole result), at least one checking that a zero denominator returns `None`, and a pasted summary with no failures.
**Common misses:** a test file whose name does not start with `test_` or end with `_test` (for example `warmup1_tests.py` or `tests.py`), or test functions without the `test_` prefix (`no tests ran`) — note that `warmup1_test.py` **does** run, because pytest collects both `test_*.py` and `*_test.py`, but the assignment asks for `test_warmup1.py`; `ModuleNotFoundError` from running `pytest` in a different folder than `warmup1.py`; the `OSError` from top-level `input()` (see Warmup 1).

---

## Part 2: Mini-Project — Defensive CSV Reader (`mini_project.py`) — **hybrid (Subjective structure / Objective behavior)**

Reads `../data/messy_data.csv` with `csv.DictReader`, processes each row in its own `try`/`except`, collects clean rows, prints a summary. Counts below are exact for the shipped file (14 rows → 9 parsed, 5 skipped); the core skill being graded is the row-by-row handling, not exact wording.

Required behavior:
- File existence guarded with `try`/`except FileNotFoundError`; prints an error and stops if missing.
- `csv.DictReader` used to read rows.
- Each row processed in its own `try`/`except` catching at minimum `ValueError` (bad `float(amount)`) and `KeyError` (missing column).
- Extra-column rows guarded separately: `None in row` check (DictReader stores overflow fields under the `None` key rather than raising) — see Hint 2.
- Successful rows collected into a list of dicts.
- Summary printed: rows attempted / parsed / skipped, a list of skipped rows with reasons, and the clean data.

Expected summary for the shipped file:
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
  David | Utilities | $45.00
  Frank | Transport | $22.30
  Hana | Utilities | $88.00
  Ivan | Food | $6.40
  Jess | Transport | $14.20
  Lena | Food | $9.80
  Nina | Utilities | $33.60
```
The 5 skips are: Carol & Karl (empty amount), Eve (`not_a_number`), Marco (`fifteen`), and Grace (extra column — amount `15.00` is valid, but the trailing `extra_field` lands under the `None` key). Grace is the one caught by the `None in row` guard rather than the `try/except`. **Row numbers depend on how the student enumerates** — the assignment's `3/5/7/11/13` assumes `enumerate(reader, start=1)`; a `start=0` or header-counting choice shifts them. Grade the counts and reasons, not the exact indices.

**Grade on:**
- Row-by-row try/except (per-row, not one block around the whole loop) so one bad row doesn't abort the rest — this is the core skill being assessed.
- Specific exceptions caught (`ValueError`, `KeyError`), not a bare `except:`.
- The `None in row` guard for extra columns (or an equivalent field-count check). Missing this is the most common defect since DictReader won't raise on it.
- Counts are internally consistent (attempted = parsed + skipped) and skipped rows report a reason.

**Common miss:** single `try`/`except` wrapping the entire loop (one bad row ends processing); no `None`-key guard for extra columns; catching `Exception` broadly and hiding real bugs; `enumerate()` row numbers off by one (header row) — minor, note but don't fail; not stopping cleanly when the file is absent.
