# Week 8 — Errors and Debugging (Mentor Summary)

## Key concepts taught
- **Syntax vs. runtime errors** — syntax errors stop the program from starting; runtime errors ("exceptions") happen mid-execution. Week is entirely about runtime errors.
- **Common exceptions** — table of the usual suspects (`ValueError`, `TypeError`, `KeyError`, `IndexError`, `FileNotFoundError`, `ZeroDivisionError`, `AttributeError`). Goal is recognition, not memorization.
- **try/except/else/finally** — catch a *specific named* exception; `as e` to inspect the object; `else` for the success path; `finally` for cleanup. Broad `except Exception` is discouraged except for genuinely unpredictable failures (e.g. network).
- **raise** — signal invalid input from inside a function; error propagates to caller.
- **logging module** — levels (DEBUG/INFO/WARNING/ERROR), `basicConfig(level=...)` as a threshold; framed as the mature alternative to `print` for developer-facing output.
- **Defensive programming** — anticipate vs. react. Input validation with `isinstance`/range/emptiness checks; **guard clauses** (early return, flat happy-path); explicit `None` checks before use.
- **Fail loud, not silent** — `except: pass` is banned; always log/print/return-default/re-raise.
- **assert** — students already used `assert` as a test in Weeks 6–7. This week adds `assert` *inside* code for programmer-assumption checks during development; `-O` disables those, so not for production/user validation. In test files, `assert` is normal.
- **Graceful degradation** — wrap risky I/O (file reads, network) in `try/except`, return safe defaults (`[]`, `""`), separate risky-work function from display function.
- **pip / venv / requirements.txt** — pip↔PyPI; why global installs cause version-conflict and reproducibility problems; `python3 -m venv .venv`, activate/deactivate, `pip freeze > requirements.txt` and `pip install -r`. The homework repo's own `requirements.txt` (maintained by CTD, pins `pytest`) is the concrete example.
- **pytest (new lesson 5)** — test files and functions named `test_`; running `pytest`; reading pass and failure reports bottom-up (`>` line, `E` lines with returned vs expected); success-path and failure-path tests; `if __name__ == "__main__":` so `input()` does not break test imports; common problems table. This lesson is also the testing on-ramp linked from Py100 Week 1 and Py200 Week 1.

## The assignment — "Errors & Debugging"
Students do Read First, four warmups, and a defensive CSV reader, on an `assignment-8` branch in `week-8/assignment-8/`.

- **Read First (new, `read_first.txt`)** — Task A: a `total_amount()` with a bare `except: pass` prints `Total: 21.25` and silently drops two rows: one bad value (`ValueError`) and one misspelled key (`KeyError`). Students narrow it to `except ValueError`, see the program crash on the typo, and judge whether the crash is better than the silent wrong total (the course's first judgment call). Task B: read a provided `pytest` failure report for a buggy `apply_discount()` (reading only, no running).
- **Warmup 1** (`warmup1.py`) — `safe_divide()` returns `None` on `ZeroDivisionError`; input program inside `if __name__ == "__main__":`.
- **Warmup 2** (`warmup2.py`) — open a missing file, catch `FileNotFoundError`.
- **Warmup 3** (`warmup3.py`) — `pip install -r requirements.txt` from the homework repo, paste `pytest --version` and `pip freeze`, print `pytest.__version__`.
- **Warmup 4** (`test_warmup1.py`) — at least three `pytest` tests for `safe_divide`: two success-path, one failure-path (`None` on zero); paste the summary line.
- **Removed:** the old input-validation warmup (it repeated Week 5) and the `requests` install warmup (Week 9 installs `requests`).
- **Mini-project** (`mini_project.py`) — read `../data/messy_data.csv` with `csv.DictReader`, guard file existence, process each row in try/except catching `ValueError` (bad `amount`) and `KeyError` (missing column), track attempted/parsed/skipped counts, and print a formatted report with per-row skip reasons.
- **Video reflection** (3–5 min) — syntax vs. runtime error example; explain row-by-row (vs. whole-loop) exception handling; demo venv setup and why `requirements.txt` matters. Submit PR link (URL1) + video link (URL2).

## Likely trouble spots
- **Local-env prerequisite (Warmup 3)** — this is the first time students must have a *working* venv on their own machine to install a real package. Activation differs by OS (`source .venv/bin/activate` vs `.venv/Scripts/activate`); Windows students especially get stuck. If their Week 2 setup was shaky, this surfaces now. Note pip/venv are introduced *conceptually* only — expect gaps in mechanics.
- **Broad except / silent swallowing** — students reflexively write `except:` or `except Exception: pass`. Lesson bans it, but old habits persist; watch for it in the mini-project.
- **Mini-project extra-column trap** — `csv.DictReader` puts extra fields under a `None` key rather than raising, so a `KeyError` never fires for extra columns. Hint 2 tells them to check `if None in row` as a *separate guard before* the try/except. Students who rely on catching an exception for this case will miss Row 7-style failures.
- **pytest setup** — `command not found: pytest` (venv not active), `no tests ran` (file or function not named `test_`), and the `OSError` about stdin (top-level `input()` in `warmup1.py`). The lesson's Common Problems table covers all three.
- **Changing tests to make them pass** — when a test fails, some students edit the expected value. Ask them which one is wrong, the code or the test, and how they know.
- **Row-by-row vs. whole-loop try/except** — the video explicitly probes this; a single try around the whole loop aborts on the first bad row instead of skipping and continuing. Common design mistake.
- **Return-default vs. return-None** — lesson pushes `[]`/`""` over `None` so callers don't branch on type; expect some to return `None` and then crash downstream.
- **assert misuse** — may reach for `assert` on user input; flag that `-O` disables it.
- **Git workflow** — same recurring pitfalls (committing to `main`, missing upstream on first push, PR base pointing at the CTD upstream instead of their fork).
