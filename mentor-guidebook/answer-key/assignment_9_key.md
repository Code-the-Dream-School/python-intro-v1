# Assignment 9 Answer Key — External Libraries and APIs

## File Setup

- Forked `python-intro-homework` repo, `assignment-9` branch, work in `week-9/assignment-9/`. PR from `assignment-9` into `main`. **URL1** = PR link; URL2 = video (not assessed).
- `requests` must be pip-installed (`pip install requests`) and reflected in `requirements.txt`. `pytest` is already in `requirements.txt` from Week 8. An `import requests` at the top of each file that calls an API is expected.
- Files: `read_first.txt`, `warmup1.py`–`warmup3.py`, `mini_project.py`, `test_mini_project.py`, and a copy of `sample_countries.json` in the assignment folder. Read First practice files (`country_data.py` and a script that runs it) are optional.
- The REST Countries endpoints need each student's own free API key, read from the `REST_COUNTRIES_API_KEY` environment variable and sent as `Authorization: Bearer <key>`. Without a valid key the API returns **401**. A key written directly into a committed file should be flagged.
- API output is live and varies (ages, populations, country counts, order). Grade on shape and correct parsing, not exact values. The **one exception** is `week-9/data/sample_countries.json`: it is a fixed, trimmed response (13 places, 4 fields), so the Read First answers and the test values can be checked exactly.
- The live mini-project still fetches from the API. The saved file is for Read First and for the tests. A `mini_project.py` that reads the saved file instead of calling the API misses the point of the assignment.

## Read First — Task A: Read a saved response — **Objective (explanation graded)**

1. The top level is a **dict**. The countries are at `"data"` → `"objects"` (a list).
2. `data["data"]["objects"][1]["capitals"][0]["name"]` → `"Tokyo"`. Any expression that works is correct.
3. **Antarctica** has `"capitals": []` (an empty list). **Bouvet Island** has no `"capitals"` key at all.
4. Prediction — any answer.
5. Real output:

```
13
Germany
[]
```

**Common miss:** saying the top level is a list (the old v3 API returned a list); missing that the two places store "no capital" differently.

## Read First — Task B: Judge code you did not write — **Subjective (explanation and fix graded)**

1. Prediction — any answer.
2. Last line of the real output: `IndexError: list index out of range`
3. **Antarctica** causes it: its `capitals` list is empty, so `[0]` does not exist. Nothing printed because `parse_countries` builds the whole list before it returns. It crashed on Antarctica, so it never returned, and the `for` loop in the practice file never ran.
4. A first fix that checks the list directly:

   ```python
   "capital": country["capitals"][0]["name"] if country["capitals"] else "N/A",
   ```

   works for Antarctica, then crashes on Bouvet Island with `KeyError: 'capitals'`. A final fix that handles both:

   ```python
   "capital": country["capitals"][0]["name"] if country.get("capitals") else "N/A",
   ```

   With the final fix, all 13 places print, and Antarctica and Bouvet Island show `'capital': 'N/A'`. Any final line that handles both an empty list and a missing key is correct.
5. Without a key, `API_KEY` is `None`, so the header is `Bearer None`. The API returns **401** with an `"errors"` body. `fetch_data` does not check the status code, so it returns that error body as if it were data. `parse_countries` then looks for `data["data"]`, which does not exist, so the crash shows up there as `KeyError: 'data'`, one step away from the real cause. Fix: in `fetch_data`, check `response.status_code != 200` (or call `raise_for_status()` inside `try`/`except`) and print a clear message, such as the status code, before returning.
6. Any two of: the saved file never changes, so tests can check exact values; it needs no network or API key; it uses none of the monthly requests; it can include rare cases (such as a missing capital) that live data might not show at the moment you test.

**What a strong answer shows:** the student notices that a first fix can pass one case and fail another, and explains that the traceback's location is not always where the bug started.

## Warmup 1: Make Your First API Request — **Objective (hybrid)**

`requests.get("https://api.agify.io/?name=michael")`, then print status code and full JSON.

```
Status code: 200
Response: {'name': 'michael', 'age': 40, 'count': 112758}
```

**Correct if:** uses `requests.get`, prints `response.status_code`, and prints `response.json()` (the parsed dict — printed with single quotes, not `response.text`). `age`/`count` values will vary.
**Common miss:** printing `response.text` (a string with double-quoted JSON) or the raw `<Response [200]>` object instead of the parsed dict.

## Warmup 2: Loop Through a JSON List — **Objective (hybrid)**

`GET https://api.restcountries.com/countries/v5/region/Europe?response_fields=names.common,population` with the `Authorization` header; loop `response.json()["data"]["objects"]` and print `item["names"]["common"]`, first 10 only.

```
Albania
Andorra
Austria
...
```

**Correct if:** the list is reached through `["data"]["objects"]`, the name through `item["names"]["common"]`, the output is limited to 10 (`[:10]` or a counter), and the key is sent in the header. Exact names/order vary.
**Common miss:** printing `item["names"]` (the whole nested dict), forgetting the 10-item limit, looping over the top-level dict, or no `Authorization` header (401).

## Warmup 3: Handle Request Errors — **Objective (hybrid)**

`requests.get` in `try`/`except requests.exceptions.RequestException`; also check status code before parsing. Test against a bad URL.

```
Error: Could not reach the server. Check your connection and try again.
```

**Correct if:** unreachable host caught by `except requests.exceptions.RequestException` and a friendly message printed; and a non-200 status is handled (`status_code != 200` check or `raise_for_status()`) rather than blindly parsing.
**Common miss:** bare `except:` or catching `Exception`; catching only `ConnectionError` (misses timeouts/HTTP errors); no status check so `.json()` runs on error responses (the same bug as Read First Task B, question 5).

## Part 2: Mini-Project — Country Explorer CLI — **Subjective (hybrid)**

`GET https://api.restcountries.com/countries/v5?response_fields=names.common,capitals,region,population&limit=100` (plus `offset`, see paging below) with the `Authorization` header, parsed into a list of dicts with keys `name`, `capital`, `region`, `population`; menu loop with search-by-name, filter-by-region, quit.

- **Fetch + parse, kept separate:** a fetch function (or block) makes the request inside `try`/`except` with a status check, and prints a message and exits on failure. A separate parsing function takes the `response.json()` dict and returns the clean list (name from `country["names"]["common"]`, capital from `country["capitals"][0]["name"]` with a guard). The parsing function does not call the API.
- **Paging (fetch every country):** one request returns at most 100 countries (25 without `limit`), and there are about 250. The fetch loops: it adds `offset` (0, 100, 200) to each request, adds that page's `["data"]["objects"]` to one list, and stops when `["data"]["meta"]["more"]` is `false`. Any loop shape is fine as long as it stops on `"more"`.
- **Main guard:** the API key check, the fetch, and the menu are inside `if __name__ == "__main__":`. A top-level `exit()` in the key check makes `pytest` stop with `INTERNALERROR` / `SystemExit` and "no tests ran".
- **Search (option 1):** case-insensitive partial match (`term.lower() in name.lower()`); prints each match with capital, region, population.
- **Filter (option 2):** region match (case-insensitive is fine) sorted by population descending (`sorted(..., key=..., reverse=True)`).
- **Missing capital:** places with an empty `capitals` list or no `capitals` key show `"N/A"` instead of raising `IndexError`/`KeyError`.
- **Menu loop:** `while` loop with options 1–3; option 3 exits cleanly; invalid input handled without crashing (nice-to-have).
- **One fetch:** all pages are fetched once at startup (about 3 requests), not on every menu choice (free plan: 1,000 requests a month).

**Common miss:** a single request with no paging loop (the program runs, but search finds only the first 100 countries, so a search for "Zimbabwe" finds nothing); a paging loop that never updates `offset` or never reads `"more"` (it repeats the first page forever); parsing mixed into the fetch so it cannot be tested alone; key check at the top level; guarding `capitals` with `country["capitals"]` (crashes on a missing key); search not case-insensitive; region results unsorted or ascending.

## Part 2: Test Your Parser — **Objective (hybrid)**

`test_mini_project.py`, with the `load_sample()` helper from the assignment, and at least four tests. A reference version (keys and test names will vary):

```python
import json
from mini_project import parse_countries


def load_sample():
    with open("sample_countries.json", encoding="utf-8") as file:
        return json.load(file)


def test_parses_every_country():
    countries = parse_countries(load_sample())
    assert len(countries) == 13


def test_first_country():
    countries = parse_countries(load_sample())
    assert countries[0] == {
        "name": "Germany",
        "capital": "Berlin",
        "region": "Europe",
        "population": 83240525,
    }


def test_empty_capital_list():
    countries = parse_countries(load_sample())
    assert countries[8]["name"] == "Antarctica"
    assert countries[8]["capital"] == "N/A"


def test_missing_capital_key():
    countries = parse_countries(load_sample())
    assert countries[11]["name"] == "Bouvet Island"
    assert countries[11]["capital"] == "N/A"
```

Summary line, pasted as a comment at the top: `4 passed` (the full line looks like `============================== 4 passed in 0.06s ===============================`; the time varies).

With the capital line changed back to `country["capitals"][0]["name"]`, **all four** tests fail with `IndexError`, not only the Antarctica test, because the parser crashes before it returns any list. With the partial fix (`if country["capitals"]`), all four fail with `KeyError: 'capitals'`.

**Correct if:** four or more `test_` functions; the four required checks are present (13 items, Germany's values, Antarctica `N/A`, Bouvet Island `N/A`); no test calls the API; the pasted summary shows all passing. Finding countries by index or by name are both fine.
**Common miss:** tests that only check `len()`; testing the fetch function (calls the API); every test failing with `FileNotFoundError` because `pytest` was run from a different folder (for example, the repo root), so `open("sample_countries.json")` looks in the wrong place. Running `pytest` from `assignment-9/` fixes it.
