# Assignment 11 Answer Key — Final Project Part II

## File Setup

- Same repository as Week 10: the student's fork of `python-intro-final-project`, **not** `python-intro-homework`. Week 11 continues on the **same feature branch as Week 10** (`week-10-final-project`, unless the class workflow uses another name; there is no new `week-11` branch). Students update the Week 10 PR (or open a fresh PR from that same branch), then **merge it** so the final work is on `main`.
- **Submission is different this week: URL1 = the repository link** (`https://github.com/<username>/python-intro-final-project`), **not** a PR link. A link to `python-intro-homework` means the project is in the wrong repo: do not fail the code, but tell the student to contact their CIL or a mentor to move it. The video link goes in the PR description **and** the README (not assessed).
- Combined commit history across both weeks should show incremental progress; Week 10 commits must **not** be squashed.
- Student does **ONE** track, not both. The PR description or README states which (A or B).
- Repo must contain `main.py`, `test_main.py` (Week 10 tests plus the new extension tests), any other `.py` files, `requirements.txt`, `README.md`, and the track deliverable: a `.png` (Option A) **or** a sample `.csv` (Option B).
- **This week's code contains both weeks' work.** Week 10's fetching, parsing, CLI, and tests are expected to be present. Do not re-grade them, and never ask the student to remove or squash them.
- Extension is built on the Week 10 project — output varies by student's chosen API. Grade on structure and correctness, not exact values.

---

## Universal Requirements — apply to BOTH tracks

**Modular design — Subjective**

**Passing:** extension logic lives in dedicated function(s) with clear parameters and return values, separate from Week 10 code (e.g. a `make_chart()` / `clean_data()` / `export_to_csv()` function called from `main.py`).
**Failing:** extension logic dumped inline into an existing function or written as one top-level script block with no reusable function.

**Standard library beyond `csv` — Objective**

**Correct if:** at least one standard-library module *other than* `csv` is imported and actually used for something real (`os`/`os.path` for file paths, `datetime` for timestamps, etc.). `matplotlib` is third-party and does **not** satisfy this.
**Common miss:** importing a module but never using it; assuming `csv` (Option B) or `matplotlib` (Option A) counts — neither does. Option A students in particular often forget this rule since their track adds no stdlib naturally.

**Version control — Subjective**

**Passing:** multiple commits across the two weeks, submitted via PR and merged.
**Failing:** all extension work in a single commit, or Week 10 history squashed away.

**Testing (`test_main.py`) — Objective + Subjective**

**Objective (hard rules):** the Week 10 tests are still there, new `test_` functions test the extension's **data function**, no test calls the API or uses `requests`, and every test from both weeks would pass. Extension tests may sit in `test_main.py` or in a second `test_`-prefixed file.

**Passing (Option A):** at least three tests for the function that prepares the chart data (counts per category, a total, a sorted or top-N list): a normal case with expected values the student can work out by hand from the sample records, an empty list, and one more case that could go wrong (a missing field, more records than the chart shows, a tie). The chart-drawing function does not need a test.
**Passing (Option B):** at least one test for each cleaning decision described in `## Data Cleaning Decisions`, and at least three in total. Each test passes in a few hand-written records with exactly the problem that decision handles. Compare the README's decisions with the tests, and flag a decision that no test checks. The export function does not need a test.
**Failing:** no extension tests; tests that open or inspect the PNG or CSV file instead of testing the data function; tests that call the API; an `assert` that clearly would not match what the function returns (the reviewer cannot run `pytest`, so check by reading).

**Watch:**
- **Testing the picture instead of the data.** If the chart code has no separate data function (the counting is done inside the plotting code), there is nothing to test. That is a Modular Design problem as well as a Testing one: the fix is to split out a function that returns the numbers.
- **matplotlib at the top level** of a module that `test_main.py` imports. Importing it is fine, but drawing or saving at the top level runs during the tests (and `plt.show()` can hang). Drawing belongs inside a function called from `main()`.
- **Option B decisions without tests**, or tests whose records do not contain the problem the decision handles (so the test would pass even without the cleaning code).

---

## Option A — Visual Analysis (Matplotlib)

*Grade this section only if the student chose Option A.*

**Chart renders and answers a stated question — Objective**

**Correct if:** running the project produces a saved **PNG** file, and the chart visualizes a specific question the student poses about their data (e.g. "Top 10 countries by population"). The chart must be built from the project's already-processed data, not hardcoded lists.
**Common miss:** no PNG saved (only `plt.show()`); `plt.savefig()` called *after* `plt.show()`, producing a blank image; chart still using the lesson's fake `["Category A", ...]` data.

**Chart type fits the data question — Subjective**

**Passing:** chart type suits categorical-vs-count data (a bar chart is the taught/expected default and is fine).
**Failing:** a chart type that misrepresents the data for the stated question (e.g. a line chart implying continuity across unordered categories).

**Labeling and readability — Subjective**

**Passing:** descriptive title (states the question), x- and y-axis labels (units where relevant), readable tick labels; long/overlapping labels rotated (`plt.xticks(rotation=...)`) or `tight_layout()` used.
**Failing:** unlabeled axes, no/generic title, or tick labels cut off or overlapping into unreadability.

**README `## Visualization` section — Subjective**

**Passing:** 3–5 sentences covering what question the chart answers, the main takeaway, and why that chart type. (Written deliverable — assess it lives here, but the video rationale itself is not graded.)
**Failing:** section missing, or a bare description of the code with no takeaway or type justification.

---

## Option B — Data Pipeline (CSV export)

*Grade this section only if the student chose Option B.*

**Produces a well-structured CSV via `csv` module — Objective**

**Correct if:** running the project writes a **CSV** file using **`csv.DictWriter`** with a header row (`writeheader()`) and consistent columns per record. The assignment and rubric name `csv.DictWriter` exactly, so `csv.writer` or manual string joining does not meet the requirement. Cleaning happens in a dedicated function; export is separate. A sample exported `.csv` is committed.
**Common miss:** `csv.writer` or hand-building CSV with string joins/`print`; no header row; `open(..., newline="")` omitted (blank lines between rows on some platforms).

**Data cleaning handles edge cases — Subjective**

**Passing:** applies the per-field framework — missing keys via `.get()` with sensible defaults, type coercion wrapped in `try/except (ValueError, TypeError)`, and invalid records either filled with a documented default or filtered out before writing. Original records not mutated.
**Failing:** direct `record["key"]` access that will `KeyError` on missing fields; no type handling where the API returns inconsistent types; bad/empty/`"N/A"` records written through unchanged.

**CSV structure and headers — Objective**

**Correct if:** every row has the same fields in the same order, headers match the dict keys, and only the intended fields are exported (nested dicts/lists flattened or dropped, not written raw).
**Common miss:** raw nested dict/list dumped into a cell; header row missing or not matching keys.

**README `## Data Cleaning Decisions` section — Subjective**

**Passing:** 3–5 sentences covering which fields were included/excluded, what was done with missing/invalid values (skip vs. default), and any type coercion. Reflects genuine decisions, not a code walkthrough.
**Failing:** section missing, or restates the code without explaining the choices.

---

## README, requirements, and video — apply to BOTH tracks

**README — Objective**

**Correct if:** `README.md` has all seven pieces: project description, API used, how to run, CLI interactions, which extension track was chosen, the track's written section (`## Visualization` or `## Data Cleaning Decisions`), and the video demo link. Do not fail a different heading level if the section is clearly present.
**Common miss:** the video link is only in the PR description; the extension track is never named.

**requirements.txt — Objective**

**Correct if:** it lists every third-party package used, including `requests` and `pytest` from Week 10. Option A students must also have `matplotlib`. Version numbers vary.
**Common miss:** `matplotlib` installed but `requirements.txt` never updated.

**Video demo — not assessed here**

A 2–4 minute recording that runs the project live, shows the chart or CSV, explains one decision, **shows the test that checks that decision and runs `pytest`**, and says what the student would add with more time. Do not fail the code submission for anything about the video.
