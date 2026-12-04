# Assignment 5 Answer Key — Iteration and Algorithms

## File Setup

- Forked `python-intro-homework` repo, `assignment-5` branch, work inside `week-5/assignment-5/`.
- Submitted as a PR from `assignment-5` into `main`. **URL1** = the PR link; URL2 = video (not assessed).
- Separate `.py` files: `warmup1.py`, `warmup2.py`, plus `mini_project.py`.
- Read First answers go in `read_first.txt`. A practice file for running the Read First code may or may not be present; either is fine.
- The assignment previously had four warmups. "Sum with a For Loop" and "Linear Search" were removed: Read First Task A now covers accumulation, and the mini-project already requires a linear search.
- The mini-project copies the provided `numbers` list from `week-5/data/numbers.py` into the script — expect the list pasted near the top.

---

## Read First — Task A: Trace a loop — **Graded on the explanation and fix**

Correct trace table:

```
i | steps[i] | total
--+----------+------
1 | 6100     | 6100
2 | 3900     | 10000
3 | 7500     | 17500
4 | 5000     | 22500
```

Real output: `Total steps: 22500`. The correct total is 26700.
**Explanation:** `range(1, len(steps))` starts at index 1, so `steps[0]` (4200) is never added.
**Fix:** `for i in range(len(steps)):`, or `for step in steps:` with `total += step`.
**Common misses:** a trace that starts at `i = 0` (the student read what the code *should* do, not what it does; that is a good explanation opportunity, not a failure); a trace that runs to `i = 5` (this would cause an `IndexError`, so it shows confusion about where `range` stops).

## Read First — Task B: Changing a list while you loop over it — **Graded on the explanation and fix**

Real output: `Passing scores: [48, 90, 72]`. The 48 should have been removed.
With `print("Checking", score)` added, the loop checks 55, 90, 72, 40. It never checks 48.
**Explanation:** removing 55 moves every later score one position to the left. 48 moves into position 0, which the loop has already checked, so the loop continues at position 1 with 90.
**Fix:** build a new list instead of changing the one being looped over:

```python
scores = [55, 48, 90, 72, 40]
passing = []
for score in scores:
    if score >= 60:
        passing.append(score)
print("Passing scores:", passing)
```

Also accept a list comprehension or looping over a copy (`for score in scores[:]:`). The fixed program prints `[90, 72]`.
**Mentor note:** the debugging-loops lesson shows the same bug with `[1, 2, 4, 5]` (the `4` is skipped) and explains why. Students who read it closely should recognize the pattern; the task checks that they can explain it with different data.

## Warmup 1: Input Validation with a While Loop — **Objective**

`while` loop that re-prompts until a positive integer is entered, then reports it and stops.

```
Enter a positive integer: -3
That's not a positive integer. Try again.
Enter a positive integer: hello
That's not a positive integer. Try again.
Enter a positive integer: 7
Got it: 7
```

**Correct if:** the loop repeats on bad input and exits only on a valid positive integer; non-numeric input (`hello`) is handled without crashing — via `try`/`except` or `str.isdigit()`.
**Common miss:** no guard against non-numeric text → `ValueError` crash; accepting `0` or negatives as valid; validating only once instead of looping.

## Warmup 2: FizzBuzz — **Objective**

Loop 1–30, one word per line, combined case checked first.

```
1
2
Fizz
4
Buzz
Fizz
7
8
Fizz
Buzz
11
Fizz
13
14
FizzBuzz
...
```

**Correct if:** divisible-by-both check (`n % 3 == 0 and n % 5 == 0` → `FizzBuzz`) comes before the individual checks; range is 1–30 inclusive (`range(1, 31)`).
**Common miss:** checking `% 3` or `% 5` first, so 15/30 print `Fizz`/`Buzz` instead of `FizzBuzz`; off-by-one range stopping at 29.

## Mini-Project: Number Cruncher — **Objective** (with subjective menu formatting)

Menu-driven `while` loop over the provided `numbers` list; redisplays until Quit.

```
=== Number Cruncher ===
1. Find minimum
2. Find maximum
3. Search for a number
4. Sort the list
5. Quit
Choose an option (1-5):
```

Each option must be **hand-rolled** — the assignment forbids `min()`, `max()`, `.index()`, `in`, `sorted()`, and `.sort()`:

1. **Minimum** — loop tracking the smallest value seen.
2. **Maximum** — loop tracking the largest value seen.
3. **Search** — prompt for a number, linear-search loop, print index or a not-found message.
4. **Sort** — **bubble sort** using the swap-until-no-swaps flag: `swapped = False` per pass, set `True` on each swap, repeat until a pass makes zero swaps. Print the sorted list.
5. **Quit** — goodbye message, exit the loop.

**With the shipped `numbers` list** (`week-5/data/numbers.py`): min = `3`, max = `93`, and sorted ascending:

```
[3, 5, 8, 14, 17, 22, 29, 31, 40, 42, 47, 55, 59, 61, 66, 74, 78, 83, 86, 93]
```

**Correct if:** all five options work; min/max/search/sort are implemented manually; sort is bubble sort with the `swapped` flag terminating the passes; the menu reappears after each operation and exits only on Quit.
**Common miss (flag as correctness issue):** any banned built-in (`min`, `max`, `.index()`, `in`, `sorted`, `.sort()`); a sort that isn't bubble sort (e.g. selection sort or a fixed pass count instead of the swap-flag loop). Also watch for a menu that doesn't loop back, or option-3 search reusing the forbidden `in`. In the search, watch for printing "not found" inside the loop on every mismatch instead of once after the loop ends (this note moved here from the removed Linear Search warmup).
**Menu formatting (subjective):** exact banner/spacing is free — accept any readable layout; only invalid-choice handling and clean redisplay matter.
