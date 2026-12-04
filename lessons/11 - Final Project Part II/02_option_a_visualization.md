# Option A — Data Visualization with `matplotlib`

Option A has you build a data visualization that answers a specific question about your data. We'll use `matplotlib`, a library that makes static, animated, and interactive data visualizations in Python. 

If you prefer video learning, start by watching this excellent overview:

> ["How to Use matplotlib in 4 minutes"](https://youtu.be/D4VlmL3G4_o?si=XuQNbap7QOT3BM-M), by Kite

---

## What matplotlib Does

`matplotlib` is Python's most common library for creating charts. You give it data, tell it what kind of chart to make, and it produces an image you can display or save to a file.

You don't need to know much about it to complete this track — the same five or six function calls cover everything you need.

Start by installing it:

```bash
pip install matplotlib
pip freeze > requirements.txt   # update your requirements file
```

---

## A Minimal Working Example

Run this before you touch your project. It uses fake data; the goal is to see a chart and understand the pattern, separately from your API data.

```python
import matplotlib.pyplot as plt

# Fake data — you'll replace this with your API data later
labels = ["Category A", "Category B", "Category C", "Category D"]
values = [42, 78, 31, 55]

plt.bar(labels, values)
plt.xlabel("Category")
plt.ylabel("Count")
plt.title("Sample Bar Chart")
plt.tight_layout()
plt.savefig("sample_chart.png")
plt.show()
```

Run it. A window should open showing a bar chart, and a file called `sample_chart.png` should appear in your project folder.

If that works, you've learned the core pattern! Time to adapt it to your project.

---

## The Calls You'll Use

| Call | What it does |
|---|---|
| `plt.bar(labels, values)` | Creates a bar chart. `labels` is a list of strings; `values` is a list of numbers. |
| `plt.xlabel("text")` | Labels the x-axis. |
| `plt.ylabel("text")` | Labels the y-axis. |
| `plt.title("text")` | Adds a title to the chart. |
| `plt.tight_layout()` | Adjusts spacing so labels don't get cut off at the edges. |
| `plt.savefig("filename.png")` | Saves the chart as a PNG. Call this *before* `plt.show()`. |

> **Note:** `plt.show()` is optional when saving to a file. If you call both, call `plt.savefig()` first — `plt.show()` clears the figure, so anything saved after it will be blank.

---

## From API Data to a Chart

Once the standalone example works, the next step is to pull labels and values from your actual API data instead of the hardcoded lists.

Your data is already a list of dicts. For example:

```python
records = [
    {"region": "Africa", "count": 54},
    {"region": "Asia", "count": 48},
    {"region": "Europe", "count": 44},
]
```

Use list comprehensions (from Week 5) to extract the two lists you need:

```python
labels = [r["region"] for r in records]
values = [r["count"] for r in records]
```

Then pass them to `plt.bar()` exactly as before. The rest of the chart code doesn't change.

> **Before you extract:** Make sure your data is already cleaned and processed through your `process_data()` function. Don't do filtering or transformation inside your visualization code — keep those concerns separate.

---

## Testing Your Chart Data

Your chart is only as correct as the numbers that go into it. A bar chart with a wrong count still looks like a good chart, so you cannot check the numbers by looking at the picture.

Split the work into two functions:

1. A function that **prepares the chart data** from your records. It returns the numbers, for example a dict that maps each label to a value. It does not call `matplotlib`.
2. A function that **draws the chart** from that data. It calls `plt.bar()`, adds the labels and title, and saves the PNG.

You test the first function with `pytest`. You check the second one by opening the PNG and looking at it.

For example, this function counts how many countries are in each region:

```python
def count_by_region(records):
    """Return a dict that maps each region to the number of countries in it."""
    counts = {}
    for record in records:
        region = record.get("region", "Unknown")
        counts[region] = counts.get(region, 0) + 1
    return counts
```

The drawing function can then use `list(counts.keys())` as the labels and `list(counts.values())` as the values.

Here are tests for `count_by_region()`, with a few sample records written by hand. Add tests like these to your `test_main.py`, and import your function at the top of the file:

```python
sample_records = [
    {"name": "Kenya", "region": "Africa"},
    {"name": "Japan", "region": "Asia"},
    {"name": "Nigeria", "region": "Africa"},
    {"name": "Antarctica"},
]


def test_counts_each_region():
    counts = count_by_region(sample_records)
    assert counts["Africa"] == 2
    assert counts["Asia"] == 1


def test_missing_region():
    counts = count_by_region(sample_records)
    assert counts["Unknown"] == 1


def test_no_records():
    assert count_by_region([]) == {}
```

Choose sample records so that you can work out the right answer by hand. Two African countries are easy to count, so you know that `counts["Africa"]` must be `2`. Include a record that is missing a field, and test what happens with an empty list. If your function sorts or keeps only the top 10, use more records than that in one test, and check that the order and the count are correct.

---

## Making It Readable

A chart without labels is just a picture and can be confusing to your audience. Before submitting, check:

- Does the x-axis label describe what the categories represent?
- Does the y-axis label include units if relevant (e.g., "Population (millions)")?
- Does the title state the question the chart answers (e.g., "Top 10 Countries by Population")?
- If your category labels are long and overlapping, add this line after `plt.bar()`:
  ```python
  plt.xticks(rotation=45, ha="right")
  ```

---

## Writing Your Explanation

Your submission requires a brief written explanation of what your visualization shows and why you chose it. Add it to your `README.md` under a `## Visualization` heading.

It should be 3–5 sentences that answer:

1. What question does this chart answer?
2. What does the data show? What's the main takeaway a reader should leave with?
3. Why did you choose this chart type for this data?
