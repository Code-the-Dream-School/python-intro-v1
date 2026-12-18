# Assignment 10 Answer Key — Final Project Part I

## File Setup

- The project lives in a **new repository**: the student's fork of `python-intro-final-project`, **not** `python-intro-homework`. Work happens on a feature branch named `week-10-final-project`, with a PR into the student's own fork's `main`. **URL1** = PR link (it should start with `https://github.com/<username>/python-intro-final-project/pull/`). The video link goes in the PR description (not assessed).
- If the PR is in `python-intro-homework`, or the repo contains earlier `assignment-N/` folders, the student built the project in the wrong repo. Do not fail the code for this. Point them to Step 4 of the Planning lesson so they can move their work before Week 11. `git remote -v` in the project folder should show `python-intro-final-project`.
- Deliverables: `main.py` (CLI entry point), `test_main.py` (pytest tests for the parsing function), `requirements.txt` (must list `requests` **and** `pytest` at minimum), `README.md` (project title, which API, how to install and run, **how to run the tests**, and a description of the CLI interaction).
- **Incremental commits are a graded expectation.** Expect separate commits for at least these stages: API working, parsing, tests, CLI. A single squashed "final project" commit is a Version Control miss. Commits grouped differently from the suggested four stages are fine.
- No single correct output — this is a project. Grade each section against the requirement. Recommended APIs: REST Countries, Open Library, PokeAPI. Any other API requires Cohort Instructional Leader sign-off (must be free, returns records that fit a list of dicts; a free API key is acceptable if it's kept in an environment variable). REST Countries (`https://api.restcountries.com/countries/v5`) **requires a free API key**, read from the `REST_COUNTRIES_API_KEY` environment variable with `os.environ.get()` and sent as `Authorization: Bearer <key>`. A missing key shows up as a `401`. A key written into a committed file is worth flagging (the repo is public).

---

## Section 1: API Integration — **Objective + Subjective**

**Objective (hard rule):** The program must actually call the API with `requests` and use live data. Hardcoded/pasted JSON or a canned list in `main.py` fails outright. (Sample records in `test_main.py` are expected and are not a violation — see Section 6.)

**Passing has:** `requests.get(URL)`, a status check (`response.raise_for_status()` or an explicit `status_code` check), and `response.json()`; URL held in a variable (or built from args), not buried inline.

**Failing misses:** no status check (bad status silently treated as success); URL/params hardcoded inside the call with no clear organization.

**Note for PokeAPI:** each request returns one Pokémon, so a passing submission must **loop** and make one request per name/ID, appending each result. A single `requests.get` for PokeAPI cannot produce a dataset — flag it.

## Section 2: JSON → List-of-Dicts Transformation — **Subjective**

**Passing has:** a parsing function that pulls the record list from wherever it lives and builds a list of clean dicts with only the relevant fields (3–5). **The parsing function is separate from the fetching function, takes the response data as a parameter, and does not call the API** (this is now a stated requirement, because the tests depend on it).

**Failing misses:** returns the raw response untouched; never isolates the record list; parsing done inside the fetch function, so it cannot be tested without the network.

**Exceeds, not required:** `.get()` (or an equivalent guard) for fields that may be missing. Do not fail a parser that uses `record["key"]` if it works on the student's data — but note that the missing-field test in Section 6 will usually push students toward `.get()`.

**Response-shape confusion to watch:** REST Countries nests records under `data["data"]["objects"]` (with `names.common`, `capitals[0]["name"]`, `area["kilometers"]` nested), and returns at most 100 per request on the free plan — a student who wants every country needs to page with `offset` until `data["meta"]["more"]` is false, otherwise they silently get only the first 25 (default `limit`) or 100; Open Library nests records under `docs`; PokeAPI returns one dict per request. A common bug is iterating the top-level dict instead of the inner list — check they located the list correctly.

## Section 3: Error Handling — **Subjective**

**Passing has:** `try/except requests.exceptions.RequestException` around the network call + status check, showing a clear message instead of a traceback, and returning `[]` (or similar) so the program degrades gracefully.

**Failing misses:** no error handling (raw traceback on connection failure); bare `except:`; or catching something too narrow to cover connection/status errors.

**Watch the level:** the `try/except` should wrap only the request/status lines — not the whole program, and not the parsing function. Over-broad wrapping that swallows parsing/CLI bugs is a code-smell worth noting even if it technically passes.

**Watch the failure value:** whatever the fetch function returns on failure (usually `[]`) must be something the parsing function handles. A parser that starts with `if not data: return []` handles both `[]` and `None`. Without it, a parser that reads a key from a dict response (for example `data["docs"]`) crashes with `AttributeError` or `TypeError` on `[]` — the third required test catches exactly this.

## Section 4: Modular Functions — **Subjective**

**Passing has:** logic split into functions with clear names, parameters, and return values — fetch, process/transform, display, and `main()` orchestrating them. Each function does one job; `fetch`/`process` return values rather than printing.

**Failing misses:** one long `main()` (or top-level script) doing everything; functions with no parameters/returns that just mutate globals or print inline.

**Watch:** stubs renamed or split across files is fine (allowed by the lesson). What matters is genuine separation of responsibilities — a "refactor" that's still one giant function with helper names doesn't count. Function names are the student's own; do not require `fetch_data()` or `process_data()`.

**Watch the top level:** the fetch call and all `input()` prompts belong inside `main()`, which runs from the starter's `if __name__ == "__main__":` block. Code at the top level runs when `test_main.py` imports `main.py`, which breaks the tests (see Section 6).

## Section 5: CLI Tool — **Subjective**

**Passing has:** at least one form of user input (`input()` prompts **or** `argparse`) driving **at least one meaningful interaction** — filter by a field, look up a record, or compare two records — with readable, formatted output (not raw dict dumps) and graceful handling of unexpected input (empty input, no matches).

**Failing misses:** no interaction (just prints all data with no input); crashes on empty input or a no-match query; output is raw `{...}` dicts.

**Note:** only one meaningful interaction is required; multiple modes / a menu loop is an "Exceeds," not a baseline. Either input style is fully acceptable.

## Section 6: Testing (`test_main.py`) — **Objective + Subjective**

**Objective (hard rules):** a file named exactly `test_main.py`; at least three functions whose names start with `test_`; **no test calls the API or uses `requests`**. Tests that call the API, or tests that would fail, are a Does Not Meet.

**Passing has:**
- Sample records written at the top of `test_main.py` (or loaded from a small committed `.json` file) with the **same structure as the chosen API's real response** — for example wrapped in `{"docs": [...]}` for Open Library or `{"data": {"objects": [...]}}` for REST Countries — including at least one record that is missing a field the parser uses. A copied record with one field deleted is fine.
- Three tests: (1) every field of one complete parsed record; (2) the result for the record with the missing field (the default value is the student's choice); (3) the result when the request failed, such as `process_data([])` returning `[]` (or whatever the student's fetch function returns on failure, for example `None`).
- Each `assert` matches what the parsing function would actually return for the sample data. The reviewer cannot run `pytest`, so check this by reading the code, and flag an `assert` that clearly would not pass.

**Failing misses:** tests that call `fetch_data()` or `requests.get()`; sample data invented as a flat list when the real response is nested, so the tests pass but the real program fails; only one or two tests; an expected value changed to make a failing test pass (the `assert` no longer matches correct behavior).

**Watch:**
- **`pytest` cannot import `main.py`:** `OSError: pytest: reading from stdin while output is captured`, or the program's prompts appear during the test run. Cause: `input()` or the fetch call at the top level of `main.py`. Fix: move it into `main()`.
- **`no tests ran`:** the file name does not start or end with `test` (pytest collects `test_*.py` and `*_test.py`), or the functions are not named `test_...`.
- **`command not found: pytest`:** the virtual environment is not active, or `pytest` is not installed. `pip install pytest`, then `pip freeze > requirements.txt`.
- Do not ask for evidence of the "break your code on purpose" step. It leaves nothing in the submission.

**Exceeds, not required:** tests for the CLI logic (a filter or lookup function), or one test for each risk the student listed in Phase 0.

## Section 7: README and requirements — **Objective**

**Correct if:** `README.md` has all five pieces (title, API used, install/run steps, **how to run the tests**, CLI description), and `requirements.txt` lists `requests` and `pytest`. Version numbers vary; do not require specific ones.

**Common miss:** the README explains how to run the program but not the tests; `requirements.txt` was created before `pytest` was installed and never updated.
