## Python Intro Learning Objectives

By the end of this course, students will be able to:

* Write and execute Python scripts using core language features: variables, data types, control flow, loops, and functions.
* Work with Python's core data structures (lists, tuples, dictionaries, sets) and choose appropriate structures for different tasks.
* Navigate a professional environment using the command line, VS Code, and Git/GitHub.
* Read and write data from external sources including text files, CSV files, and public APIs.
* Write robust, modular programs using error handling, defensive programming, and reusable functions.
* Apply algorithmic thinking to sorting and searching problems.
* Read code they did not write: predict its output, read tracebacks, trace loops by hand, and find bugs, including bugs that run without an error.
* Write tests that check their own code, first with `assert` statements and then with `pytest`.
* Demonstrate proficiency by building a tested CLI tool that integrates with a public API.

## Week-by-Week Learning Objectives

| Week | Lesson                         | Learning Outcomes                                                                                                                                                                                                                                                                                               |
|------|--------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1    | Python Basics                  | - Variables, data types, print/input<br>- Simple scripts that produce tangible output<br>- Debugging basics: reading error messages<br>- Conceptual intro to version control<br>- Predict the output of type conversions, then run the code and explain any difference<br>- Read a `TypeError` traceback and fix the line that caused it |
| 2    | CLI & Professional Environment | - Install Python locally and configure VS Code<br>- Basic CLI navigation (cd, ls/dir, mkdir, pwd, etc.)<br>- Understand the role of the terminal in a professional development workflow<br>- Run Python scripts from the command line<br>- Install Git; understand repos and commits conceptually<br>- Read terminal error messages (wrong directory, file not found, command not found) and explain what they mean<br>- Read `git status` output and explain it |
| 3    | Control Flow                   | - if/else logic and comparison operators<br>- Boolean operators (and, or, not)<br>- Decision-making scripts (e.g., text-based prompts)<br>- Create/clone a GitHub repository; make first commit and open a pull request<br>- Predict which branch of an `if`/`elif` chain runs<br>- Find logic bugs that run without an error<br>- Review a classmate's pull request |
| 4    | Core Data Structures           | - Lists, tuples, dictionaries, and sets<br>- Why different structures exist and when to use each<br>- List comprehensions<br>- Predict the result when two variables refer to the same list<br>- Read a `KeyError` traceback<br>- Identify when a set or dictionary fits a task better than a list |
| 5    | Iteration & Algorithms         | - For and while loops<br>- Loop patterns: counting, accumulating, searching<br>- Sorting and searching algorithms using loops<br>- Debugging loops<br>- Looping over structured data<br>- Trace a loop by hand with a trace table<br>- Find loop bugs that run without an error (off-by-one, an accumulator reset inside the loop, changing a list while looping over it) |
| 6    | Functions & Scope              | - Defining functions with parameters and return values<br>- Understanding variable scope<br>- Refactoring earlier scripts into modular functions<br>- Write `assert` statements that check your own functions<br>- Write an `assert` that fails because of a planted bug<br>- Recognize a function that prints a value instead of returning it |
| 7    | Text Data & Modules            | - Reading and writing .txt and .csv files<br>- Parsing lines into data structures (lists of dicts)<br>- Standard library modules: csv, os, datetime<br>- When to write your own code vs. import a module<br>- Write `assert` checks for file-parsing functions<br>- Find file-handling bugs that run without an error (a header row treated as data, numbers read as strings, `"w"` used where `"a"` was needed) |
| 8    | Errors & Debugging             | - try/except and common runtime errors<br>- Defensive programming patterns<br>- Writing code that fails gracefully<br>- Conceptual intro to pip and virtual environments<br>- Install `pytest` with pip and read its failure output<br>- Write tests for success and failure paths<br>- Recognize a bare `except: pass` that hides real errors |
| 9    | External Libraries & APIs      | - requests library and JSON parsing<br>- Calling a public API and handling the response<br>- Connecting API data back to dicts and lists<br>- Read API documentation and a raw JSON response before writing code<br>- Test JSON-parsing functions against a saved response |
| 10   | Final Project I                | - Build a Python program that fetches data from a public web API, transforms it into structured Python data, and handles errors robustly<br>- Create a command-line interface that lets a user query or interact with the API data in real time.<br>- Write tests for the functions that transform API data, keeping fetching separate from transforming |
| 11   | Final Project II               | - Extend the final project by building a data visualization that answers a specific question about API data or clean, process, and export API data into a structured CSV file for external use.<br>- Review another student's project: read the code, run their tests, and leave one pull request comment |

### Note on Git/GitHub & CLI Progression

Version control and CLI skills are woven into the first three weeks alongside Python content, rather than occupying a dedicated week.

* Week 1: Students use an [Google Colab](https://colab.research.google.com/) since the focus is on Python syntax. A conceptual intro to version control (what/why) is included, but no tooling yet. Students upload .py file (downloaded from the IDE) for assignment submission.
* Week 2: Local environment setup; CLI navigation and terminal fluency; running Python scripts from the command line; Git installation and configuration. Students paste terminal output for assignment submission.
* Week 3: First content week (Control Flow). Students create/clone a GitHub repository and submit their assignment via first commit and PR, establishing the Git workflow for the rest of the course.
* Weeks 4-11: Normal Git workflow

## Final Project

The final project spans two weeks and uses a "structured choice" model: a mandatory core and CLI tool that all students complete (Week 10), followed by a choice of two extension tracks (Week 11).

### Week 10: Core Requirements + CLI Tool

Completed by all students.

**Phase 1: Core Requirements**
* External data integration: connect a public web API using the requests library.
* Data transformation: parse JSON response into a list of dictionaries.
* Defensive programming: implement try/except blocks to handle connection and runtime errors.
* Modular design: refactor all logic into reusable functions with clear parameters and return values.
* Testing: write `pytest` tests for the functions that transform API data. Keep fetching separate from transforming, so these functions can be tested without calling the API.

**Phase 2: CLI Tool (required)**
* Build a command-line interface where users can query or interact with the fetched data in real time, including argument-based behavior.

### Week 11: Student Choice Extension

* Option A - Visual Analysis: Use fetched data to create visualizations using Matplotlib that answer specific data questions.
* Option B - Data Pipeline: Clean and process API data and export it into a structured CSV file for external use.

**Universal technical requirements:**
* Modular design: reusable functions with clear parameters and return values.
* Standard library usage
* Version control 
* Video design rationale and demo
