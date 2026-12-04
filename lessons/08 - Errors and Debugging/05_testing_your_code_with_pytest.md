# Testing Your Code with `pytest`

**Objective**: By the end of this lesson, you will be able to:
  * Explain what a test is and why programmers write tests
  * Install `pytest` and run it from the terminal
  * Write test functions that `pytest` can find and run
  * Read `pytest` output, including the report for a failing test
  * Write tests for the success path and the failure path of a function

---

## What Is a Test?

A **test** is a small piece of code that runs your code and checks the result. If the result is what you expected, the test **passes**. If it is not, the test **fails**, and you know there is a bug.

You can check a program by running it and reading the output. That works for a small script, but it does not scale. Every time you change your code, you would need to run every part of the program again and read every result. A set of tests does this checking for you in less than a second, every time you run it.

Tests also help when you read code that someone else wrote, including code that an AI tool wrote. A test does not trust the code. It checks what the code actually does.

---

## A Quick Review: `assert`

The simplest test in Python is an `assert` statement. It checks a condition. If the condition is `True`, nothing happens. If the condition is `False`, Python raises an `AssertionError`:

```python
def square(number):
    return number * number

assert square(4) == 16   # passes: nothing happens
assert square(3) == 10   # fails: AssertionError
```

Earlier in Python Intro, you wrote `assert` statements in Weeks 6 and 7. They work, but they have two limits:

- The program stops at the **first** failed check, so you never see whether the other checks would pass.
- The `AssertionError` message does not tell you what value the function actually returned.

`pytest` fixes both problems.

---

## Installing `pytest`

`pytest` is not part of the Python standard library. It is a third-party package, so you install it with `pip`. Make sure your virtual environment is active first: you should see `(.venv)` at the start of your terminal prompt.

```bash
pip install pytest
```

If your project has a `requirements.txt` file that lists `pytest`, use that file instead, so you get the same version as everyone else:

```bash
pip install -r requirements.txt
```

Check that it worked:

```bash
pytest --version
```

You should see a version number, such as `pytest 8.3.4`. If you see `command not found: pytest`, your virtual environment is probably not active, or `pytest` is not installed in it. Activate the environment and try again.

---

## Your First Test File

`pytest` looks for tests by name. It follows two rules:

1. The test file's name starts with `test_`, for example `test_converter.py`.
2. Each test is a function whose name starts with `test_`, for example `test_freezing()`.

Here is a file of code to test. Save it as `converter.py`:

```python
def celsius_to_fahrenheit(c):
    return (c * 9 / 5) + 32
```

Save the tests in a second file, `test_converter.py`, in the **same folder**:

```python
from converter import celsius_to_fahrenheit


def test_freezing():
    assert celsius_to_fahrenheit(0) == 32


def test_boiling():
    assert celsius_to_fahrenheit(100) == 212
```

Notice three things:

1. The first line imports the function from `converter.py`. When a `.py` file sits in the same folder, you import it by name without `.py`, just like a standard library module.
2. Each test function contains an assert. You use `assert` inside a test function to tell `pytest` what you expect.
3. Write each test function to check one thing, and name it after what it tests. When a test fails, the name immediately pinpoints what broke.

---

## Running `pytest`

In the terminal, go to the folder that contains both files and run:

```bash
pytest
```

`pytest` finds every `test_` file in the folder, runs every `test_` function, and prints a report:

```
============================= test session starts ==============================
platform darwin -- Python 3.12.0, pytest-8.3.4, pluggy-1.7.0
rootdir: /Users/you/working
collected 2 items

test_converter.py ..                                                     [100%]

============================== 2 passed in 0.00s ===============================
```

Read the report from the bottom up, in the same way that you read a traceback:

- The last line is the summary: `2 passed`.
- Above it, each `.` after `test_converter.py` is one passing test.
- `collected 2 items` means `pytest` found two test functions.

It's normal if your report shows a different platform, Python version, and folder.

---

## Reading a Failing Test

Now imagine that someone made a mistake in the formula and wrote `5 / 9` instead of `9 / 5`:

```python
def celsius_to_fahrenheit(c):
    return (c * 5 / 9) + 32
```

Run `pytest` again:

```
============================= test session starts ==============================
platform darwin -- Python 3.12.0, pytest-8.3.4, pluggy-1.7.0
rootdir: /Users/you/working
collected 2 items

test_converter.py .F                                                     [100%]

=================================== FAILURES ===================================
_________________________________ test_boiling _________________________________

    def test_boiling():
>       assert celsius_to_fahrenheit(100) == 212
E       assert 87.55555555555556 == 212
E        +  where 87.55555555555556 = celsius_to_fahrenheit(100)

test_converter.py:9: AssertionError
=========================== short test summary info ============================
FAILED test_converter.py::test_boiling - assert 87.55555555555556 == 212
========================= 1 failed, 1 passed in 0.01s ==========================
```

This report has more parts. Read it from the bottom up:

1. **The summary line:** `1 failed, 1 passed`.
2. **The short summary:** `FAILED test_converter.py::test_boiling` names the file and the test that failed.
3. **The failure details:** the section under `FAILURES` shows the failing test.
   - The line that starts with `>` is the `assert` that failed.
   - The lines that start with `E` explain the failure. `assert 87.55555555555556 == 212` shows the value the function **returned** on the left and the value the test **expected** on the right.
   - `where 87.55555555555556 = celsius_to_fahrenheit(100)` shows which function call produced that value.
   - `test_converter.py:9` is the line number of the failing `assert` in the test file.
4. **The progress line:** `.F` means the first test passed and the second test failed.

The report tells you exactly what went wrong: `celsius_to_fahrenheit(100)` returned about 87.6 instead of 212. Now you know where to look. The bug is in `converter.py`, not in the test.

Notice that `test_freezing` still passed. The buggy formula happens to give the right answer for 0, because 0 times any number is 0. This is why one test is not enough. Choose test values that a wrong function would get wrong.

> **When a test fails, ask which one is wrong: the code or the test.** Usually it is the code. Sometimes the test expects the wrong value. Never change a test only to make it pass. Change it only when you are sure the expected value was wrong.

---

## Testing the Success Path and the Failure Path

A function has two kinds of paths:

- The **success path** is what happens when the input is good.
- The **failure path** is what happens when the input is bad or something goes wrong.

Many bugs hide in the failure path, because programmers test the success path first and sometimes stop there. Test both.

Here is a function that fails gracefully. It returns `None` instead of crashing when a price is not a number:

```python
# prices.py
def parse_price(text):
    """Convert text like "12.50" to a float. Return None if the text is not a number."""
    try:
        return float(text)
    except ValueError:
        return None
```

Here are tests for both paths:

```python
# test_prices.py
from prices import parse_price


def test_parse_price_valid():
    assert parse_price("12.50") == 12.5


def test_parse_price_whole_number():
    assert parse_price("8") == 8.0


def test_parse_price_not_a_number():
    assert parse_price("twelve") is None


def test_parse_price_empty_text():
    assert parse_price("") is None
```

The first two tests check the success path. The last two check the failure path: they confirm that bad input returns `None` and does not crash. To check for `None`, use `is None`, not `== None`.

---

## Keeping Input Out of Your Tests

`pytest` imports your code file to test it. When Python imports a file, it runs all the code at the top level of that file. If your file asks for `input()` at the top level, `pytest` stops with an error like this:

```
E   OSError: pytest: reading from stdin while output is captured!  Consider using `-s`.
```

To fix this, put the code that runs the program inside an `if __name__ == "__main__":` block. This code runs when you run the file directly with `python`, but not when another file imports it:

```python
# warmup.py
def safe_divide(numerator, denominator):
    try:
        return numerator / denominator
    except ZeroDivisionError:
        return None


if __name__ == "__main__":
    a = float(input("Enter the numerator: "))
    b = float(input("Enter the denominator: "))
    print(safe_divide(a, b))
```

Now `pytest` can import `safe_divide` without running the `input()` lines.

---

## Common Problems

| What you see | What it usually means |
|---|---|
| `command not found: pytest` | Your virtual environment is not active, or `pytest` is not installed in it. |
| `no tests ran` | `pytest` found no tests. Check that the file name and each function name start with `test_`. |
| `ModuleNotFoundError: No module named 'converter'` | The test file cannot find your code file. Check that both files are in the same folder and that the name after `from` matches the file name. |
| `OSError: pytest: reading from stdin while output is captured!` | Your code file calls `input()` at the top level. Move that code into an `if __name__ == "__main__":` block. |

---

### AI Prompt: Predict-Then-Check

Write a function `is_even(number)` that returns `True` for even numbers and `False` for odd numbers. Write three `pytest` tests for it. Before you run `pytest`, predict what the report's summary line will say. Then run it.

Now change the function so that it has a bug, for example `return number % 2 == 1`. Predict which tests will fail, and run `pytest` again. Then share your work with an AI chatbot:

> "I wrote this function and these pytest tests: [paste both]. I predicted [your prediction], and pytest reported [paste the summary]. Without writing new tests for me, can you ask me two questions that will help me decide whether my tests would catch other kinds of bugs?"

---

## Check for Understanding

**Question 1:** Which file will `pytest` find and run automatically?

* A) `converter_tests.py`
* B) `tests.py`
* C) `test_converter.py`
* D) `converter.py`

<details>
<summary>Answer</summary>

**C) `test_converter.py`** — `pytest` looks for files whose names start with `test_`. It does not run `converter_tests.py` or `tests.py` automatically.

</details>

**Question 2:** A failing test reports `E       assert 7 == 10`. What does this tell you?

* A) The test file has a syntax error
* B) The code returned `7`, but the test expected `10`
* C) The test expected `7`, but the code returned `10`
* D) Seven tests passed and ten failed

<details>
<summary>Answer</summary>

**B) The code returned `7`, but the test expected `10`** — in an `assert` like `assert function_call() == expected`, the left side is the value that the code returned, and the right side is the value that the test expected. `pytest` replaces the function call with its result so that you can see both values.

</details>

**Question 3:** A function returns `None` when its input is not valid. Which test checks the failure path?

* A) `assert parse_price("12.50") == 12.5`
* B) `assert parse_price("abc") is None`
* C) `assert parse_price`
* D) `assert parse_price("12.50") is not None`

<details>
<summary>Answer</summary>

**B) `assert parse_price("abc") is None`** — this test gives the function bad input and checks that it returns the safe value. Options A and D test the success path. Option C does not call the function at all, so it always passes.

</details>

**Question 4:** A test fails. What should you check first?

* A) Delete the test, because it is causing the failure
* B) Change the expected value in the test until it passes
* C) Read the failure report to see what the code returned and what the test expected, then decide whether the code or the test is wrong
* D) Run `pytest` again, because tests sometimes fail at random

<details>
<summary>Answer</summary>

**C)** — the failure report shows both values. Usually the code has a bug. Change a test only when you are sure that its expected value is wrong. Deleting or changing a test to make it pass hides the bug instead of fixing it.

</details>

---

## Further Reading

- [pytest Documentation — Get Started](https://docs.pytest.org/en/stable/getting-started.html)
- [pytest Documentation — How to write and report assertions in tests](https://docs.pytest.org/en/stable/how-to/assert.html)
