# Assignment 9 — External Libraries & APIs

## Submission Instructions

1. **Make sure main is up to date:** 
      a. If your assignment last week was successful, be sure that you have merged your open Pull Request.  This will update the `main` branch with your `assignment-8` work so your main branch has a record of all your completed assignments to date. 
      b. In your terminal, use the `git pull origin main` command so your local `main` matches your GitHub `main`.
2. **Create your branch:** From `main`, create a new `assignment-9` branch in your `python-intro-homework` repo.
3. **Create your folder:** Inside `week-9/`, create a new `assignment-9/` folder and do all your work there.
4. **Submit two links in CTD Learns:**
   - **URL1:** A link to your pull request from `assignment-9` into `main`
   - **URL2:** A link to your video reflection

The PR URL should look like `github.com/your-username/python-intro-homework/pull/[number]`, *not the link to your repo homepage*.

---

## Read First: Read the Data Before You Write the Code

This week your programs get their data from an API. Before you write code that uses an API, read what the API actually sends back. In this section, you will read a saved API response, and then judge code that someone else wrote to parse it.

Write your answers in a plain text file named `read_first.txt` in your `assignment-9/` folder. You can create practice files in the same folder to run code. You do not need to submit the practice files.

First, copy the file `week-9/data/sample_countries.json` into your `assignment-9/` folder. You will use it in this section and again in the mini-project.

### Task A: Read a saved response

`sample_countries.json` is a saved response from the REST Countries API. It has only 13 places and 4 fields, so that it is short enough to read, but its structure is the same as a live response. Open it in VS Code and read it. Do not write any code yet.

1. Is the top-level value a dict or a list? Which two keys do you follow to reach the list of countries?
2. A program loads the file into a variable named `data`. Write the expression that gives Japan's capital, `"Tokyo"`.
3. Two places in the file do not have a capital. Name both of them. The missing capital is stored in a different way in each one. Describe the difference.
4. **Predict.** The script below loads the file. `json.load()` reads a JSON file and turns it into Python dicts and lists, in the same way that `response.json()` does for an API response. Predict what each `print()` line will print.

```python
import json

with open("sample_countries.json", encoding="utf-8") as file:
    data = json.load(file)

print(len(data["data"]["objects"]))
print(data["data"]["objects"][0]["names"]["common"])
print(data["data"]["objects"][8]["capitals"])
```

5. **Run.** Copy the script into a practice file in your `assignment-9/` folder and run it from that folder. Write the real output.

### Task B: Judge code you did not write

A student asked an AI tool to write the part of the mini-project that gets the data. The tool wrote this file, `country_data.py`. Copy it exactly as written into your `assignment-9/` folder:

```python
import os
import requests

API_KEY = os.environ.get("REST_COUNTRIES_API_KEY")
URL = "https://api.restcountries.com/countries/v5?response_fields=names.common,capitals,region,population"


def fetch_data():
    headers = {"Authorization": f"Bearer {API_KEY}"}
    response = requests.get(URL, headers=headers)
    return response.json()


def parse_countries(data):
    countries = []
    for country in data["data"]["objects"]:
        countries.append({
            "name": country["names"]["common"],
            "capital": country["capitals"][0]["name"],
            "region": country["region"],
            "population": country["population"],
        })
    return countries
```

You can check `parse_countries` without calling the API. Create this practice file in the same folder. It loads the saved response and passes it to `parse_countries`:

```python
import json
from country_data import parse_countries

with open("sample_countries.json", encoding="utf-8") as file:
    data = json.load(file)

for country in parse_countries(data):
    print(country)
```

1. **Predict.** What will the practice file print?
2. **Run.** Run the practice file. Write the last line of the output.
3. **Explain.** Which country caused the error, and why? The program did not print any countries, not even the ones before that country in the file. Why not?
4. **Fix.** Change the `"capital"` line in `parse_countries` so that a place with no capital gets `"N/A"`. Run the practice file again. Does your fix work for both places that you found in Task A, question 3? If you see a new error, explain it, and fix that too. Paste your final `"capital"` line.
5. **Read.** Later, the student ran the whole program in a new terminal and forgot to set their API key. The program crashed with this traceback:

```
Traceback (most recent call last):
  File "/Users/you/python-intro-homework/week-9/assignment-9/main.py", line 3, in <module>
    countries = parse_countries(fetch_data())
                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/you/python-intro-homework/week-9/assignment-9/country_data.py", line 16, in parse_countries
    for country in data["data"]["objects"]:
                   ~~~~^^^^^^^^
KeyError: 'data'
```

The student added two `print()` lines to `fetch_data` to show the status code and the response. They saw this:

```
401
{'errors': [{'message': 'No matching authorization key found.', 'code': 'general.auth_key_not_found'}]}
```

You do not need to run this part. The traceback points to `parse_countries`, but the real problem started in `fetch_data`. Explain what happened, step by step. Then describe a change to `fetch_data` that would give the student a clear error message instead of a `KeyError`.

6. **Judge.** Give two reasons why it is useful to check `parse_countries` with a saved file instead of with live data from the API.

> You are not graded on whether your predictions are correct. You are graded on your explanations, your fixes, and your judgment.

---

## Before You Start: Get Your API Key

The REST Countries API used in Warmup 2 and the mini-project requires a free API key. Real-world APIs almost always work this way, so this is good practice for the kind of setup you will do on the job.

**Set up your key:**

1. Go to [restcountries.com/sign-up](https://restcountries.com/sign-up) and create a free account with your email and a password.
2. Confirm your email address by clicking the link that REST Countries sends you.
3. Sign in, open your account dashboard, and copy your API key.

Your free account includes **1,000 requests per month**. That is plenty for this assignment, as long as you fetch the data once when your script starts instead of fetching inside a loop.

**Keep your key out of your code.** Your key is tied to your account, and your repository is public — anyone could copy a key that you push to GitHub. Store it in an environment variable instead, and read it with the `os` module from Week 7:

```python
import os

API_KEY = os.environ.get("REST_COUNTRIES_API_KEY")

if not API_KEY:
    print("No API key found. Set REST_COUNTRIES_API_KEY and try again.")
    exit()
```

Set the variable in your terminal before you run your script:

- **macOS / Linux:** `export REST_COUNTRIES_API_KEY="your_key_here"`
- **Windows PowerShell:** `$env:REST_COUNTRIES_API_KEY="your_key_here"`

This lasts for your current terminal session, so set it again each time you open a new terminal.

**Send your key with every request.** The API expects your key in an `Authorization` header. Without it, every request comes back with a `401` status code and no data:

```python
headers = {"Authorization": f"Bearer {API_KEY}"}
response = requests.get(url, headers=headers)
```

You also need `requests` installed in your virtual environment (`pip install requests`), and your `requirements.txt` should be up to date.

---

## Part 1: Warmup Exercises

Complete each of the following short exercises as a separate Python file.

---

### Warmup 1: Make Your First API Request

Use `requests.get()` to fetch from this endpoint:

```
https://api.agify.io/?name=michael
```

Print the HTTP status code and the full JSON response. The example below shows the format — this is a live API whose data changes, so your age and count will differ:

```
Status code: 200
Response: {'name': 'michael', 'age': 40, 'count': 112758}
```

**Save as:** `warmup1.py`

---

### Warmup 2: Loop Through a JSON List

Fetch from this endpoint, which returns a list of countries in Europe:

```
https://api.restcountries.com/countries/v5/region/Europe?response_fields=names.common,population
```

Loop through the response list and print the common name of each country on its own line. Print only the first 10 results. The example below shows the format — it is truncated, and your results come from a live API, so they might differ:

```
Albania
Andorra
Austria
...
```

> **Hint:** The countries come back inside the response, at `response.json()["data"]["objects"]`. Each item in that list is a dict, and the country name is nested: `item["names"]["common"]`.

**Save as:** `warmup2.py`

---

### Warmup 3: Handle Request Errors

Write a script that wraps a `requests.get()` call in `try`/`except requests.exceptions.RequestException` to handle network errors. Also check the response status code — if it's not 200, print an error message instead of trying to parse the response.

Test it by using a URL you know will fail (e.g., `https://thisurldoesnotexist.example.com`). The example below shows the format — your message wording might differ:

```
Error: Could not reach the server. Check your connection and try again.
```

**Save as:** `warmup3.py`

---

## Part 2: Mini-Project — Country Explorer CLI

Use the REST Countries API to build an interactive command-line tool. This is the same API recommended for the final project, so treat this as a practice run.

**Fetch URL:**
```
https://api.restcountries.com/countries/v5?response_fields=names.common,capitals,region,population&limit=100
```

**Sample Response:**
```
{
    "data": {
        "objects": [
            {
                "names": {
                    "common": "Albania"
                },
                "capitals": [
                    {
                        "attributes": {
                            "administrative": false,
                            "constitutional": false,
                            "executive": false,
                            "judicial": false,
                            "legislative": false,
                            "primary": true
                        },
                        "coordinates": {
                            "lat": 41.32,
                            "lng": 19.82
                        },
                        "name": "Tirana"
                    }
                ],
                "region": "Europe",
                "population": 2335930,
                "_match": [
                    {
                        "path": "region",
                        "value": "Europe"
                    }
                ],
                "_meta": {
                    "lastUpdatedTimestamp": 1783787495
                }
            },
            {
                "names": {
                    "common": "Andorra"
                },
                "capitals": [
                    {
                        "attributes": {
                            "administrative": false,
                            "constitutional": false,
                            "executive": false,
                            "judicial": false,
                            "legislative": false,
                            "primary": true
                        },
                        "coordinates": {
                            "lat": 42.5,
                            "lng": 1.52
                        },
                        "name": "Andorra la Vella"
                    }
                ],
                "region": "Europe",
                "population": 89752,
                "_match": [
                    {
                        "path": "region",
                        "value": "Europe"
                    }
                ],
                "_meta": {
                    "lastUpdatedTimestamp": 1786028454
                }
            },...
```

Your program should:

1. Fetch all countries from the API when the script starts. Parse the JSON into a list of dictionaries, each with these keys: `name`, `capital`, `region`, `population`.

> **Getting every country takes more than one request.** The API sends back at most 100 countries per request (25 if you leave out `limit`), and there are about 250 countries. Next to `"objects"`, each response has a `"meta"` dict like `{"total": 249, "count": 100, "limit": 100, "offset": 0, "more": true}`. Add an `offset` parameter to skip the countries you already have, and keep requesting in a `while` loop until `"more"` is `false`:
>
> ```python
> all_countries = []
> offset = 0
> more = True
> while more:
>     # request the URL above, adding offset to the query string
>     # add this page's ["data"]["objects"] to all_countries
>     # read ["data"]["meta"]["more"], and add 100 to offset
> ```
>
> This uses 3 requests each time your script starts, so fetch only once, before the menu loop.
2. Display a menu in a `while` loop:

```
=== Country Explorer ===
1. Search by name
2. Filter by region
3. Quit
Choose an option (1-3):
```

3. **Search by name (option 1):** Ask for a search term and do a case-insensitive partial match against country names. Print all matches with their capital, region, and population.

```
Search: land
Finland — Capital: Helsinki | Region: Europe | Population: 5,530,719
Iceland — Capital: Reykjavik | Region: Europe | Population: 366,425
...
```

4. **Filter by region (option 2):** Ask for a region name (e.g., "Africa", "Asia", "Europe"). Print all countries in that region sorted by population (largest first).

5. **Handle missing data:** Some countries in the API response don't have a capital. Use `.get()` or a conditional to display `"N/A"` instead of crashing.

6. **Handle errors:** Wrap the initial API request in `try`/`except` and check the status code. If the request fails, print a useful message and exit.

7. **Keep fetching and parsing separate.** Write a function that takes the response data (the dict that `response.json()` returns) and returns your list of dictionaries. In this assignment, we call it `parse_countries(data)`, but you can choose your own name. This function must not call the API. Put the code that runs the program inside an `if __name__ == "__main__":` block: the API key check, the call that fetches the data, and the menu. That way, `pytest` can import your parsing function without making a request, asking for input, or stopping because no key is set.

**Save as:** `mini_project.py`

### Test Your Parser

Write `pytest` tests for your parsing function in a file named `test_mini_project.py`, in your `assignment-9/` folder. Your tests use the saved response from Read First, `sample_countries.json`, instead of live data. Live data changes, needs a network connection and an API key, and uses up your monthly requests. The saved file is the same every time.

Use this function in your test file to load the saved response:

```python
import json
from mini_project import parse_countries


def load_sample():
    with open("sample_countries.json", encoding="utf-8") as file:
        return json.load(file)
```

The `encoding="utf-8"` part makes sure that names with accents, such as Brasília, load correctly on every computer. If you chose a different name for your parsing function, use that name on the `import` line.

Write at least four tests. Each test calls your parsing function with `load_sample()` and checks one of these:

1. Your function returns one dictionary for each of the 13 places in the file.
2. The first dictionary has the correct name, capital, region, and population for Germany.
3. Antarctica, which has an empty list of capitals, gets `"N/A"` as its capital.
4. Bouvet Island, which has no capitals key at all, gets `"N/A"` as its capital.

Your tests must not call the API. Run `pytest` from your `assignment-9/` folder, and paste the summary line of the report as a comment at the top of `test_mini_project.py`. All of your tests should pass.

Then check that your tests can fail. In your parsing function, change the capital line back to `country["capitals"][0]["name"]`, run `pytest`, and read the report. Change the line back before you submit.

> If `pytest` reports `INTERNALERROR` and `SystemExit`, your `mini_project.py` calls `exit()` at the top level, for example in the API key check. Move that code into your `if __name__ == "__main__":` block.
>
> If every test fails with `FileNotFoundError`, you probably ran `pytest` from a different folder. Run it from your `assignment-9/` folder, where `sample_countries.json` is.

**Save as:** `test_mini_project.py`

---

## Video Reflection

Record a short video (3–5 minutes) on YouTube, Loom, or a similar platform and share the link in your submission.

Your video should address the following questions. You don't need to cover every sub-point in depth — aim for clear, conversational explanations over a polished script.

1. What is JSON, and how does Python's `requests` library let you work with it? What does `response.json()` actually return?
2. Walk through how your script goes from a raw API response to a list of dictionaries. What does each step do?
3. Show how your script handles a country without a capital. Then show the test that checks it, and explain why you test your parsing function with a saved file instead of live data.

**Requirements:**
- Keep it to 3–5 minutes
- Use screen sharing to walk through your code when relevant
- Speak in your own words — no need to read from a script

Include the video link in the `URL2` field in the submission form.

---

## Need a GitHub Review?

<details>
<summary>Weekly Git workflow reference (click to expand)</summary>

## Review: The GitHub Cycle

This is your repeatable workflow for every assignment. Wherever you see `assignment-N`, replace `N` with the current assignment number (e.g. `assignment-9`) and use the same branch name in every command for that assignment.

**Get a clean starting point:**

```bash
git checkout main
git pull origin main
git checkout -b assignment-N   # replace N: e.g. assignment-9
```

`origin` is your fork. `git pull origin main` syncs your local main with your fork on GitHub; it's normal to see "Already up to date."

**Save your progress:**

```bash
git status                    # see what's changed (run this often)
git add .                     # stage all changes
git commit -m "describe what you did and why"
git push origin assignment-N  # send your branch to GitHub
```

Repeat `add → commit → push` as often as you like. Committing often gives you more points to return to if something goes wrong.

**Open your pull request:**

On GitHub, open a pull request from `assignment-N` into main. Confirm the base repository is your own fork (`your-username/python-intro-homework`), not `Code-the-Dream-School`.

**Submit your assignment:**

Use the button on the bottom of your lesson page to submit the link to your pull request.

**Close the loop:**

Assignment successful? You can merge your Pull Request.  

Assignment needs revisions?  Make your corrections on your local branch, and be sure to add, commit, and push them.  No need for a new pull request, when you push the changes your open pull request will reflect those new changes.  Resubmit your work the same way you first submitted - same pull request link too! - and you should see success.  

Problems?  Remember to connect with 1:1 mentors if you are experiencing any trouble with this GitHub Cycle.

Once you merge your pull request, be sure your local `main` branch also gets updated by running the following locally in your terminal:

```bash
git checkout main
git pull origin main          # bring the merged changes back to your local machine
```

**If something looks off:**

* Committed to main by accident? (You forgot to create your branch first.) Make the branch now: `git checkout -b assignment-N` carries your latest commits with it, then continue. Your work isn't lost.
* `git push` says your branch has "no upstream"? You haven't pushed this branch before. Run `git push origin assignment-N` to create it on your fork.
</details>

---

<details>
<summary>Rubric (for AirHub reviewer and mentors)</summary>

### Required Deliverables/Tasks

Work happens in the student's forked `python-intro-homework` repo, on an
`assignment-9` branch, with files inside a `week-9/assignment-9/` folder.
`Example — adapt to your own layout`: the folder path and repo location are
organizational conventions — do NOT fail correct code for sitting in a different
folder or path; the reviewer cannot see the student's filesystem. Submission
mechanics (branch, PR base) are not graded from the code. This repo is
cumulative — folders from earlier weeks are expected to remain; do not tell the
student to remove prior-week work. The assignment assumes the virtual environment
and `requirements.txt` from Assignment 8; the reviewer cannot see either, so do
not fail their absence. Expected files: `read_first.txt`, `warmup1.py`,
`warmup2.py`, `warmup3.py`, `mini_project.py`, `test_mini_project.py`, and a copy of
`sample_countries.json` in the assignment folder. The student may also include
practice files for Read First (for example, `country_data.py` and a script that runs
it). Do NOT fail a submission for including them or leaving them out. There are
three warmups; do not ask for a `warmup4.py`.

**This assignment calls live APIs, so almost nothing about the returned data can
be verified.** Every value in every example — ages, counts, country names,
capitals, populations — comes from a live service and changes over time. Grade the
code's structure and behavior, never the specific values it prints. **Do not fail a
student for which key names they used to reach the data** — any reasonable parsing
of the response they actually received is correct. **The one exception is the saved
file, `sample_countries.json`:** it never changes, so the Read First answers and the
values checked in `test_mini_project.py` (13 places, Germany's values, `N/A` for
Antarctica and Bouvet Island) can be verified exactly.

**On the API key:** the REST Countries endpoints require a free key that each student
signs up for themselves. **The reviewer cannot see a student's key**, because the
assignment tells them to keep it in an environment variable rather than in the code —
so an absent key value is expected and must NEVER be failed, and neither is a missing
`.env` file, dashboard, or terminal setup. What *can* be checked in the code: that the
request sends an `Authorization` header carrying the key, and that the key is read from
the environment (for example with `os.environ.get()`) instead of being written
literally in the file. A key hardcoded into a committed file is worth flagging, since
the assignment explicitly tells students not to do that.

- **Read First — Task A: Read a saved response (`read_first.txt`)** — five
  answers about `sample_countries.json`. Required: (1) the top level is a dict, and
  the countries are reached through the keys `"data"` then `"objects"`; (2) an
  expression that reaches Japan's capital, such as
  `data["data"]["objects"][1]["capitals"][0]["name"]` (any expression that works is
  correct); (3) names Antarctica and Bouvet Island, and explains that Antarctica
  has an empty `capitals` list while Bouvet Island has no `capitals` key at all;
  (4) a prediction of three printed values, in any form; (5) the real output, which
  is `13`, `Germany`, and `[]`. **Grade the explanations and the real output, not
  whether the prediction was correct.**
- **Read First — Task B: Judge code you did not write (`read_first.txt`)** — six
  answers. Required: (1) a prediction, in any form; (2) the real last line,
  `IndexError: list index out of range`; (3) names Antarctica and explains that its
  `capitals` list is empty, so index `[0]` does not exist, and explains that nothing
  printed because `parse_countries` crashed before it returned the list; (4) a
  final `"capital"` line that gives `"N/A"` for both an empty list and a missing
  key — for example `country["capitals"][0]["name"] if country.get("capitals") else
  "N/A"`. A first fix such as `... if country["capitals"] else "N/A"` raises
  `KeyError: 'capitals'` on Bouvet Island, and the student is expected to notice
  this and fix it; any final version that handles both cases is correct; (5)
  explains that without a key the API returned status `401` with an `"errors"`
  body that has no `"data"` key, `fetch_data` returned that body without checking
  the status, and the crash happened later in `parse_countries`; and describes a
  status-code check (or `raise_for_status()`) in `fetch_data` that prints a clear
  message; (6) two reasons for testing with a saved file, such as: the file never
  changes, it needs no network or API key, it uses none of the monthly requests, or
  it can include rare cases such as a missing capital. `Example — adapt to your own
  layout`: the wording and format of every answer. **Grade the explanations, the
  fixes, and the judgment, not whether the predictions were correct.**
- **Warmup 1 — Make Your First API Request** — uses `requests.get()` against the
  agify endpoint and prints both the HTTP status code and the full JSON response.
  `Use exactly as written`: `requests.get()`. Required: both the status code and
  the parsed response body are printed. `Example — adapt to your own layout`: the
  age and count values (live data — the example's `age: 40, count: 112758` is
  already out of date), and all label wording.
- **Warmup 2 — Loop Through a JSON List** — fetches the region endpoint, loops the
  returned list, and prints one country name per line, limited to the first 10.
  Required: a loop over the response list, one name per line, and a limit of 10
  results. `Example — adapt to your own layout`: the country names and their order
  (live data), and which name field was used. Required: the request sends the
  student's API key in an `Authorization` header — without it this endpoint returns
  `401` and no data.
- **Warmup 3 — Handle Request Errors** — wraps `requests.get()` in
  `try`/`except requests.exceptions.RequestException` and also checks the status
  code, printing an error message rather than parsing when the request fails or
  the code is not 200. `Use exactly as written`: `except
  requests.exceptions.RequestException`, and a status-code check against 200.
  Required: both guards are present — the exception handler and the status check.
  `Example — adapt to your own layout`: the failing URL used for the test and the
  error message wording.
- **Mini-Project — Country Explorer CLI (`mini_project.py`)** — fetches all
  countries once at startup, parses them into a list of dictionaries carrying a
  name, capital, region, and population for each, then runs a `while`-loop menu
  with three options (1 search by name, 2 filter by region, 3 quit) that
  redisplays until the user quits. Required, because the assignment states each
  one: option 1 does a **case-insensitive partial** match and prints each match
  with capital, region, and population; option 2 filters by region and prints the
  results **sorted by population, largest first**; countries with no capital
  display `N/A` rather than crashing; and the initial request is wrapped in
  `try`/`except` with a status-code check that prints a message and exits on
  failure. Required: parsing is done by a separate function that takes the
  response data and returns the list of dictionaries, and does not call the API;
  and the API key check, the fetch, and the menu are inside an
  `if __name__ == "__main__":` block. `Example — adapt to your own layout`: the
  parsing function's name (`parse_countries` is only a suggestion), the menu text
  and layout, all separators and message wording, the number formatting
  (thousands separators are not required), and every country value shown — names,
  capitals, regions, and populations all come from a live API. The dictionary
  keys the student chooses are their own, so do not fail a different key
  structure. Required: the request sends the student's API key in an
  `Authorization` header, and the data is fetched once at startup rather than on
  every menu action (the free plan allows 1,000 requests per month). Required:
  **all** countries are fetched. One request returns at most 100 countries (25
  without `limit`), so this needs a loop that adds an `offset` to each request
  and stops when `["data"]["meta"]["more"]` is false, as the assignment shows.
  A program that makes a single request runs without an error but quietly misses
  most countries: flag it. `Example — adapt to your own layout`: how the loop is
  written (`while more:`, `while True` with `break`, or a `for` loop over offsets
  that still checks `"more"`), and whether `limit` is 100.
- **Test Your Parser (`test_mini_project.py`)** — at least four `pytest` test
  functions that load `sample_countries.json` and call the student's parsing
  function. Required checks: the result has 13 items; the first item has
  Germany's name, capital (Berlin), region (Europe), and population (83240525);
  Antarctica's capital is `"N/A"`; Bouvet Island's capital is `"N/A"`. Required:
  each test function's name starts with `test_`; no test calls the API or uses
  `requests`; the `pytest` summary line is pasted as a comment at the top of the
  file and shows the tests passing. `Example — adapt to your own layout`: the test
  names, the dictionary keys and the way each test finds a country (by index or by
  name), the loading helper's name, and how many tests check each item (more than
  four tests is fine). The reviewer cannot run `pytest` or see the student's
  folder, so do not fail the file path used to open the JSON file. The step that
  asks students to make a test fail on purpose leaves nothing to grade — do not
  ask for evidence of it.
- **Video reflection (URL2)** — a required submission, but it is not part of the
  code and is not assessed here. Do not fail the code submission for anything
  about the video.

### Optional Deliverables/Tasks

**None.**

</details>
