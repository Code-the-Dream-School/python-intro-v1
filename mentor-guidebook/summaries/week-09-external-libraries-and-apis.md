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
- **API keys** — REST Countries requires a free key: students sign up at restcountries.com, store the key in the `RESTCOUNTRIES_API_KEY` environment variable, read it with `os.environ.get()`, and send it as `Authorization: Bearer <key>`. Never committed to the repo.
- **Navigating nested JSON** — chain key/index lookups (`country["names"]["common"]`, `country["capitals"][0]["name"]`); trace structure before coding.
- **Transform pattern** — loop raw response into a clean flat list-of-dicts (explicitly linked back to Week 7 CSV work).
- **`.get()` for missing keys** — safe access with fallback; the `capital` one-liner is the recurring example.
- **Fetch-and-return function** — network logic isolated in one function returning `[]` on failure; display logic kept separate. Framed as the direct structure of the Week 10 final project.

## The assignment — "Country Explorer CLI" (+ 4 warmups)
Build an interactive CLI over the REST Countries API. Work goes in `week-9/assignment-9/`; submit PR link + video reflection link.

- **Warmup 1** (`warmup1.py`) — GET Agify, print status code + full JSON.
- **Warmup 2** (`warmup2.py`) — access `name`/`age`; use `.get()` for a missing key with fallback.
- **Warmup 3** (`warmup3.py`) — loop the REST Countries list at `["data"]["objects"]`, print first 10 `names.common` values.
- **Warmup 4** (`warmup4.py`) — `try/except RequestException` + status check against a deliberately bad URL.
- **Mini-project** (`mini_project.py`) — fetch all countries (paging with `limit=100` + `offset`) into a list of dicts (`name`, `capital`, `region`, `population`); `while`-loop menu with search-by-name (case-insensitive partial match), filter-by-region (sorted by population desc), quit; `.get()` for missing capitals; error handling on the initial fetch. Sample JSON provided at `week-9/data/sample_countries.json`.
- **Video reflection** (3–5 min) — what JSON is / what `.json()` returns; raw response → list of dicts walkthrough; demo of handling missing data.

## Likely trouble spots
- **Network/environment friction** — live requests mean flaky wifi, timeouts, or a forgotten venv activation produce `ModuleNotFoundError: requests`. Confirm install + `requirements.txt` early.
- **REST Countries key and paging** — missing/unset `RESTCOUNTRIES_API_KEY` or no `Authorization` header gives **401**; remind students the env var must be set again in each new terminal. Responses cap at 100 countries (25 by default), so a single request "works" but quietly misses most countries — check for a loop on `offset` / `["data"]["meta"]["more"]`. If a student's code calls a URL other than `api.restcountries.com/countries/v5/...` (tutorials and AI tools often suggest other ones), point them back to the URLs in the assignment.
- **Rate limiting (429)** — re-running scripts against the same API in a loop can trip limits; taught in the status table but easy to hit while debugging.
- **`Response` object vs data** — printing `response` (shows `<Response [200]>`) or forgetting `.json()` and indexing a string.
- **Nested-structure confusion** — the countries are two levels down at `["data"]["objects"]`; `country["names"]` is a dict, not the name; `capitals` is a list of dicts needing `[0]["name"]`. This is the core conceptual hurdle of the week.
- **KeyError on missing `capitals`** — some territories have no capital; must use `.get()` not `["capitals"]`.
- **Overwriting vs appending** — `result = {...}` inside the loop instead of `result.append({...})` (called out directly in a CFU).
- **Catching the wrong exception** — using `HTTPError` alone (misses connection errors) or bare `Exception` (too broad) instead of `RequestException`.
- **Leaked API keys** — watch for a key pasted directly into a `.py` file and committed. If it happens, have the student delete the key on their REST Countries API Keys page, create a new one, and move it into the environment variable.
