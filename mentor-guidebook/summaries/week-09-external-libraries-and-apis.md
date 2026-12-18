# Week 9 — External Libraries and APIs (Mentor Summary)

## Key concepts taught
- **Installing `requests`** — first third-party lib for the project; `pip install requests`, then `pip freeze > requirements.txt`. Assumes venv active (introduced Week 8).
- **GET requests** — `requests.get(url)` returns a `Response` object (not a string, not a dict).
- **Status codes** — check `response.status_code` before parsing; table covers 200/400/401/404/429/500, with 4xx = client, 5xx = server.
- **Response body** — `.text` (raw string) vs `.json()` (parsed Python object). `.content` mentioned as raw bytes.
- **JSON ↔ Python mapping** — object→dict, array→list, string→str, number→int/float, true/false→True/False, null→None.
- **What an API is** — restaurant analogy (menu = docs, order = request, food = JSON); framed around reading docs and finding the example response first.
- **Query parameters** — pass via `params={}` (not manual f-string URL building); requests handles encoding. Examples: Open-Meteo, Agify.
- **Error handling** — wrap in `try/except requests.exceptions.RequestException` (the base class covering ConnectionError, Timeout, HTTPError); `raise_for_status()` as the professional pattern for 4xx/5xx.
- **API keys** — Lesson 2 introduces keys conceptually; Lesson 3 and the assignment use a real one. Each student signs up for a free REST Countries key, stores it in an environment variable, reads it with `os.environ.get()`, and sends it as `Authorization: Bearer <key>`. A missing or wrong key gives **401**. Keys must never be committed.
- **Navigating nested JSON** — chain key/index lookups (`country["names"]["common"]`, `country["capitals"][0]["name"]`); the country list is at `response.json()["data"]["objects"]`. Trace the structure before coding.
- **Transform pattern** — loop raw response into a clean flat list-of-dicts (explicitly linked back to Week 7 CSV work).
- **`.get()` for missing keys** — safe access with fallback; the `capital` one-liner is the recurring example.
- **Fetch-and-return function** — network logic isolated in one function returning `[]` on failure; display logic kept separate. Framed as the direct structure of the Week 10 final project.
- **Testing a parser with a saved response (new)** — split fetching from parsing so that the parsing function can be tested with `pytest` against data that never changes. Covers `json.load()` (not taught before this week) and why live data is a poor test input (it changes, needs a network and key, uses requests, may not show rare cases). Builds on the Week 8 `pytest` lesson.

## The assignment — "Country Explorer CLI" (+ Read First, 3 warmups, parser tests)
Build an interactive CLI over the REST Countries API. Work goes in `week-9/assignment-9/`; submit PR link + video reflection link.

- **Read First** (`read_first.txt`) — the week's theme: read the data before you write the code.
  - *Task A:* read the saved response `sample_countries.json` (copied into the assignment folder) without running code: top-level type, path to Japan's capital, and the two places with no capital (Antarctica has an empty `capitals` list; Bouvet Island has no `capitals` key). Then predict and run three `print()` lines (`13`, `Germany`, `[]`).
  - *Task B:* judge an AI-written `country_data.py`. Its `parse_countries` crashes with `IndexError` on Antarctica; the obvious first fix then crashes with `KeyError: 'capitals'` on Bouvet Island. Then read a traceback where a missing key causes a 401 that surfaces as `KeyError: 'data'` in the wrong function, and say why a saved file is better for testing.
  - Graded on the explanation and fixes, not the predictions.
- **Warmup 1** (`warmup1.py`) — GET Agify, print status code + full JSON.
- **Warmup 2** (`warmup2.py`) — loop a REST Countries region list, print the first 10 `names.common` values (needs the key).
- **Warmup 3** (`warmup3.py`) — `try/except RequestException` + status check against a deliberately bad URL.
- *(Removed: the old "Access Specific JSON Fields" `.get()` warmup. Read First Task B covers missing keys with a more realistic case.)*
- **Mini-project** (`mini_project.py`) — fetch all countries once at startup (paging with `limit=100` and `offset` until `["data"]["meta"]["more"]` is false, about 3 requests) into a list of dicts (`name`, `capital`, `region`, `population`); `while`-loop menu with search-by-name (case-insensitive partial match), filter-by-region (sorted by population desc), quit; `N/A` for missing capitals; error handling on the initial fetch. **New:** parsing is a separate function that never calls the API, and the key check, fetch, and menu sit inside `if __name__ == "__main__":`.
- **Test Your Parser** (`test_mini_project.py`) — at least four `pytest` tests against `sample_countries.json`: 13 items, Germany's full values, `N/A` for Antarctica, `N/A` for Bouvet Island. No test calls the API. Students paste the summary line at the top, then break the capital line on purpose to watch the tests fail.
- **Video reflection** (3–5 min) — what JSON is / what `.json()` returns; raw response → list of dicts walkthrough; how the script handles a missing capital, plus the test that checks it and why tests use a saved file.

## Likely trouble spots
- **Network/environment friction** — live requests mean flaky wifi, timeouts, or a forgotten venv activation produce `ModuleNotFoundError: requests`. Confirm install + `requirements.txt` early.
- **API key not set** — each new terminal needs the `export` / `$env:` line again. Without it, requests return 401. Code that skips the status check then fails later with a confusing `KeyError: 'data'` (this is Read First Task B, question 5).
- **Only 25 or 100 countries** — one request returns at most 100 countries (25 without `limit`), so a program with no paging loop "works" but quietly misses most countries. Check for a loop that adds `offset` and stops on `["data"]["meta"]["more"]`. A loop that never updates `offset` repeats the first page forever.
- **Rate limiting (429)** — re-running scripts against the same API in a loop can trip limits; taught in the status table but easy to hit while debugging.
- **`Response` object vs data** — printing `response` (shows `<Response [200]>`) or forgetting `.json()` and indexing a string.
- **Nested-structure confusion** — `country["names"]` is a dict, not the name; `capitals` is a list of dicts needing `[0]["name"]`. This is the core conceptual hurdle of the week.
- **Missing capitals, two ways** — an empty `capitals` list (`IndexError`) or no `capitals` key at all (`KeyError`). `if country.get("capitals")` handles both; `if country["capitals"]` handles only the first.
- **`pytest` trouble** — a top-level `exit()` in the key check gives `INTERNALERROR` / `SystemExit` and "no tests ran" (move it into the main guard). Running `pytest` from the repo root makes every test fail with `FileNotFoundError` for the JSON file (run it from `assignment-9/`).
- **Overwriting vs appending** — `result = {...}` inside the loop instead of `result.append({...})` (called out directly in a CFU).
- **Catching the wrong exception** — using `HTTPError` alone (misses connection errors) or bare `Exception` (too broad) instead of `RequestException`.
- **Hardcoded keys** — students who paste their key into a `.py` file and push it have exposed it. Have them delete the key on the REST Countries dashboard, create a new one, and use the environment variable.
