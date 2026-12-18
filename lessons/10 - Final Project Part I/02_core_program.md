# Building the Core Program

You already know how to use `requests`, write `try/except` blocks, and organize code into functions. Phase 1 is about putting those pieces together in the context of your own project, with real data.

> **Before you start:** run `git remote -v` in your terminal and make sure you see `python-intro-final-project`. If you see `python-intro-homework`, you're in your old homework repo — go back to [Step 4 of Planning Your Project](01_planning.md#step-4--set-up-your-final-project-repository).

This lesson walks you through each step. **Work through it sequentially**. The most common mistake in a phase like this is writing too much code at once before testing any of it.

---

## Step 1 — Write `fetch_data()`

The job of `fetch_data()` is simple: make an HTTP request to your API and return the raw data.

Here's the basic pattern:

```python
import os
import requests

API_URL = "https://api.restcountries.com/countries/v5/region/Europe"  # replace with your URL
API_KEY = os.environ.get("REST_COUNTRIES_API_KEY")

def fetch_data():
    headers = {"Authorization": f"Bearer {API_KEY}"}
    params = {
        "response_fields": "names.common,capitals,region,population,area",
        "limit": 100,
    }
    response = requests.get(API_URL, headers=headers, params=params)
    response.raise_for_status()
    return response.json()
```

> **Not using REST Countries?** Open Library and PokeAPI don't need a key. Leave out `API_KEY`, `headers`, and `params`, and call `requests.get(API_URL)`.

**Four things to notice:**

1. **Put the URL in a variable, not directly in the call.** `requests.get(API_URL, ...)` is easier to update and test than a long URL typed inside the call. When you change APIs or update an endpoint, you change one line at the top.

2. **Read the API key from the environment.** This is the same pattern as Assignment 9. The key never appears in your code, so it never ends up on GitHub. If `REST_COUNTRIES_API_KEY` isn't set in your terminal, the request comes back with a `401` error. `params` lets `requests` build the query string for you: `response_fields` keeps only the fields you list, and `limit=100` asks for up to 100 countries (the default is 25).

3. **`response.raise_for_status()`** checks whether the server returned an error (a 4xx or 5xx status code). If it did, it raises an exception automatically. Without this line, a 404 or 500 response would look like a success — your program would just crash later when it tried to parse the bad response.

4. **Return the raw response, not a print statement.** `fetch_data()` shouldn't print anything. It should return data that another function can use. Functions that return values are far more flexible than functions that print directly.

> **If your API needs a key:** REST Countries does. Read the key from an environment variable and send it in an `Authorization` header, the same way you did in Assignment 9. Never write the key in your code.

### Test it now

Before you write `process_data()`, test that `fetch_data()` works:

```python
def main():
    data = fetch_data()
    print(data)
```

Run the program. You should see a large blob of JSON printed to the terminal. That's good — it means the request worked and the raw data is coming back. Read a few records before moving on; this is your first look at the shape of your actual data.

---

## Step 2 — Parse the Response into a List of Dicts

The raw response from `fetch_data()` might be:

- **A dict with a list inside it**: the records are under one or more keys. REST Countries puts them at `data["data"]["objects"]`. Open Library puts them at `data["docs"]`.
- **A list directly**: `[{...}, {...}, {...}]`. This is what you get if your `fetch_data()` builds the list itself, like the PokeAPI and "every country" examples later in this lesson.

Your job in `process_data()` is to pull out the list, then extract just the fields you'll use.

**If the response is a dict with a list inside (REST Countries):**

```python
def process_data(data):
    if not data:
        return []
    records = data.get("data", {}).get("objects", [])
    result = []
    for record in records:
        capitals = record.get("capitals") or []
        result.append({
            "name": record.get("names", {}).get("common", "Unknown"),
            "capital": capitals[0].get("name", "N/A") if capitals else "N/A",
            "population": record.get("population", 0),
            "region": record.get("region", "Unknown"),
            "area": record.get("area", {}).get("kilometers", 0),
        })
    return result
```

The first two lines handle a failed request. In Step 3, `fetch_data()` returns an empty list when the request fails. `if not data:` is true for an empty list (and for `None`), so `process_data()` returns an empty list right away instead of calling `.get()` on a list, which would crash.

A few REST Countries fields are nested: `names` is a dict, `capitals` is a list of dicts (some territories have none), and `area` is a dict with `kilometers` and `miles`. Each `.get()` above supplies a safe default, so one country with a missing field doesn't crash the loop.

**If the response is a dict with a list inside (Open Library):**

```python
def process_data(data):
    if not data:
        return []
    records = data.get("docs", [])
    result = []
    for record in records:
        result.append({
            "title": record.get("title", "Unknown"),
            "author": record.get("author_name", ["Unknown"])[0],
            "year": record.get("first_publish_year", "Unknown"),
        })
    return result
```

**Replacing the field names:** The field names in the examples above are specific to REST Countries and Open Library. Replace them with the fields you identified in Phase 0. Use the exact key names from the JSON you read in your browser.

### Using `.get()` for fields that might be missing

Public APIs don't always return every field for every record. If a field is missing and you try to access it with `record["field"]`, your program will crash with a `KeyError`.

Use `.get()` instead:

```python
record.get("population", 0)      # returns 0 if "population" is missing
record.get("region", "Unknown")  # returns "Unknown" if "region" is missing
```

The second argument to `.get()` is the default — choose one that makes sense for the field.

### Test it now

Update `main()` to call both functions and print the result:

```python
def main():
    data = fetch_data()
    records = process_data(data)
    print(records[:3])  # just the first three, to keep the output manageable
```

Run the program. You should see a list of small, clean dictionaries with just the fields you care about. If something looks wrong — a missing field, a `None` where you expected a value, an extra level of nesting — fix it now, before you write the CLI.

<details>
<summary>Stuck on parsing? Click here for help.</summary>

The most common confusion is figuring out where the list of records actually lives in the response. Here's a pattern for finding it:

```python
def main():
    data = fetch_data()

    # What type is the top-level response?
    print(type(data))

    # If it's a dict, what keys does it have?
    if isinstance(data, dict):
        print(data.keys())

    # If it's a list, how many items?
    if isinstance(data, list):
        print(len(data))
        print(data[0])  # look at the first record
```

Work through this step by step until you can see one clean record. Once you know the shape, write `process_data()`.

</details>

---

## Step 3 — Add Error Handling

Right now, if the network is down or the API returns an error, your program will crash with an unhelpful traceback. Wrap the risky parts with `try/except` so the user sees a clear message instead.

```python
def fetch_data():
    headers = {"Authorization": f"Bearer {API_KEY}"}
    params = {
        "response_fields": "names.common,capitals,region,population,area",
        "limit": 100,
    }
    try:
        response = requests.get(API_URL, headers=headers, params=params)
        response.raise_for_status()
        return response.json()
    except requests.exceptions.RequestException as e:
        print(f"Error: could not fetch data. {e}")
        return []
```

**A few things to notice:**

- **Catch at the right level.** The `try/except` wraps the network call and the status check — the two lines that can fail due to connection problems or bad server responses. It doesn't wrap the whole program. If `process_data()` crashes, that's a different bug and you want to see that traceback.

- **Return an empty list on failure.** This lets the rest of the program keep running gracefully. When `main()` calls `process_data([])`, it should return an empty list, and the CLI can tell the user "no results" rather than crashing. If your `process_data()` expects a dict, it needs the `if not data:` check shown in Step 2. Without that check, `process_data([])` crashes, because a list has no `.get()` method. In Step 5, you will write a test that catches this bug.

- **`requests.exceptions.RequestException`** is the base class for all `requests` errors — timeouts, connection errors, bad status codes raised by `.raise_for_status()`. Catching this one type handles all of them.

> **Tip:** Test your error handling by temporarily changing `API_URL` to something invalid (like `"https://this-does-not-exist.example.com"`). Your program should print the error message and exit gracefully rather than crashing with a traceback. If you're using REST Countries, also try running it in a new terminal where `REST_COUNTRIES_API_KEY` isn't set: you should see a `401 Unauthorized` error message, not a traceback.

---

## Step 4 — Test Incrementally

Before writing the CLI, confirm that your core program works end-to-end:

```python
def main():
    data = fetch_data()
    records = process_data(data)

    if not records:
        print("No data returned.")
        return

    print(f"Fetched {len(records)} records.")
    print(records[0])  # inspect the first record
```

Run this. If you see a count and a well-shaped dictionary, you're ready for Phase 2.

If something is wrong, fix it now. A bug in `fetch_data()` or `process_data()` will be harder to track down once there's CLI code running on top of it.

---

## Step 5 — Test `process_data()` with `pytest`

Printing a few records shows you that `process_data()` works today, with today's data. A test checks it every time you run `pytest`, including for cases that today's data might not show, such as a record with a missing field. In Week 9, you tested a parsing function with a saved response. Your final project uses the same approach.

This works because `process_data()` takes the response data as a parameter and does not call the API. Your tests give it sample data instead of live data. They need no network connection and no API key.

### Save a real response and read it

First, save one full response to a file, so you can read it in VS Code. Create a short script, `save_sample.py`, in your project folder:

```python
import json
from main import fetch_data

data = fetch_data()

with open("sample_response.json", "w", encoding="utf-8") as file:
    json.dump(data, file, indent=2)

print("Saved the response to sample_response.json")
```

`json.dump()` is the opposite of `json.load()`: it writes Python dicts and lists to a JSON file. `indent=2` puts each key on its own line, so the file is easy to read.

Run the script once, then open `sample_response.json`. Look for a record that is missing one of your fields. Check the list of things that could go wrong that you wrote in Phase 0. In the Open Library response for `author=tolkien`, most books have a `first_publish_year`, but a few do not, such as Beowulf.

You do not need to commit `save_sample.py` or `sample_response.json`.

### Write sample data and tests

Create `test_main.py` in the same folder as `main.py`. Copy two or three records from your saved response into a variable at the top. Keep the same structure as the real response, but keep only the fields that your `process_data()` uses. Include at least one record that is missing a field. If your response has no such record, copy a record and delete one field from it.

Here are tests for the Open Library `process_data()` from Step 2:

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


def test_one_dict_per_record():
    books = process_data(sample_response)
    assert len(books) == 2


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

Each test checks one thing:

- `test_one_dict_per_record` checks that no record was lost or added.
- `test_complete_record` checks every field of one record, so a wrong key name or a wrong nested lookup fails the test.
- `test_missing_year` checks the default for a missing field.
- `test_failed_fetch` checks the failure path. When the request fails, `fetch_data()` returns `[]`, and `process_data()` must handle that.

Run `pytest` from your project folder. All four tests pass.

Now remove the `if not data:` check from `process_data()` and run `pytest` again:

```
FAILED test_main.py::test_failed_fetch - AttributeError: 'list' object has no...
1 failed, 3 passed in 0.01s
```

The test caught the bug: without the check, `process_data([])` calls `.get()` on a list. Put the check back, and run `pytest` again to see all four tests pass.

---

## PokeAPI: Fetching Multiple Records

If you chose PokeAPI, there's one important difference: each request returns data for exactly one Pokémon. To build a dataset, you need to make multiple requests, one per Pokémon.

This is a common real-world pattern. Many APIs let you list resources (with IDs or names) separately from fetching details about each one.

```python
POKEMON_NAMES = ["bulbasaur", "charmander", "squirtle", "pikachu", "eevee"]

def fetch_data():
    records = []
    for name in POKEMON_NAMES:
        try:
            url = f"https://pokeapi.co/api/v2/pokemon/{name}"
            response = requests.get(url)
            response.raise_for_status()
            records.append(response.json())
        except requests.exceptions.RequestException as e:
            print(f"Could not fetch {name}: {e}")
    return records
```

Notice that the error handling is inside the loop. If one request fails, the program continues and collects data for the rest. This is more useful than stopping at the first error.

You can start with a small list (5–10 Pokémon) and expand it later. The project doesn't require a specific number — focus on getting clean data for the ones you have.

---

## Phase 1 Checkpoint

Before moving to Phase 2, you should be able to answer yes to all of these:

- [ ] `fetch_data()` successfully calls your API and returns data
- [ ] `process_data()` returns a list of clean dictionaries with the fields you need
- [ ] A connection error or bad status code shows a helpful message, not a traceback
- [ ] You've confirmed the output by printing a few records from `main()`
- [ ] `test_main.py` tests `process_data()` with sample data, including a record with a missing field and an empty list, and `pytest` reports that all tests pass

If all five are true, move to [Building the CLI](03_cli_tool.md).
