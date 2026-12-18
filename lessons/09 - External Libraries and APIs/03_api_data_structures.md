# Connecting API Data to Dicts and Lists
 
**Objective**: By the end of this lesson, you will be able to:
  * Navigate nested JSON structures by chaining key lookups
  * Extract specific fields from a raw API response
  * Build a clean list of dicts from API data using a loop
  * Handle missing keys safely using `.get()`
  * Write a reusable function that fetches and returns structured data
  * Test a parsing function with `pytest` and a saved response, without calling the API
---
 
## Before You Start: Get an API Key
 
This lesson uses the [REST Countries API](https://restcountries.com/). The API requires an **API key**: a private string that identifies you when you make a request.
 
1. Create a free account at [restcountries.com/sign-up](https://restcountries.com/sign-up). The free plan does not require a credit card.
2. Copy your API key from your account's **API Keys** page.
3. Store the key in an environment variable called `REST_COUNTRIES_API_KEY`, so you do not have to type it into your code.
On macOS or Linux:
 
```bash
export REST_COUNTRIES_API_KEY="paste-your-key-here"
```
 
On Windows (PowerShell):
 
```powershell
$env:REST_COUNTRIES_API_KEY="paste-your-key-here"
```
 
These commands set the variable only for the current terminal window. If you open a new terminal, run the command again.
 
**Keep your key private.** Do not paste it directly into a `.py` file, and do not commit it to GitHub. Anyone who has your key can use your account's request limit. If your key is ever exposed, delete it on the API Keys page and create a new one.
 
In Python, you read the key from the environment like this:
 
```python
import os
 
api_key = os.environ.get("REST_COUNTRIES_API_KEY")
```
 
You send the key with each request in a **header** called `Authorization`:
 
```python
headers = {"Authorization": f"Bearer {api_key}"}
```
 
The word `Bearer` followed by a space is required. It tells the server what kind of key you are sending.
 
---
 
## Navigating Nested JSON
 
A real API response is rarely a flat dictionary. Most responses are **nested**: dicts containing lists containing more dicts. Learning to trace through this structure is the main challenge of working with APIs.
 
Here is a simplified version of what one country entry looks like in the REST Countries API (the real entry has many more keys):
 
```json
{
  "names": {
    "common": "Finland",
    "official": "Republic of Finland"
  },
  "capitals": [
    { "name": "Helsinki" }
  ],
  "region": "Europe",
  "population": 5530719
}
```
 
Notice:
- `"names"` is itself a dict with multiple keys. It is nested one level deep.
- `"capitals"` is a **list** (some countries have more than one capital). Each item in the list is a **dict**, and the city name is stored under the key `"name"`.
- `"region"` and `"population"` are flat values you can access directly.
If Python stored one of these entries in a variable called `country`, here is how you would reach each field:
 
```python
country["names"]["common"]        # "Finland"  — access the nested dict, then the key
country["names"]["official"]      # "Republic of Finland"
country["capitals"][0]["name"]    # "Helsinki" — capitals is a list: take index 0, then the "name" key
country["region"]                 # "Europe"
country["population"]             # 5530719
```
 
The capital lookup has three steps. Read it from left to right:
 
1. `country["capitals"]` gives you the list of capitals.
2. `[0]` gives you the first item in that list, which is a dict.
3. `["name"]` gives you the city name from that dict.
When you encounter a new API response, **slow down and trace the structure before writing code**. Ask yourself: *is this value a dict, a list, or a plain value? What keys or indices do I need to get where I'm going?*
 
---
 
## Extracting Fields from a Response
 
Once you understand the structure, extracting the fields you need is straightforward. Here is how you fetch a list of European countries and look at the raw response:
 
```python
import os
import requests
 
api_key = os.environ.get("REST_COUNTRIES_API_KEY")
 
response = requests.get(
    "https://api.restcountries.com/countries/v5/region/Europe",
    headers={"Authorization": f"Bearer {api_key}"},
    params={
        "response_fields": "names.common,names.official,capitals,region,population",
        "limit": 100
    }
)
response.raise_for_status()
result = response.json()          # result is a dict, not a list
 
print(type(result))               # <class 'dict'>
print(result.keys())              # dict_keys(['data'])
```
 
The full response is a **dict**. The list of countries is two levels down, inside `"data"` and then `"objects"`. The overall shape looks like this:
 
```json
{
  "data": {
    "objects": [
      { "names": { "common": "Albania", ... }, ... },
      { "names": { "common": "Andorra", ... }, ... },
      ...
    ],
    "meta": {
      "total": ...,
      "count": ...,
      "limit": 100,
      "offset": 0,
      "more": false
    }
  }
}
```
 
So to get the list of countries, you chain two key lookups:
 
```python
countries = result["data"]["objects"]   # countries is a list of dicts
 
print(type(countries))        # <class 'list'>
print(len(countries))         # the number of countries returned
print(countries[0])           # the first country dict, raw from the API
```
 
A few notes about the request parameters:
 
- `response_fields` tells the API to send back only the fields you list. Without it, each country includes 90+ fields.
- `limit` controls how many countries come back in one response. The API sends **25 by default**, so without `limit` you would only get the first 25 European countries. On the free plan, the maximum is 100.
- The `"meta"` dict describes the results. If `"more"` is `true`, there are more results than fit in this response. You do not need to handle this case in this lesson, because 100 is enough for all European countries.
---
 
## Building a Clean List of Dicts
 
Raw API data often contains more fields than you need and can be awkward to work with (like the nested `"names"` dict or the `"capitals"` list of dicts). A common pattern is to **transform** the raw data into a cleaner, flatter structure before using it elsewhere in your program:
 
```python
cleaned = []
 
for country in countries:
    capital_list = country.get("capitals")
    cleaned.append({
        "name": country["names"]["common"],
        "capital": capital_list[0]["name"] if capital_list else "N/A",
        "region": country["region"],
        "population": country["population"]
    })
 
print(cleaned[0])
# Output (the population number will be the current value from the API):
# {'name': 'Albania', 'capital': 'Tirana', 'region': 'Europe', 'population': ...}
```
 
Now `cleaned` is a list of flat, consistent dicts. Notice how similar this is to the list-of-dicts you built when parsing CSV files in Week 7. The same pattern appears whenever data comes from an external source.
 
---
 
## Handling Missing Data with `.get()`
 
Not every place in the API has a capital. Some territories have no capital city, so the `"capitals"` key may be missing or the list may be empty. Accessing a missing key with `country["capitals"]` raises a `KeyError` and crashes your program.
 
`.get()` provides a safe alternative:
 
```python
# Risky — raises KeyError if "capitals" is missing
capital = country["capitals"][0]["name"]
 
# Safe — returns None if "capitals" is missing, then we handle it
capital_list = country.get("capitals")
capital = capital_list[0]["name"] if capital_list else "N/A"
```
 
The second version reads as: *"if the country has a capitals list and it is not empty, take the name of the first item; otherwise use 'N/A'."*
 
You can write this as a one-liner:
 
```python
capital = country["capitals"][0]["name"] if country.get("capitals") else "N/A"
```
 
Whenever you are pulling data out of an API response, ask: *could this key be missing?* If there is any chance it could be, use `.get()`.
 
---
 
### AI Prompt: Scaffold Removal
 
Before moving on, try this on your own.
 
Write a function called `largest_by_population` that takes a list of country dicts in the cleaned format (with keys `"name"`, `"capital"`, `"region"`, `"population"`) and returns the **name** of the most populated country.
 
1. Try writing it without help first.
2. If you're stuck, open your preferred AI chatbot:
   - *"I'm writing a Python function that finds the country with the highest population from a list of dicts. Each dict has keys 'name', 'capital', 'region', 'population'. Can you give me 3 hints without giving me the answer?"*
   - *"I wrote this function: [paste your code]. What's wrong with it? Point me to the concept I should review instead of just fixing it."*
---
 
## Wrapping It in a Function
 
Once the fetch-and-clean logic is working, put it in a function. A function that makes a request and returns structured data is the core building block of the final project:
 
```python
import os
import requests
 
def fetch_european_countries():
    api_key = os.environ.get("REST_COUNTRIES_API_KEY")
    if not api_key:
        print("Error: the REST_COUNTRIES_API_KEY environment variable is not set.")
        return []
 
    url = "https://api.restcountries.com/countries/v5/region/Europe"
    headers = {"Authorization": f"Bearer {api_key}"}
    params = {
        "response_fields": "names.common,capitals,region,population",
        "limit": 100
    }
 
    try:
        response = requests.get(url, headers=headers, params=params)
        response.raise_for_status()
        countries = response.json()["data"]["objects"]
    except requests.exceptions.RequestException as e:
        print(f"Error fetching data: {e}")
        return []
 
    cleaned = []
    for country in countries:
        capital_list = country.get("capitals")
        cleaned.append({
            "name": country["names"]["common"],
            "capital": capital_list[0]["name"] if capital_list else "N/A",
            "region": country["region"],
            "population": country["population"]
        })
 
    return cleaned
```
 
This function:
- Checks that the API key is set before making a request
- Makes the request inside a `try/except` block
- Returns an empty list if something goes wrong (so the caller doesn't crash)
- Transforms the raw data before returning it
- Has a clear, predictable return type: a list of dicts with consistent keys
If your API key is wrong or expired, the server responds with an error status code. `raise_for_status()` turns that into an exception, and the `except` block prints it. If you see an error that mentions `401` or `403`, check your API key first.
 
You can now call the function from anywhere in your program without thinking about HTTP details:
 
```python
countries = fetch_european_countries()
print(f"Found {len(countries)} countries")
```
 
This separation (network logic in one function, display logic somewhere else) is what makes programs maintainable. It also directly mirrors how the final project is structured.
 
---
 
## Putting It All Together
 
Here is a complete script that fetches data, cleans it, and prints a formatted summary. This is the same structure you'll use for the assignment mini-project and the final project:
 
```python
import os
import requests
 
 
def fetch_european_countries():
    api_key = os.environ.get("REST_COUNTRIES_API_KEY")
    if not api_key:
        print("Error: the REST_COUNTRIES_API_KEY environment variable is not set.")
        return []
 
    url = "https://api.restcountries.com/countries/v5/region/Europe"
    headers = {"Authorization": f"Bearer {api_key}"}
    params = {
        "response_fields": "names.common,capitals,region,population",
        "limit": 100
    }
 
    try:
        response = requests.get(url, headers=headers, params=params)
        response.raise_for_status()
        countries = response.json()["data"]["objects"]
    except requests.exceptions.RequestException as e:
        print(f"Error fetching data: {e}")
        return []
 
    cleaned = []
    for country in countries:
        capital_list = country.get("capitals")
        cleaned.append({
            "name": country["names"]["common"],
            "capital": capital_list[0]["name"] if capital_list else "N/A",
            "region": country["region"],
            "population": country["population"]
        })
 
    return cleaned
 
 
def print_summary(countries):
    print(f"\n{'Country':<20} {'Capital':<20} {'Population':>15}")
    print("-" * 56)
    sorted_countries = sorted(countries, key=lambda c: c["population"], reverse=True)
    for c in sorted_countries[:10]:
        print(f"{c['name']:<20} {c['capital']:<20} {c['population']:>15,}")
 
 
if __name__ == "__main__":
    countries = fetch_european_countries()
    if countries:
        print_summary(countries)
```
 
Sample output (the API updates population data regularly, so your numbers will be different):
```
Country              Capital              Population
--------------------------------------------------------
Russia               Moscow               144,444,359
Germany              Berlin                83,294,633
France               Paris                 68,042,591
United Kingdom       London                67,215,293
Italy                Rome                  59,037,798
...
```
 
Notice the two separate functions: one that knows how to fetch and parse data, and one that knows how to display it. This division of responsibility makes each piece easier to test, debug, and reuse.
 
---
 
## Testing Your Parser with a Saved Response
 
In Week 8, you learned to test your functions with `pytest`. Code that calls an API is harder to test, for four reasons:
 
- The live data changes, so you cannot know the expected values ahead of time.
- Each test run needs a network connection and an API key.
- Each test run uses up requests from your monthly limit.
- A rare case, such as a country with no capital, might not be in the data that you get back.
 
The solution is to split the work into two functions. One function **fetches** the data. The other function **parses** it: it takes the data that `response.json()` returns and turns it into a clean list of dicts. The parsing function never calls the API, so you can test it with data that never changes.
 
Here is `fetch_european_countries()` from earlier in this lesson, split into two functions. Save it as `countries.py`:
 
```python
import os
import requests
 
 
def parse_countries(result):
    cleaned = []
    for country in result["data"]["objects"]:
        capital_list = country.get("capitals")
        cleaned.append({
            "name": country["names"]["common"],
            "capital": capital_list[0]["name"] if capital_list else "N/A",
            "region": country["region"],
            "population": country["population"]
        })
    return cleaned
 
 
def fetch_european_countries():
    api_key = os.environ.get("REST_COUNTRIES_API_KEY")
    if not api_key:
        print("Error: the REST_COUNTRIES_API_KEY environment variable is not set.")
        return []
 
    url = "https://api.restcountries.com/countries/v5/region/Europe"
    headers = {"Authorization": f"Bearer {api_key}"}
    params = {
        "response_fields": "names.common,capitals,region,population",
        "limit": 100
    }
 
    try:
        response = requests.get(url, headers=headers, params=params)
        response.raise_for_status()
    except requests.exceptions.RequestException as e:
        print(f"Error fetching data: {e}")
        return []
 
    return parse_countries(response.json())
```
 
Now you can test `parse_countries()` with a small response that you write yourself. It has the same structure as a real response, but it includes only the fields and the countries you need. Save the tests in `test_countries.py`, in the same folder:
 
```python
from countries import parse_countries
 
sample_response = {
    "data": {
        "objects": [
            {
                "names": {"common": "Finland"},
                "capitals": [{"name": "Helsinki"}],
                "region": "Europe",
                "population": 5530719
            },
            {
                "names": {"common": "Antarctica"},
                "capitals": [],
                "region": "Antarctic",
                "population": 1000
            }
        ]
    }
}
 
 
def test_country_with_capital():
    countries = parse_countries(sample_response)
    assert countries[0] == {
        "name": "Finland",
        "capital": "Helsinki",
        "region": "Europe",
        "population": 5530719
    }
 
 
def test_country_without_capital():
    countries = parse_countries(sample_response)
    assert countries[1]["capital"] == "N/A"
```
 
Run `pytest` from that folder, and both tests pass. These tests make no requests and need no API key.
 
Now imagine that someone changes the capital line to `capital_list[0]["name"]`, without the check for an empty list. Run `pytest` again, and **both** tests fail with `IndexError: list index out of range`. Even the Finland test fails, because `parse_countries()` crashes on Antarctica before it can return any list at all. The test for the rare case caught a bug that the live data might have hidden.
 
### Loading a Saved Response from a File
 
A real response is often too long to type into a test file. Instead, you can save a response as a `.json` file and load it in your tests. The `json` module from the standard library does this. `json.load()` reads a JSON file and turns it into Python dicts and lists, in the same way that `response.json()` does for an API response:
 
```python
import json
 
with open("sample_countries.json", encoding="utf-8") as file:
    data = json.load(file)
```
 
The `encoding="utf-8"` part makes sure that names with accents, such as Brasília, load correctly on every computer. You will use a saved response like this one to test your parser in this week's assignment.
 
---
 
## Videos & Further Practice
 
**"Working with JSON Data using the json Module"** (Corey Schafer)
 
[Watch the video](https://youtu.be/9N6a-VLBa2I?si=Zad1rg7c-F9i5hqq) — covers JSON parsing, reading and writing JSON, and working with nested structures in Python.
 
**"Python API Tutorial: Getting Started with APIs"** (Dataquest)
 
[Watch the video](https://youtu.be/Na8h09Goovk?si=vqnwf73rxQRKAWG1) — a practical walkthrough of fetching and parsing real API data, including nested JSON navigation.
 
---
 
## Check for Understanding
 
**Question 1:** A country dict from the REST Countries API looks like this:
 
```python
{"names": {"common": "Germany"}, "capitals": [{"name": "Berlin"}], "region": "Europe"}
```
 
How do you access the string `"Germany"`?
 
* A) `country["names"]`
* B) `country["names"]["common"]`
* C) `country["names"][0]`
* D) `country["common"]`
<details>
<summary>Answer</summary>
**B) `country["names"]["common"]`** — `country["names"]` returns the inner dict `{"common": "Germany"}`. You then access `"common"` on that dict to get the string. `country["names"][0]` would try to use the integer `0` as a key in a dict, which raises a `KeyError`.
 
</details>
**Question 2:** Using the same country dict from Question 1, how do you access the string `"Berlin"`?
 
* A) `country["capitals"]["name"]`
* B) `country["capitals"][0]`
* C) `country["capitals"][0]["name"]`
* D) `country["name"][0]["capitals"]`
<details>
<summary>Answer</summary>
**C) `country["capitals"][0]["name"]`** — `country["capitals"]` is a list, so you use `[0]` to get the first item. That item is a dict, so you use `["name"]` to get the city name. Option B stops one step too early: it returns the dict `{"name": "Berlin"}`, not the string. Option A raises a `TypeError`, because you cannot use a string key on a list.
 
</details>
**Question 3:** You want to safely access the `"nickname"` key from a dict that might not have it. Which options are safe?
 
* A) `data["nickname"]`
* B) `data.get("nickname")`
* C) `data.get("nickname", "Unknown")`
* D) Both B and C are safe
<details>
<summary>Answer</summary>
**D) Both B and C are safe** — `.get("nickname")` returns `None` if the key is missing (no `KeyError`). `.get("nickname", "Unknown")` returns `"Unknown"` as the default. Both avoid crashing. Direct access with `data["nickname"]` will raise a `KeyError` if the key doesn't exist.
 
</details>
**Question 4:** You call `response.json()` on a REST Countries API response. The list of countries is inside `"data"`, then `"objects"`. What expression gives you the `"region"` of the first country?
 
* A) `response.json()[0]["region"]`
* B) `response.json()["objects"][0]["region"]`
* C) `response.json()["data"]["objects"][0]["region"]`
* D) `response.json()["data"][0]["region"]`
<details>
<summary>Answer</summary>
**C) `response.json()["data"]["objects"][0]["region"]`** — The response is a dict. `["data"]` gives you the inner dict, `["objects"]` gives you the list of countries, `[0]` gives you the first country dict, and `["region"]` gives you the field. It is often cleaner to store the list first: `countries = response.json()["data"]["objects"]`, then `countries[0]["region"]`.
 
</details>
**Question 5:** What does the following function return if the network request raises a `RequestException`?
 
```python
def fetch_data():
    try:
        response = requests.get("https://example-api.com/data")
        response.raise_for_status()
        return response.json()
    except requests.exceptions.RequestException:
        return []
```
 
* A) `None`
* B) `{}`
* C) `[]`
* D) It re-raises the exception
<details>
<summary>Answer</summary>
**C) `[]`** — When a `RequestException` occurs, the `except` block runs and returns an empty list. This is a deliberate design choice: the caller gets back an empty list instead of a crash, and can check `if data:` before using the result.
 
</details>
**Question 6:** You're building a list of dicts from an API response. What is wrong with this code?
 
```python
result = []
for item in api_data:
    result = {"name": item["name"], "count": item["count"]}
```
 
* A) `api_data` should be parsed with `.json()` first
* B) `result` is being overwritten on each iteration instead of appended to
* C) The dict keys should be integers, not strings
* D) Nothing — the code is correct
<details>
<summary>Answer</summary>
**B) `result` is being overwritten on each iteration instead of appended to** — `result = {...}` replaces the variable each time through the loop, so you end up with only the last item. The fix is `result.append({...})` to add each dict to the list.
 
</details>
**Question 7:** Why should you test your parsing function with a saved response instead of live data from the API?
 
* A) A saved response has the same values every time, so your tests can check exact values
* B) The tests do not need a network connection or an API key
* C) The tests do not use up your monthly requests
* D) All of the above
<details>
<summary>Answer</summary>
**D) All of the above** — live data changes, needs a network connection and a key, and counts against your request limit. A saved response gives the same result on every run. You can also add rare cases to it, such as a country with no capital, so that your tests always check them.
 
</details>
---
 
## Further Reading
 
- [requests Documentation — JSON Response Content](https://requests.readthedocs.io/en/latest/user/quickstart/#json-response-content)
- [requests Documentation — Custom Headers](https://requests.readthedocs.io/en/latest/user/quickstart/#custom-headers)
- [REST Countries API Documentation](https://restcountries.com/docs/countries)
- [W3Schools — Python JSON](https://www.w3schools.com/python/python_json.asp)
- [Real Python — Working with JSON Data in Python](https://realpython.com/python-json/)
 
