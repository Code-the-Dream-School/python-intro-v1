# Assignment 1 — Python Basics

## Submission Instructions

This week's work is done in **Google Colab**, a free cloud notebook you run in your browser at [colab.research.google.com](https://colab.research.google.com/). We'll work on local setup next week.

Here's a short video describing how to submit this week's assignment in Colab: https://youtu.be/WQAGudXZ5rs

1. **Keep your whole script in one cell.** Colab lets you split code across multiple cells, but for this assignment put all of your code in a **single cell** so it runs top to bottom, just like the `.py` file you'll submit. See the Simple Scripts lesson for why this matters.
2. **Saving:** Colab saves automatically to your Google Drive as long as you're signed in with your Google account, so your notebook will be there next time. You can also save any time with **File → Save**.

When you're finished, you'll upload your code to the GitHub repository you created in Lesson 1.4 using GitHub's web editor and open a pull request. The steps below walk you through the whole process.

> **Don't feel concerned if the GitHub steps feel unfamiliar.** Terms like "branch" and "pull request" will be covered in detail in Weeks 2 and 3. For now, just follow the steps below. You don't need to understand what they mean yet.

Submit two links in CTD Learns:
- **URL1:** A link to your pull request on GitHub (see steps below)
- **URL2:** A link to your video reflection

---

### Step 1 — Copy your code from Google Colab

In Colab, click anywhere inside your code cell, select all of your code (**Ctrl+A** on Windows, **Cmd+A** on Mac), and copy it (**Ctrl+C** / **Cmd+C**). Because you kept everything in one cell, this grabs your entire script at once.

### Step 2 — Create a new file in your GitHub repository

1. Go to [github.com](https://github.com) and open the repository you created in Lesson 1, Section 4: Version Control (it should be named something like `maria-santiago-python`)
2. Click the **Add file** button near the top right, then choose **Create new file**
3. In the filename field at the top, type `assignment-1.py`
4. Click in the large text area below the filename and paste your code (**Ctrl+V** / **Cmd+V**)

### Step 3 — Commit to a new branch and open a pull request

Scroll down to the **Commit new file** section at the bottom of the page.

1. Leave the commit message as-is or write something brief like `Add assignment 1`
2. Select **Create a new branch for this commit and start a pull request**
3. GitHub will suggest a branch name — change it to `assignment-1`
4. Click **Propose new file**
5. On the next page (Open a pull request), click **Create pull request**

You now have an open pull request. Copy the URL from your browser's address bar — it will look like `https://github.com/your-username/your-repo-name/pull/1`. This is what you submit in CTD Learns as **URL1**.

### If you need to update your submission

If you need to make changes after submitting (for example, if your mentor asks you to fix something) you don't need to open a new pull request. Just edit the file on the same branch:

1. Go to your repository on GitHub
2. Click the branch dropdown (it says **main** by default) and select **assignment-1**
3. Click on `assignment-1.py` to open the file
4. Click the **pencil icon** (Edit this file) in the top right of the file view
5. Make your changes in the editor
6. Scroll down to **Commit changes**, leave the option set to **Commit directly to the `assignment-1` branch**, and click **Commit changes**

As before, grab the link and complete the assignment submission form.

---

## Assignment: Profile Card Builder

This week, you'll write one script that builds up to a formatted profile card. Each section adds a new concept.

Work through the sections in order. You don't need to delete earlier sections as you go; just keep adding to the same file.

---

### Read First

Before you write any code this week, you will read some code. Programmers read code every day, and reading it carefully is a skill you can practice. Every assignment in this course starts with a short Read First section.

Do both tasks below in a **new, separate Colab cell**, not in the cell that holds your script. Write your answers as comments (lines that start with `#`) at the top of your script. You only need to submit your comments. You do not need to submit the code from these tasks.

#### Task A: Predict, then run

Read each line below, but do not run it yet. For each line, write down what you think Python will print.

Copy these lines exactly as written:

```python
print(int("42") + 8)
print("42" + "8")
print(int(7.9))
print(10 / 2)
print(float("3") * 2)
```

Now run the cell and compare the real output with your predictions. For each line where your prediction was different, write one sentence that explains why Python printed what it did. If all of your predictions were correct, choose one line and explain why it prints what it does.

> **You are not graded on whether your predictions are correct.** You are graded on your explanations. A wrong prediction with a clear explanation is a strong answer. Make your predictions before you run the code, because a wrong prediction shows you exactly what to learn next.

#### Task B: Read the traceback

Copy this code exactly as written into your separate cell and run it. When it asks for your age, type a number.

```python
age = input("How old are you? ")
print("Next year you will be", age + 1)
```

Python stops and shows an error message. Read the message from the bottom up. Then write these four answers as comments:

1. The type of error.
2. The line of code that caused the error.
3. What the error means, in your own words.
4. A corrected version of that line.

Your comments can follow this layout. This is an example, so adapt it as you like:

```python
# READ FIRST
# Task A
# Line 1: I predicted ___. Python printed ___.
# (Write one line like this for each of the five lines.)
# Explanation: ___
#
# Task B
# 1. Error type: ___
# 2. Line that caused it: ___
# 3. What it means: ___
# 4. Corrected line: ___
```

---

### Section 1: Variables and Types

Declare one variable of each of the four basic types below, then print each variable along with its type using `type()`:

```python
name = "Alex"
age = 27
height = 5.9
is_student = True

print(name, type(name))
print(age, type(age))
print(height, type(height))
print(is_student, type(is_student))
```

Expected output:
```
Alex <class 'str'>
27 <class 'int'>
5.9 <class 'float'>
True <class 'bool'>
```

Use your own values — not the ones above!

---

### Section 2: User Input and Math

Add to your script: use `input()` to ask for the user's name and the year they were born. Compute their approximate age and print a sentence. The example below shows the format — your greeting will use the name and birth year the user types:

```
Hi, Jordan! You are approximately 24 years old.
```

> **Hint:** `input()` always returns a string. Convert the birth year to `int` before doing math.

---

### Section 3: Type Conversion and f-strings

Add to your script: ask the user to enter two numbers (as separate inputs). Convert both to `float`, multiply them, and print the result using an f-string. The example below shows the format — your two numbers and their product will differ:

```
12.5 × 4.0 = 50.0
```

---

### Section 4: Formatted Receipt

Add to your script: using only variables and `print()` — no `input()` — print a formatted receipt. Store the item name, price, and quantity in variables, and compute the total from those variables:

```
===========================
        RECEIPT
===========================
Item:      Python textbook
Price:     $29.99
Quantity:  2
---------------------------
Total:     $59.98
===========================
```

Use your own item, price, and quantity. The border style and spacing above are an example — any clean, labeled layout is fine, as long as the total is computed from your variables.

---

### Section 5: Mini-Project — Profile Card

Finally, tie it all together. Use `input()` to ask the user for:

1. Their name
2. Their hometown
3. Their favorite hobby
4. One fun fact about themselves
5. The year they were born

Then print a formatted profile card using f-strings. Compute their age from the birth year — don't ask for it directly.

```
╔══════════════════════════════╗
      PROFILE: Alex Rivera
╚══════════════════════════════╝
Hometown:   Chicago, IL
Hobby:      Rock climbing
Fun fact:   I've visited 12 countries.
Age:        27
```

Align the labels so the output looks clean. The border style above is an example — any clean, aligned layout is fine.

---

## Video Reflection

Record a short video (3–5 minutes) on YouTube, Loom, or a similar platform and share the link in your submission.

Your video should address the following questions. You don't need to cover every sub-point in depth — aim for clear, conversational explanations over a polished script.

1. What is a variable, and why does Python require you to pay attention to data types when writing code? Give an example from your assignment.
2. Walk through one section of your script and explain what it does line by line.
3. Describe a Python error message you encountered. What did it tell you, and how did you resolve it?

**Requirements:**
- Keep it to 3–5 minutes
- Use screen sharing to walk through your code when relevant
- Speak in your own words — no need to read from a script

Include the video link in the `URL2` field in the submission form.

---

<details>
<summary>Rubric (for AirHub reviewer and mentors)</summary>

### Required Deliverables/Tasks

All five sections live in one file, `assignment-1.py`, added in order, with the
Read First answers as comments at the top. Earlier sections stay above later
ones — do NOT fail a submission for keeping earlier sections in the file.
Submission mechanics (GitHub branch, pull request) are not graded from the code.

- **Read First — Task A: Predict, then run** — comments at the top of the file
  that record a prediction and the real output for each of the five lines, plus
  at least one sentence explaining a difference between a prediction and the real
  output. If every prediction was correct, the student instead explains why one
  line prints what it does. **Grade the explanation, not the prediction.** Do NOT
  fail a student because a prediction was wrong; a wrong prediction with a sound
  explanation is a strong answer. The real outputs are `50`, `428`, `7`, `5.0`,
  and `6.0`. If a recorded real output does not match these, mention it in
  feedback, but do not fail for it. An explanation is sound if it names the
  actual cause, for example: `int()` drops the decimal part instead of rounding,
  `/` always returns a float, or `+` joins two strings instead of adding numbers.
  `Example — adapt to your own layout`: the comment template is a suggestion, and
  any readable format is fine.
- **Read First — Task B: Read the traceback** — four comment answers: (1) the
  error type, `TypeError`; (2) the line that caused it,
  `print("Next year you will be", age + 1)` (also accept "line 2"); (3) an
  explanation in the student's own words that `input()` returns a string and
  Python cannot add a string and an integer; (4) a corrected line, such as
  `print("Next year you will be", int(age) + 1)`. Also accept a fix that
  converts on the first line, such as `age = int(input(...))`. Accept any
  wording that shows the student understands the cause. `Example — adapt to your
  own layout`.
- **Read First — code snippets** — the five Task A lines and the Task B code are
  practice code. Do NOT fail a submission for leaving them out of
  `assignment-1.py`. If a student left the Task B code in the script without
  commenting it out, the script stops with a `TypeError`; mention this in
  feedback, but do not fail for it.
- **Section 1 — Variables and Types** — four variables, one each of `str`, `int`,
  `float`, and `bool`, each printed with `type()`. `Example — adapt to your own
  layout`: do not fail values that differ from `Alex`/`27`/`5.9`/`True`; the four
  types and the `type()` call are what matter. (Watch: a number in quotes like
  `"27"` is a `str`, not an `int`.)
- **Section 2 — User Input and Math** — uses `input()` for a name and birth year,
  converts the birth year with `int()`, computes an approximate age, and prints a
  greeting sentence. `Example — adapt to your own layout`: the name and age in
  "Hi, Jordan! ... 24 years old." are samples; do not require the literal
  "Jordan" or "24". Required: age is computed from the birth year, not asked for
  directly.
- **Section 3 — Type Conversion and f-strings** — two separate numeric inputs,
  both cast to `float`, multiplied, product printed with an f-string. `Example —
  adapt to your own layout`: do not require the literal `12.5`/`4.0`/`50.0`, and
  accept the multiply symbol written as `×`, `x`, or `*`.
- **Section 4 — Formatted Receipt** — item, price, and quantity stored in
  variables (no `input()` here), total computed from them, printed as a labeled
  receipt with money shown to two decimals (`:.2f`). `Example — adapt to your own
  layout`: student's own item/price/quantity expected; border characters and exact
  spacing are a sample — do not fail a different layout. Required: the total is
  computed, not hard-coded as a literal.
- **Section 5 — Mini-Project: Profile Card** — five inputs (name, hometown, hobby,
  fun fact, birth year), age computed from the birth year, card printed with
  f-strings and aligned labels. `Example — adapt to your own layout`: values come
  from user input, and any border style or alignment approach is fine. Formatting
  is subjective — accept any clean, readable card; only messy, unreadable output
  is a problem.
- **Video reflection (URL2)** — a required submission, but it is not part of the
  code and is not assessed here. Do not fail the code submission for anything about
  the video.

### Optional Deliverables/Tasks

**None.**

</details>
