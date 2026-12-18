# Assignment 10 Answer Key — Final Project Part I

## File Setup

- Forked `python-intro-homework` repo, feature branch `week-10-final-project`, PR into their own fork's `main`. **URL1** = PR link; URL2 = video demo (not assessed).
- Deliverables: `main.py` (CLI entry point), `test_main.py` (`pytest` tests for the parsing function), `requirements.txt` (must list `requests` and `pytest`), `README.md` (title, which API, install/run steps, how to run the tests, description of the CLI interaction).
- **Incremental commits are a graded expectation** — expect several commits reflecting stages: API working, parsing, tests, CLI. A single squashed "final project" commit is a Version Control miss.
- No single correct output — this is a project. Grade each section against the requirement. Recommended APIs: REST Countries, Open Library, PokeAPI. Any other API requires Cohort Instructional Leader sign-off (must be free for the project's request volume, returns records that fit a list of dicts). A free API key is allowed. REST Countries uses the `v5` API with the student's own key from Assignment 9, read from `REST_COUNTRIES_API_KEY` and sent as `Authorization: Bearer <key>`. Any key must be read from an environment variable; a key written in a committed file should be flagged.

---

* **Before you start coding, read through the [Final Project Overview](https://github.com/Code-the-Dream-School/python-intro-v1/blob/e806b92ce4fb9fb0341679952fceeb6ee2ae16ee/resources/final-project-overview.md) to understand the full two-week arc, the API options, and the rubric your project will be evaluated against.**

> ⚠️ **Your final project goes in a NEW repository, not your homework repo.**
>
> For Weeks 10 and 11, you'll work in your own fork of the [python-intro-final-project](https://github.com/Code-the-Dream-School/python-intro-final-project) starter repo. Do **not** add your project to `python-intro-homework`, and don't create a `week-10` folder there. [Step 4 of Planning Your Project](https://github.com/Code-the-Dream-School/python-intro-v1/blob/main/lessons/10%20-%20Final%20Project%20Part%20I/01_planning.md#step-4--set-up-your-final-project-repository) walks you through the setup.
>
> **Quick check:** in your project folder, run `git remote -v`. You should see `python-intro-final-project`. If you see `python-intro-homework`, you're in the wrong repo.

**Objective (hard rule):** The program must actually call the API with `requests` and use live data. Hardcoded/pasted JSON or a canned list fails outright.

**Passing has:** `requests.get(URL)`, `response.raise_for_status()`, and `response.json()`; URL held in a variable (or built from args), not buried inline.

**Failing misses:** no `raise_for_status()` (bad status silently treated as success); URL/params hardcoded inside the call with no clear organization.
* Explore a public API in the browser and identify the fields I'll use before writing any code.
* Fetch data from an API, parse the response into a list of dictionaries, and wrap the call in `try/except`.
* Build a CLI (command-line interface) that accepts user input, applies at least one meaningful interaction, and handles unexpected input without crashing.
* Write `pytest` tests for the function that transforms my API data, using sample records copied from a real response, without calling the API.

**Note for PokeAPI:** each request returns one Pokémon, so a passing submission must **loop** and make one request per name/ID, appending each result. A single `requests.get` for PokeAPI cannot produce a dataset — flag it.

## Section 2: JSON → List-of-Dicts Transformation — **Subjective**

**Passing has:** a transformation that pulls the record list from wherever it lives and builds a list of clean dicts with only the relevant fields (3–5). `.get()` (or equivalent guard) used for fields that may be missing so a `KeyError` can't crash it.

**Failing misses:** returns the raw response untouched; crashes on a missing/`null` field via `record["key"]`; or never isolates the record list.

**Response-shape confusion to watch:** REST Countries `v5` returns a dict with the list under `data` → `objects`; Open Library nests records under `docs`; PokeAPI returns one dict per request, so `fetch_data()` builds the list. A common bug is iterating the top-level dict instead of the inner list — check they located the list correctly.
   Phase 1: fetching data with `requests`; parsing the JSON response into a list of dictionaries; wrapping calls in `try/except`; organizing logic into functions with clear parameters and return values; testing `process_data()` with sample data and `pytest`

## Section 3: Error Handling — **Subjective**

**Passing has:** `try/except requests.exceptions.RequestException` around the network call + status check, showing a clear message instead of a traceback, and returning `[]` (or similar) so the program degrades gracefully.

**Failing misses:** no error handling (raw traceback on connection failure); bare `except:`; or catching something too narrow to cover connection/status errors.

**Watch the level:** the `try/except` should wrap only the request/status lines — not the whole program, and not `process_data()`. Over-broad wrapping that swallows parsing/CLI bugs is a code-smell worth noting even if it technically passes.

## Section 4: Modular Functions — **Subjective**

**Passing has:** logic split into functions with clear names, parameters, and return values — fetch, process/transform, display, and `main()` orchestrating them. Each function does one job; `fetch`/`process` return values rather than printing.

**Failing misses:** one long `main()` (or top-level script) doing everything; functions with no parameters/returns that just mutate globals or print inline.

**Watch:** stubs renamed or split across files is fine (allowed by the lesson). What matters is genuine separation of responsibilities — a "refactor" that's still one giant function with helper names doesn't count.

## Section 5: CLI Tool — **Subjective**

**Passing has:** at least one form of user input (`input()` prompts **or** `argparse`) driving **at least one meaningful interaction** — filter by a field, look up a record, or compare two records — with readable, formatted output (not raw dict dumps) and graceful handling of unexpected input (empty input, no matches).

**Failing misses:** no interaction (just prints all data with no input); crashes on empty input or a no-match query; output is raw `{...}` dicts.

**Note:** only one meaningful interaction is required; multiple modes / a menu loop is an "Exceeds," not a baseline. Either input style is fully acceptable.

## Section 6: Testing — **Objective (hybrid)**

`test_main.py` with sample records copied from the student's real API response, and at least three tests of the parsing function. A reference version for the Open Library example in the lesson (the student's fields and values will differ):

```python
from main import process_data

sample_response = {
    "docs": [
        {
            "title": "The Hobbit",
            "author_name": ["J.R.R. Tolkien"],
            "first_publish_year": 1937
        },
        {
            "title": "Beowulf",
            "author_name": ["J.R.R. Tolkien"]
        }
    ]
}


def test_complete_record():
    books = process_data(sample_response)
    assert books[0] == {
        "title": "The Hobbit",
        "author": "J.R.R. Tolkien",
        "year": 1937
    }


def test_missing_year():
    books = process_data(sample_response)
    assert books[1]["year"] == "Unknown"


def test_failed_fetch():
    assert process_data([]) == []
```

**Correct if:** the parsing function is separate from fetching and takes the response as a parameter; the sample data has the real response's structure (for Open Library, a dict with `docs`; for REST Countries, `data` → `objects`; for PokeAPI, a list of Pokémon dicts) and includes a record missing a field; the three required checks are present (one full record, the missing field's default, the failure-path input); no test calls the API; the README says how to run `pytest`.

**The failure-path test catches a real bug.** For a dict-shaped API, a `process_data()` that starts with `data.get("docs", [])` crashes on `[]` with `AttributeError: 'list' object has no attribute 'get'`, because `fetch_data()` returns `[]` on failure. The fix is `if not data: return []` at the top. Expect some students to discover this through their own test; that is the point of the test.

**Common miss:** sample data that does not match the real structure (for example, a flat list when the API returns `{"docs": [...]}`), so the tests pass while the real program fails; only testing `len()`; a test that calls `fetch_data()`; `input()` at the top level of `main.py`, which makes `pytest` stop with `OSError: pytest: reading from stdin while output is captured!`.
