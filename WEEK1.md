# Week 1 — Programming, Mathematics and Scientific Python

**Starting level:** absolute beginner. No Python, data science, or ML knowledge is assumed.

**Goal:** by the end of this week, you should be able to write small Python programs, use Jupyter notebooks, manipulate arrays and tables, make useful plots, and understand the mathematical vocabulary that appears repeatedly in ML.

**Time expectation:** around 3–4 hours/day. If you are new to programming, spend more time coding and do not rush the maths.

> **How to study:** Read/watch a small section, close the tutorial, reproduce the idea without looking, then solve the exercise. Do not copy-paste a notebook and call it completed.

## Learning resources for this week

| Area | Primary resource | Exact scope |
|---|---|---|
| Python for beginners | [CS50P](https://cs50.harvard.edu/python/) | Functions, variables, conditionals, loops, exceptions, libraries, file I/O, and basic OOP. Use the problem sets selectively. |
| Python reference | [Official Python tutorial](https://docs.python.org/3/tutorial/) | Sections 3–8: informal introduction, control flow, data structures, modules, input/output, errors. Section 9: only the basics of classes/objects. |
| Standard library | [Library reference](https://docs.python.org/3/library/) | `math`, `statistics`, `random`, `collections`, `pathlib`, `csv`, `json`, `datetime`. Learn common use cases, not the entire API. |
| Probability/statistics | [Khan Academy](https://www.khanacademy.org/computing/statistics-probability) | Descriptive statistics, probability, conditional probability, independence, random variables, expectation, variance, distributions, sampling. |
| Linear algebra | [3Blue1Brown playlist](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) | Videos on vectors, linear combinations, span/basis, matrices, matrix multiplication, dot products, eigenvectors/eigenvalues. Focus on intuition. |
| NumPy | [Absolute beginner guide](https://numpy.org/doc/stable/user/absolute_beginners.html) and [Quickstart](https://numpy.org/doc/stable/user/quickstart.html) | Arrays, dimensions, shape, dtype, indexing, slicing, broadcasting, vectorization, reductions, matrix operations. |
| pandas | [Getting-started tutorials](https://pandas.pydata.org/docs/getting_started/intro_tutorials/) | Read data, inspect, select, filter, create columns, summary statistics, missing values, groupby and combining tables. |
| Matplotlib | [Quick start](https://matplotlib.org/stable/users/explain/quick_start.html) | Figure/Axes, line plots, scatter plots, bar charts, histograms, labels, legends and subplots. |

---

## Day 1 — What is programming? Python fundamentals I

### Concepts

- What a program is; source code, interpreter, running a script/notebook.
- Variables and assignment.
- Basic data types: `int`, `float`, `str`, `bool`.
- Arithmetic and comparison operators.
- Printing and taking input.
- Type conversion: `int()`, `float()`, `str()`.
- Comments and readable variable names.

### Resource

Start with the first CS50P lectures/notes on functions, variables, and conditionals: [CS50P](https://cs50.harvard.edu/python/). The official reference is [Python tutorial, Sections 3.1–3.2](https://docs.python.org/3/tutorial/introduction.html).

### Code to understand and reproduce

```python
name = input("What is your name? ")
age_text = input("How old are you? ")
age = int(age_text)

next_year_age = age + 1
print(f"Hello, {name}. Next year you will be {next_year_age}.")

# Basic types
count = 12          # int
price = 19.5        # float
course = "ML"       # str
is_enrolled = True  # bool

print(type(count), type(price), type(course), type(is_enrolled))
```

### Practice

1. Read two numbers and print their sum, difference, product, and quotient. Handle division by zero.
2. Convert a temperature from Celsius to Fahrenheit.
3. Given marks in five subjects, calculate the total and average.
4. Given a number, print whether it is even or odd.

**Checkpoint:** you should understand the difference between `=` and `==`, and why input from `input()` needs conversion before arithmetic.

## Day 2 — Python fundamentals II and standard library

### Concepts

- `if`, `elif`, `else`.
- `for` and `while` loops; `range()`; `break` and `continue`.
- Functions, parameters, return values, local variables.
- Lists, tuples, dictionaries, and sets.
- Indexing, slicing, list comprehensions.
- Importing modules.
- Reading and writing simple files.

### Resources

- [Python control flow](https://docs.python.org/3/tutorial/controlflow.html)
- [Python data structures](https://docs.python.org/3/tutorial/datastructures.html)
- [Python modules](https://docs.python.org/3/tutorial/modules.html)
- [Standard library](https://docs.python.org/3/library/)

### Standard-library modules to know

| Module | Why it is useful | Example to try |
|---|---|---|
| `math` | Mathematical functions | `math.sqrt(25)`, `math.log(10)` |
| `statistics` | Basic statistics | `statistics.mean([2, 4, 6])`, `statistics.median(...)` |
| `random` | Random sampling/simulation | `random.randint(1, 6)`, `random.choice(items)` |
| `collections` | Useful containers | `Counter(words)`, `defaultdict(list)` |
| `pathlib` | File paths | `Path("data.csv").exists()` |
| `csv` | Reading/writing CSV files | `csv.DictReader(file)` |
| `json` | Reading/writing JSON | `json.load(file)`, `json.dump(obj, file)` |
| `datetime` | Dates and times | `datetime.now()` |

Do not memorize all functions. Learn how to import a module, read its documentation, and use a few common functions.

### Code to understand and reproduce

```python
# A function

def mean(values):
    if len(values) == 0:
        raise ValueError("values must not be empty")
    return sum(values) / len(values)

marks = [78, 91, 84, 69, 88]
print("Average:", mean(marks))

# Dictionary + loop
scores = {"Asha": 91, "Ravi": 84, "Mina": 88}
for student, score in scores.items():
    print(student, score)

# List comprehension: make a new list from an existing one
squared = [x**2 for x in range(1, 6)]
print(squared)

# Standard library
from collections import Counter
words = ["cat", "dog", "cat", "bird", "dog", "cat"]
print(Counter(words))
```

### Practice

1. Write a function that returns the largest value in a list. Do not use `max()` for the first attempt.
2. Count the frequency of each character in a string using a dictionary.
3. Write a function that checks whether a number is prime.
4. Simulate 1,000 dice rolls using `random` and estimate the fraction of sixes.
5. Read a small CSV file using the `csv` module (or use pandas later in the week).

**Checkpoint:** you should be able to break a problem into a function, use a loop, and store related information in a list or dictionary.

## Day 3 — Mathematical foundations I: descriptive statistics and probability

The goal is working intuition, not a full university probability course.

### A. Descriptive statistics

Learn:

- Population vs sample.
- Mean, median, mode.
- Minimum, maximum, range, quartiles and percentiles.
- Variance and standard deviation: what spread means.
- Histograms and distributions; skewness at an intuitive level.
- Correlation: direction and strength of linear association. Correlation does **not** establish causation.

Useful formulas:

For observations \(x_1,\ldots,x_n\), the sample mean is

\[
\bar{x}=\frac{1}{n}\sum_{i=1}^{n}x_i.
\]

The population variance is

\[
\sigma^2=\frac{1}{N}\sum_{i=1}^{N}(x_i-\mu)^2,
\]

and the sample variance uses \(n-1\) in the denominator. Standard deviation is the square root of variance.

### B. Probability

Learn:

- Outcomes, events, sample spaces.
- Probability rules and complements.
- Conditional probability: \(P(A\mid B)=P(A\cap B)/P(B)\), when \(P(B)>0\).
- Independence: \(P(A\cap B)=P(A)P(B)\) when A and B are independent.
- Bayes' theorem (understand what it says; detailed applications can come later).
- Random variables, probability distributions, expectation and variance.
- Bernoulli, binomial and normal distributions at an introductory level.

### Resource sequence

Use the [Khan Academy Statistics and Probability course](https://www.khanacademy.org/computing/statistics-probability). Prioritize units on summarizing data, modeling distributions, probability, random variables, and sampling distributions. Confidence intervals and hypothesis tests are useful introductory exposure, but do not spend the entire week on inference.

### Small simulation

```python
import random

random.seed(7)
trials = 10_000
sixes = 0

for _ in range(trials):
    if random.randint(1, 6) == 6:
        sixes += 1

print("Estimated P(rolling a six):", sixes / trials)
print("Theoretical probability:", 1 / 6)
```

### Practice

1. For `[2, 3, 3, 5, 7, 10]`, calculate mean, median, range, and standard deviation using Python's `statistics` module.
2. Flip a fair coin 1,000 times in code. Compare the observed proportion of heads with 0.5.
3. Explain in your own words the difference between independent and mutually exclusive events.
4. A test is positive. Why is the probability that a person has the condition not necessarily equal to the test's accuracy? Use Bayes' theorem conceptually.

## Day 4 — Mathematical foundations II: linear algebra for ML

### What to learn

- Scalars, vectors, matrices and tensors (a tensor is a general multidimensional array).
- Vector addition and scalar multiplication.
- Dot product and its geometric intuition.
- Vector length/norm and distance.
- Matrix dimensions and matrix multiplication.
- Transpose and identity matrix.
- Linear combinations, span and basis (intuition).
- Linear transformations and why matrices represent them.
- Eigenvectors/eigenvalues: only a first intuition; no need for lengthy calculations now.

### Why ML needs this

A dataset is often represented as a matrix: rows are examples and columns are features. A linear model combines features using weights. Neural networks repeatedly apply matrix operations to batches of examples.

### Resources

Watch the relevant early chapters of [3Blue1Brown's Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab): vectors, linear combinations, span/basis, linear transformations, matrix multiplication, and dot products. Watch eigenvectors/eigenvalues for intuition if time permits.

### Code preview (NumPy arrives tomorrow)

```python
# Python lists can represent vectors, but they do not behave like mathematical vectors.
a = [1, 2, 3]
b = [4, 5, 6]

# This concatenates lists; it does not add coordinates.
print(a + b)  # [1, 2, 3, 4, 5, 6]

# NumPy will provide mathematical array operations.
```

### Practice

1. Compute the dot product of `[1, 2, 3]` and `[4, 5, 6]` by hand.
2. If a data matrix has 100 rows and 5 columns, what do those dimensions usually represent?
3. Determine whether a matrix multiplication is dimensionally valid before calculating it: `(m × n)(n × p)`.
4. Explain what a matrix does to a vector using the idea of a transformation.

## Day 5 — NumPy: arrays and numerical computing

### Why NumPy?

Python lists are flexible general-purpose containers. ML frequently requires fast operations on large numerical arrays. NumPy provides multidimensional arrays and vectorized numerical operations.

### Learn

- Importing NumPy; creating arrays with `np.array`, `np.zeros`, `np.ones`, `np.arange`, `np.linspace`.
- `shape`, `ndim`, `size`, `dtype`.
- Indexing, slicing and boolean masks.
- Elementwise operations and broadcasting.
- Aggregations: `sum`, `mean`, `std`, `min`, `max`, and the `axis` argument.
- Reshaping, transpose, concatenation and stacking.
- Dot products and matrix multiplication: `@` / `np.matmul`.
- Random number generation with `np.random.default_rng`.

### Resource

Complete the examples in [NumPy absolute basics](https://numpy.org/doc/stable/user/absolute_beginners.html), then read the [NumPy quickstart](https://numpy.org/doc/stable/user/quickstart.html). Pay particular attention to `shape`, `axis`, indexing, broadcasting and vectorization.

### Code snippets

```python
import numpy as np

# Create arrays
x = np.array([1, 2, 3, 4])
print(x.shape, x.ndim, x.dtype)

# Elementwise operations
print(x * 2)
print(x ** 2)

# 2D array: rows and columns
A = np.array([[1, 2, 3],
              [4, 5, 6]])
print(A.shape)       # (2, 3)
print(A[0, :])       # first row
print(A[:, 1])       # second column

# Axis: axis=0 reduces rows; axis=1 reduces columns
print(A.mean(axis=0))
print(A.mean(axis=1))

# Boolean filtering
print(x[x > 2])

# Matrix multiplication
B = np.array([[1, 0],
              [0, 1],
              [1, 1]])
print(A @ B)

# Broadcasting
print(A + np.array([10, 20, 30]))
```

### Practice

1. Create a 5×5 matrix containing numbers 1 through 25.
2. Extract its middle row and middle column.
3. Compute row-wise and column-wise means. Explain the difference between `axis=0` and `axis=1`.
4. Normalize each column of a matrix using its mean and standard deviation. Handle a zero standard deviation safely.
5. Generate 1,000 random numbers from a normal distribution and calculate their mean and standard deviation.
6. Given a matrix `X` of shape `(100, 4)` and weights `w` of shape `(4,)`, compute predictions `X @ w` and verify the output shape.

## Day 6 — pandas: working with datasets

### Why pandas?

NumPy is excellent for numerical arrays. Real datasets also contain column names, missing values, categories, dates, and mixed data types. pandas provides `Series` and `DataFrame` structures for working with tabular data.

### Learn

- `Series` and `DataFrame`.
- Reading CSV files with `pd.read_csv`.
- Inspecting data: `head`, `tail`, `shape`, `info`, `describe`, `dtypes`.
- Selecting columns and rows: `[]`, `.loc`, `.iloc`.
- Filtering rows with conditions.
- Missing values: `isna`, `dropna`, `fillna`.
- Duplicates: `duplicated`, `drop_duplicates`.
- Creating/transforming columns.
- Sorting, `value_counts`, `groupby` and aggregation.
- Combining data: `merge` and `concat` (introductory).

### Resource

Follow the [official pandas getting-started tutorials](https://pandas.pydata.org/docs/getting_started/intro_tutorials/). Complete the tutorials on reading/writing, selecting subsets, creating columns, summary statistics, and combining tables. Learn `groupby` carefully; it is used constantly in data analysis.

### Code snippets

```python
import pandas as pd

# Create a DataFrame
students = pd.DataFrame({
    "name": ["Asha", "Ravi", "Mina", "John"],
    "department": ["EE", "CS", "EE", "ME"],
    "marks": [91, 78, 88, None],
})

print(students.head())
print(students.shape)
print(students.info())
print(students.describe())

# Select and filter
print(students["name"])
print(students.loc[students["marks"] >= 85])

# Missing values
print(students.isna().sum())
students["marks"] = students["marks"].fillna(students["marks"].median())

# Derived column
students["passed"] = students["marks"] >= 40

# Group-wise summary
print(students.groupby("department")["marks"].mean())

# Read a CSV file
# df = pd.read_csv("data/my_dataset.csv")
```

### Practice

1. Download a small public CSV dataset (for example, the [Palmer Penguins dataset](https://allisonhorst.github.io/palmerpenguins/), or a dataset supplied by the mentor).
2. Load it with `pd.read_csv` and inspect its shape, columns, data types and summary statistics.
3. Count missing values in every column.
4. Find the mean/median of a numerical column and the frequency of each category in a categorical column.
5. Filter rows using two conditions.
6. Group by a categorical column and calculate the mean of a numerical column.
7. Write 3 observations about the dataset. Do not make causal claims from simple correlations.

## Day 7 — Matplotlib and mini data-analysis task

### Learn

- Difference between a figure and an axes.
- Line plots for trends.
- Scatter plots for relationships between numerical variables.
- Bar charts for category comparisons.
- Histograms for distributions.
- Axis labels, titles, legends, grid and figure size.
- Subplots and saving figures.
- Choose a plot that matches the question; avoid decorative charts that obscure the data.

### Resource

Follow the [Matplotlib quick start](https://matplotlib.org/stable/users/explain/quick_start.html). Then use the [tutorial index](https://matplotlib.org/stable/tutorials/index.html) for examples of plot types and subplots.

### Code snippets

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(0, 2 * np.pi, 200)
y = np.sin(x)

fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(x, y, label="sin(x)")
ax.set_xlabel("x (radians)")
ax.set_ylabel("sin(x)")
ax.set_title("A simple line plot")
ax.legend()
ax.grid(True)
plt.show()
```

```python
# Histogram and scatter plot from a pandas DataFrame
# Replace `df` and column names with those in your dataset.

fig, axes = plt.subplots(1, 2, figsize=(11, 4))

axes[0].hist(df["numeric_column"].dropna(), bins=20)
axes[0].set_title("Distribution")
axes[0].set_xlabel("Value")

axes[1].scatter(df["feature_x"], df["feature_y"], alpha=0.7)
axes[1].set_title("Feature relationship")
axes[1].set_xlabel("Feature X")
axes[1].set_ylabel("Feature Y")

plt.tight_layout()
plt.show()
```

### Week 1 mini-project: exploratory data analysis (EDA)

This is a **practice milestone**, not the final capstone. Choose a dataset you can explain; if it is suitable for a prediction or clustering question, you may propose reusing it for the capstone in Week 2. The final project requirements and submission rubric are in the main [README.md](README.md).

Use a public, beginner-friendly tabular dataset such as Palmer Penguins, Iris, or a dataset provided by the mentor. Do not use a dataset whose meaning you cannot explain.

Your notebook must contain:

1. **Introduction:** dataset source, what one row represents, and what the columns mean.
2. **Loading:** load the CSV into pandas.
3. **Inspection:** shape, data types, first rows, summary statistics.
4. **Data quality:** missing values and duplicates; explain any cleaning decisions.
5. **Numerical analysis:** mean, median, standard deviation, and at least one distribution plot.
6. **Categorical analysis:** counts/frequencies and a bar chart.
7. **Relationships:** at least one scatter plot or grouped comparison.
8. **Findings:** write 4–6 observations in Markdown cells. Distinguish observation from explanation/causation.
9. **Conclusion:** list two questions you would investigate with ML later.

**Submission:** `week1_eda.ipynb` plus a short `README.md` describing the dataset, key findings, and how to run the notebook.

---

## Week 1 final checklist

You are ready for Week 2 when you can do most of the following without following a line-by-line tutorial:

- [ ] Write functions, conditionals, loops, and use lists/dictionaries.
- [ ] Import modules and read a simple file.
- [ ] Explain mean, median, variance, standard deviation, probability, conditional probability, and independence.
- [ ] Explain what a vector, matrix, dot product, and matrix multiplication represent.
- [ ] Create and manipulate NumPy arrays; understand shape, slicing, broadcasting, and `axis`.
- [ ] Load a CSV with pandas, filter rows, handle missing values, and use `groupby`.
- [ ] Make and label a line plot, histogram, bar chart, and scatter plot.
- [ ] Complete the EDA notebook and explain every code cell you wrote.

## Optional stretch work for the mentor

These are useful for your own depth, but should not block beginners:

- Derive the sample variance and understand why `n - 1` appears in its denominator.
- Explore covariance and correlation mathematically.
- Learn matrix-vector multiplication as a weighted sum of feature columns.
- Implement mean, variance, standardization, and a dot product using plain Python, then compare with NumPy.
- Read about derivatives and the chain rule. You only need the idea that a gradient tells us how a function changes with its parameters; Week 3 will develop this for optimization.
