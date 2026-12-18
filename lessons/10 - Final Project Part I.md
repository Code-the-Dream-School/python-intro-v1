# Lesson 10 — Final Project Part I

**Lesson Overview**

The final project spans two weeks. This week you build the foundation that every student completes: a Python program that connects to a real public API, transforms the data it returns, and lets a user interact with it through a command-line interface.

Next week you'll extend what you build here by choosing one of two tracks — a data visualization or a data pipeline. Your Week 11 work builds directly on top of Week 10, so getting the core program right this week matters.

* **Before you start coding, read through the [Final Project Overview](https://github.com/Code-the-Dream-School/python-intro-v1/blob/e806b92ce4fb9fb0341679952fceeb6ee2ae16ee/resources/final-project-overview.md) to understand the full two-week arc, the API options, and the rubric your project will be evaluated against.**

> ⚠️ **Your final project goes in a NEW repository, not your homework repo.**
>
> For Weeks 10 and 11, you'll work in your own fork of the [python-intro-final-project](https://github.com/Code-the-Dream-School/python-intro-final-project) starter repo. Do **not** add your project to `python-intro-homework`, and don't create a `week-10` folder there. [Step 4 of Planning Your Project](https://github.com/Code-the-Dream-School/python-intro-v1/blob/main/lessons/10%20-%20Final%20Project%20Part%20I/01_planning.md#step-4--set-up-your-final-project-repository) walks you through the setup.
>
> **Quick check:** in your project folder, run `git remote -v`. You should see `python-intro-final-project`. If you see `python-intro-homework`, you're in the wrong repo.

**Learning Objectives**

This week, I can...

* Explore a public API in the browser and identify the fields I'll use before writing any code.
* Fetch data from an API, parse the response into a list of dictionaries, and wrap the call in `try/except`.
* Build a CLI (command-line interface) that accepts user input, applies at least one meaningful interaction, and handles unexpected input without crashing.
* Write `pytest` tests for the function that transforms my API data, using sample records copied from a real response, without calling the API.

## Topics

1. **[Planning Your Project](https://github.com/Code-the-Dream-School/python-intro-v1/blob/main/lessons/10%20-%20Final%20Project%20Part%20I/01_planning.md)**

   Phase 0: exploring your API in the browser before writing code; identifying the fields you'll use; sketching your function signatures; setting up the starter repository

3. **[Building the Core Program](https://github.com/Code-the-Dream-School/python-intro-v1/blob/main/lessons/10%20-%20Final%20Project%20Part%20I/02_core_program.md)**

   Phase 1: fetching data with `requests`; parsing the JSON response into a list of dictionaries; wrapping calls in `try/except`; organizing logic into functions with clear parameters and return values; testing `process_data()` with sample data and `pytest`

5. **[Building the CLI](https://github.com/Code-the-Dream-School/python-intro-v1/blob/main/lessons/10%20-%20Final%20Project%20Part%20I/03_cli_tool.md)**

   Phase 2: accepting user input with `input()` or `argparse`; implementing at least one meaningful interaction (filter, lookup, or comparison); formatting results for the terminal; handling unexpected input without crashing
