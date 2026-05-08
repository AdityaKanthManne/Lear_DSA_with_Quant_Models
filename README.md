# Learn Python Through Quant Models

This repository is not just a collection of notebooks. It is a long-form learning path that starts with simple market-data tasks and grows into portfolio construction, machine learning, reinforcement learning, and risk engines.

This README turns the repository into a beginner-friendly Python book:

1. You will learn how Python code is written.
2. You will learn how data moves through quant projects.
3. You will learn how to read the notebooks and `.txt` lesson files in this repo.
4. You will learn how to edit the code with confidence.
5. You will see how the project grows from data loading to full portfolio and risk models.

If you read this file carefully, you should be able to:

- open a file in this repo and understand what it is doing
- change parameters and know the effect of the change
- add new features to a strategy
- debug common pandas and NumPy issues
- build your own small model from scratch

## 1. How This Repository Is Organized

The project is structured as `Level-01` through `Level-100`.

- Early levels teach one Python or DSA idea at a time.
- Middle levels combine those ideas into trading and ML pipelines.
- Later levels build full portfolio, risk, and connectedness engines.

Most folders contain:

- a notebook: `Level-XX.ipynb`
- a text export: `Level-XX.txt`
- output files such as `.csv`, `.json`, `.png`, or trained model files

Important files at the root:

- [main.py](/Users/adityakanthmanne/Downloads/Github Projects/Learn_DSA_with_Quant_Models/main.py): a default PyCharm sample file, not the real project entry point
- [README.md](/Users/adityakanthmanne/Downloads/Github Projects/Learn_DSA_with_Quant_Models/README.md): this guide
- [DATA_STRUCTURES_AND_ALGORITHMS.md](/Users/adityakanthmanne/Downloads/Github Projects/Learn_DSA_with_Quant_Models/DATA_STRUCTURES_AND_ALGORITHMS.md): the DSA companion guide

Useful starter references inside the repo:

- [Level-01/Code_Notes.txt](/Users/adityakanthmanne/Downloads/Github Projects/Learn_DSA_with_Quant_Models/Level-01/Code_Notes.txt)
- [Level-01/DSA_Notes.txt](/Users/adityakanthmanne/Downloads/Github Projects/Learn_DSA_with_Quant_Models/Level-01/DSA_Notes.txt)
- [Level-06/Level-6.py](/Users/adityakanthmanne/Downloads/Github Projects/Learn_DSA_with_Quant_Models/Level-06/Level-6.py)

## 2. The Big Learning Journey

Think of the repository as one long pipeline:

`data -> cleaning -> features -> signals -> models -> backtests -> portfolios -> risk`

That same pattern appears again and again. Once you understand this pattern, most quant code becomes much easier to read.

### Stage A: Basic data handling and market logic

- `Level-01`: moving averages, signals, backtests
- `Level-02`: strings and option ticker parsing
- `Level-03`: dictionaries and portfolio weights
- `Level-04`: cleaning time series
- `Level-05`: stack-based option strategy payoffs
- `Level-06`: queue-based real-time analytics

### Stage B: pricing and simulation

- `Level-07` to `Level-14`: implied volatility, Monte Carlo, Greeks, surfaces, local vol, network structure

### Stage C: trading systems and DSA

- `Level-15` to `Level-28`: regimes, dynamic programming, segment trees, tries, heaps, graph algorithms, reinforcement learning, execution logic

### Stage D: meta-labeling and machine learning

- `Level-29` to `Level-55`: triple barrier labels, purged cross-validation, calibration, sizing, leakage control, explainability, drift detection, sparse models, random forests, execution refinements

### Stage E: portfolio construction

- `Level-56` to `Level-74`: regime-aware allocation, risk parity, minimum variance, HRP, Black-Litterman, overlays, correlation-regime switching

### Stage F: risk and systemic analytics

- `Level-75` to `Level-100`: VaR, CVaR, copulas, EVT, CoVaR, MES, SRISK, spillovers, connectedness, rolling risk engines, EVT-based risk budgeting

## 3. Start Here: Loading an Excel File

The repository mostly uses `yfinance`, CSV files, and notebook-generated outputs. But you asked to start with Excel, which is a great choice because Excel is one of the most common real-world starting points.

### The smallest useful Excel example

```python
import pandas as pd

df = pd.read_excel("prices.xlsx")
print(df.head())
```

What each line does:

- `import pandas as pd`
  This loads the `pandas` library and gives it the short name `pd`.
- `pd.read_excel("prices.xlsx")`
  This reads an Excel workbook into a pandas `DataFrame`.
- `df`
  Short for "dataframe". This is the most common variable name for table-shaped data.
- `print(df.head())`
  This prints the first 5 rows so you can inspect the data.

### A more realistic Excel loading pattern

```python
import pandas as pd

df = pd.read_excel(
    "prices.xlsx",
    sheet_name="Sheet1",
    parse_dates=["Date"]
)

df = df.sort_values("Date")
df = df.set_index("Date")

print(df.dtypes)
print(df.head())
```

Why this version is better:

- `sheet_name="Sheet1"` tells pandas which sheet to load.
- `parse_dates=["Date"]` converts the `Date` column into real datetime values.
- `sort_values("Date")` makes sure rows are ordered in time.
- `set_index("Date")` makes dates the row index, which is ideal for time series work.

### If you want only one column

```python
close = df["Close"]
```

What this means:

- `df["Close"]` selects one column from a DataFrame.
- The result is usually a pandas `Series`, which is a one-dimensional labeled array.

### If you want returns

```python
returns = close.pct_change()
```

What it does:

- `pct_change()` computes percentage changes from one row to the next.
- If price goes from `100` to `102`, return is `0.02`, or `2%`.

### If you want a moving average

```python
sma_20 = close.rolling(20).mean()
```

What it does:

- `rolling(20)` creates a 20-row moving window.
- `.mean()` averages the values inside each window.

This directly connects to the logic in [Level-01/Code_Notes.txt](/Users/adityakanthmanne/Downloads/Github Projects/Learn_DSA_with_Quant_Models/Level-01/Code_Notes.txt).

## 4. The Core Python You Need For This Repo

You do not need all of Python at once. You need the subset that appears repeatedly in this repository.

### Variables

```python
ticker = "AAPL"
window = 20
cost_bps = 2
```

Meaning:

- `ticker` stores text
- `window` stores an integer
- `cost_bps` stores a number used in transaction cost calculations

### Lists

```python
symbols = ["SPY", "QQQ", "TLT"]
```

Use a list when:

- order matters
- you want to loop through items
- you may append more items later

### Dictionaries

```python
weights = {"SPY": 0.5, "QQQ": 0.3, "TLT": 0.2}
```

Use a dictionary when:

- you want key-value pairs
- you want to map a ticker to a weight, price, signal, or metadata

This idea is central to `Level-03`.

### Functions

```python
def compute_return(price_today, price_yesterday):
    return (price_today / price_yesterday) - 1
```

What each part means:

- `def` starts a function definition
- `compute_return` is the function name
- values inside `()` are input parameters
- `return` sends a result back to the caller

### Conditionals

```python
if short_sma > long_sma:
    signal = 1
else:
    signal = 0
```

This is the same trading idea described in `Level-01`:

- if fast average is above slow average, go long
- otherwise stay flat

### Loops

```python
for price in prices:
    print(price)
```

Use a `for` loop when you want to process items one at a time.

This appears heavily in:

- event labeling
- streaming analytics
- simulation
- portfolio rebalancing

### Classes

The repo uses classes less often than functions, but [Level-06/Level-6.py](/Users/adityakanthmanne/Downloads/Github Projects/Learn_DSA_with_Quant_Models/Level-06/Level-6.py) is a good example:

```python
class RealTimeAnalytics:
    def __init__(self, window):
        self.window = window
```

What this means:

- `class` creates a custom object blueprint
- `__init__` runs when the object is created
- `self.window = window` stores the input inside the object

You use classes when:

- you want to store state over time
- you want related functions and data together
- you are modeling a reusable system, not just a one-off calculation

## 5. The Libraries Used Again and Again

### `pandas`

Used for:

- tables
- time series
- joins
- rolling calculations
- CSV and Excel loading

Examples from the repo:

- `.pct_change()`
- `.rolling()`
- `.ewm()`
- `.dropna()`
- `.reindex()`
- `.resample()`

### `numpy`

Used for:

- arrays
- fast numeric operations
- linear algebra
- random simulation

Examples:

- `np.mean`
- `np.std`
- `np.log`
- `np.sqrt`
- `np.maximum`
- `np.random`

### `matplotlib`

Used for:

- line charts
- histograms
- equity curves
- payoff diagrams

### `yfinance`

Used for:

- downloading historical price data
- bootstrapping examples when no local market data file exists

### `scikit-learn`

Used for:

- random forests
- logistic regression
- k-means
- validation workflows
- feature importance

## 6. Read Code Like a Pipeline, Not Like a Wall of Text

When you open a lesson file, do not read it top to bottom as one giant block. Split it into sections.

### Section 1: imports

Example:

```python
import numpy as np
import pandas as pd
import yfinance as yf
```

Question to ask:

- which libraries does this script depend on?

### Section 2: config

Example from [Level-01/config.json](/Users/adityakanthmanne/Downloads/Github Projects/Learn_DSA_with_Quant_Models/Level-01/config.json):

```json
{
  "symbols": ["SPY", "BTC-USD"],
  "start": "2015-01-01",
  "short_window": 20,
  "long_window": 50,
  "cost_bps": 2
}
```

Question to ask:

- what are the knobs I can safely change?

### Section 3: data loading

Example:

```python
data = yf.download(ticker, period="1y", interval="1d", auto_adjust=True, progress=False)
```

Question to ask:

- where does the data come from?
- what shape is it in?
- what happens if the download fails?

### Section 4: feature engineering

Example:

```python
df["ret"] = df["Close"].pct_change()
df["sma_20"] = df["Close"].rolling(20).mean()
```

Question to ask:

- what new columns are being created?
- are these features using only past data or future data?

### Section 5: signal or model

Example:

```python
df["signal"] = (df["sma_20"] > df["sma_50"]).astype(int)
```

Question to ask:

- what decision is the model making?
- is this rule-based or learned from data?

### Section 6: backtest or evaluation

Example:

```python
df["strategy_ret"] = df["signal"].shift(1) * df["ret"]
```

This is one of the most important lines in beginner quant code.

Why?

- `shift(1)` means "use yesterday's signal on today's return"
- this avoids look-ahead bias
- without the shift, the backtest cheats

### Section 7: outputs

Example:

```python
df.to_csv("results.csv")
```

Question to ask:

- what is the script saving for later inspection?

## 7. Understanding the First Real Project: Level 1

`Level-01` is the best place to start because it teaches the whole research loop in a small example.

### The model idea

- download prices
- compute short and long moving averages
- generate buy or flat signals
- backtest the signal
- export charts and metrics

### The key trading rule

```python
if SMA_short > SMA_long:
    signal = 1
else:
    signal = 0
```

Interpretation:

- short-term trend stronger than long-term trend means bullish momentum
- `1` means long
- `0` means no position

### Why signals are shifted

```python
strategy_return = signal.shift(1) * return_series
```

Why this line matters:

- you only know the signal after the current bar has closed
- therefore you can trade on the next bar, not the current one

This is one of the first habits every quant developer must learn.

### What you should try changing

- change `short_window` from `20` to `10`
- change `long_window` from `50` to `100`
- increase `cost_bps`
- test one symbol versus many symbols

When you do this, you are not just "editing numbers". You are learning parameter sensitivity.

## 8. A Detailed Walkthrough of Level 6

[Level-06/Level-6.py](/Users/adityakanthmanne/Downloads/Github Projects/Learn_DSA_with_Quant_Models/Level-06/Level-6.py) is one of the best files to study because it shows clean Python structure.

### Imports

```python
import collections
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import yfinance as yf
```

Why each import exists:

- `collections`: gives `deque`, a great structure for rolling windows
- `numpy`: numeric calculations like `std` and `sqrt`
- `pandas`: tabular output
- `matplotlib.pyplot`: plotting
- `yfinance`: market data download

### Class constructor

```python
class RealTimeAnalytics:
    def __init__(self, window):
        self.window = window
        self.prices = collections.deque(maxlen=window)
        self.returns = collections.deque(maxlen=window)
        self.sum_prices = 0.0
        self.sum_returns = 0.0
```

Line by line:

- `self.window = window`
  stores the chosen rolling window size
- `deque(maxlen=window)`
  creates a fixed-size queue
- `self.prices`
  stores recent prices
- `self.returns`
  stores recent returns
- `self.sum_prices`
  stores a running sum so the mean can be computed faster

### Update method

```python
def update(self, price):
    if len(self.prices) == self.window:
        self.sum_prices -= self.prices[0]
    self.prices.append(price)
    self.sum_prices += price
```

What this does:

- if the queue is full, subtract the oldest price from the running sum
- append the new price
- add the new price to the running sum

This is efficient because it avoids recalculating the whole sum every time.

### Return calculation

```python
ret = (self.prices[-1] / self.prices[-2]) - 1
```

Meaning:

- `self.prices[-1]` is the newest price
- `self.prices[-2]` is the previous price
- dividing them gives gross return
- subtracting `1` converts it to percentage return

### Volatility method

```python
return np.std(self.returns, ddof=1) * np.sqrt(252)
```

Meaning:

- `np.std(...)` computes standard deviation
- `ddof=1` uses sample standard deviation
- `np.sqrt(252)` annualizes daily volatility

### Sharpe ratio method

```python
excess = np.array(self.returns) - (risk_free / 252)
mean_ret = np.mean(excess)
vol = np.std(excess, ddof=1)
return np.sqrt(252) * mean_ret / vol if vol != 0 else np.nan
```

Meaning:

- convert the queue to a NumPy array
- subtract daily risk-free rate
- compute mean excess return
- compute volatility of excess return
- divide mean by volatility
- annualize
- guard against division by zero

This is a very common pattern in this repo:

- compute something
- handle an edge case
- return `np.nan` if the calculation is not valid yet

## 9. How the Code Evolves Across the Repository

The same coding patterns appear again and again, but the math becomes more advanced.

### From rule-based logic to model pipelines

Simple early pattern:

```python
signal = (fast_ma > slow_ma).astype(int)
```

Later ML pattern:

```python
model.fit(X_train, y_train)
pred = model.predict_proba(X_test)[:, 1]
```

The structure is still similar:

- build inputs
- run decision logic
- evaluate outputs

### From one asset to many assets

Single asset:

```python
close = df["Close"]
```

Multi-asset:

```python
prices = pd.concat(frames, axis=1)
```

Key learning:

- one-dimensional data is easier
- multi-asset data introduces alignment issues
- indexes and column names matter a lot

### From raw rules to risk-aware systems

Early:

- moving average crossover
- simple return calculation

Late:

- rolling covariance matrices
- shrinkage
- HRP
- VaR/CVaR
- copulas
- EVT
- connectedness

The Python becomes longer, but the software pattern is still:

- load
- clean
- transform
- model
- evaluate
- save

## 10. How To Understand the ML Levels

`Level-29` and beyond introduce more realistic research workflows.

### A typical ML script has these building blocks

1. Load prices
2. Build returns
3. Create events or labels
4. Build features
5. Split train and test periods
6. Fit model
7. Predict probabilities
8. Convert probabilities into positions or bets
9. Backtest
10. Save diagnostics

### Example from Level 29

This level includes:

- event filtering with CUSUM
- triple-barrier labeling
- sample weighting
- purged time-series cross-validation
- probability prediction

That may sound hard, but the Python logic is still readable if you isolate each function.

For example:

```python
def build_features(df):
    c = df["Close"].astype(float)
    v = df["Volume"].astype(float)
```

This is doing a very normal thing:

- extract columns
- convert them to numeric form
- prepare them for derived calculations

Then later:

```python
X = pd.DataFrame({
    "r1": r1,
    "r5": r5,
    "mom20": mom
}, index=df.index)
```

This creates a feature matrix.

Meaning:

- rows are timestamps
- columns are features
- values are the feature values used by the model

### What `fit` and `predict_proba` mean

```python
model.fit(X_tr.values, y_tr.values)
p = model.predict_proba(X_te.values)[:, 1]
```

Meaning:

- `fit` teaches the model from historical examples
- `predict_proba` returns probabilities
- `[:, 1]` selects the probability of the positive class

This is one of the most common scikit-learn patterns you will see.

## 11. How To Understand the Portfolio Levels

Portfolio code becomes easier once you learn a few core ideas.

### Weights

```python
weights = {"SPY": 0.4, "QQQ": 0.2, "TLT": 0.4}
```

This means:

- 40% in SPY
- 20% in QQQ
- 40% in TLT

### Returns matrix

```python
rets = prices.pct_change().dropna()
```

This turns prices into period-by-period returns.

### Portfolio return

```python
port_ret = (rets * weights_vector).sum(axis=1)
```

Meaning:

- multiply each asset return by its weight
- sum across columns
- get one portfolio return series

### Volatility targeting

Later levels use logic like:

```python
leverage = target_vol / realized_vol
```

Meaning:

- if realized volatility is too low, scale up
- if realized volatility is too high, scale down

### Regime switching

Later levels also map model output to weights:

```python
if p_risk_off > 0.7:
    w_spy, w_tlt, w_shy = 0.1, 0.6, 0.3
```

This is just conditional logic applied to portfolio management.

## 12. How To Understand the Risk Levels

The last quarter of the repo focuses on loss measurement and systemic risk.

### Historical VaR

Core idea:

- look at past return losses
- estimate a threshold loss not exceeded most of the time

Python pattern:

```python
loss = -returns
var = np.quantile(loss, 0.95)
```

### CVaR or Expected Shortfall

Core idea:

- not just "what is the cutoff"
- also "what is the average loss beyond the cutoff"

Pattern:

```python
tail = loss[loss >= var]
cvar = tail.mean()
```

### EVT

Later scripts estimate the extreme tail more explicitly:

- choose a threshold
- isolate exceedances
- fit a generalized Pareto-style tail

Even when the math is advanced, the coding pattern is still modular:

- helper function for fitting
- helper function for scoring
- rebalance function
- output writer

## 13. Common Python Patterns You Should Learn From This Repo

### Pattern 1: Safe fallback

Many scripts do this:

```python
if df is None or df.empty:
    return build_synthetic_prices(cfg)
```

Why this is good:

- it prevents the script from crashing when data download fails
- it makes the lesson runnable

### Pattern 2: Clean duplicates

```python
df = df[~df.index.duplicated(keep="last")]
```

Meaning:

- remove duplicate timestamps
- keep the last observation

### Pattern 3: Handle missing values

```python
df = df.dropna()
df = df.ffill()
```

Meaning:

- `dropna()` removes missing rows
- `ffill()` carries last known value forward

### Pattern 4: Shape hardening

Many later levels protect against pandas shape issues.

Example idea:

- if a function expects a one-dimensional series, make sure it gets a series, not a two-column DataFrame

### Pattern 5: Save outputs for debugging

```python
results.to_csv("output.csv")
summary.to_json("summary.json")
```

This is not just for reporting. It is also for debugging and trust.

## 14. How To Modify Code Safely

When you edit a script in this repository, change one category at a time.

### Safe beginner changes

- change a ticker
- change a rolling window
- change train/test split settings
- change transaction cost assumptions
- change a risk threshold
- add or remove one feature column

### Medium-difficulty changes

- add a new asset to a portfolio
- replace equal weights with custom weights
- add a new plot
- add a new export file

### Harder changes

- rewrite the labeling logic
- change the validation method
- replace the model class
- change the optimization or allocation logic

### Best editing workflow

1. Read the imports.
2. Read the config section.
3. Find the data-loading function.
4. Find the feature-building function.
5. Find the model or signal logic.
6. Find the backtest section.
7. Change only one part.
8. Run again and inspect outputs.

## 15. How To Debug Beginner Errors

### Error: `KeyError: 'Close'`

Meaning:

- the expected column name does not exist

What to do:

- print `df.columns`
- check whether data came back as `Close`, `Adj Close`, or a MultiIndex

### Error: `AttributeError` on a pandas object

Meaning:

- you called a method that object does not have

Example:

- you thought you had a DataFrame but really had a Series

### Error: `ValueError: shapes do not align`

Meaning:

- arrays, matrices, or weight vectors have incompatible dimensions

What to check:

- number of columns
- number of weights
- index alignment

### Error: model works but results look unrealistically good

Possible causes:

- look-ahead bias
- missing transaction costs
- leakage in train/test split
- forward-looking labels used incorrectly

## 16. A Practical Reading Order

If you are learning both Python and quant code, use this order:

1. `Level-01`
2. `Level-02`
3. `Level-03`
4. `Level-04`
5. `Level-06`
6. `Level-07` to `Level-10`
7. `Level-15` to `Level-25`
8. `Level-29` to `Level-37`
9. `Level-56` to `Level-66`
10. `Level-75` to `Level-100`

Why I skipped `Level-05` in the top group:

- it is useful, but option payoff stacks are slightly less foundational than data loading, cleaning, and rolling statistics

## 17. A Practical Map of the Levels

This is the fastest way to know where to look for a topic.

| Level Range | Main Theme |
| --- | --- |
| 1-6 | Python basics through quant examples |
| 7-14 | option pricing and volatility modeling |
| 15-28 | DSA and trading systems |
| 29-37 | meta-labeling, calibration, sizing |
| 38-55 | stat arb, microstructure, ML quality controls |
| 56-74 | portfolio construction and overlays |
| 75-100 | risk engines, systemic risk, connectedness |

## 18. What To Learn From Specific Representative Levels

### Good files for Python basics

- [Level-01/Code_Notes.txt](/Users/adityakanthmanne/Downloads/Github Projects/Learn_DSA_with_Quant_Models/Level-01/Code_Notes.txt)
- [Level-06/Level-6.py](/Users/adityakanthmanne/Downloads/Github Projects/Learn_DSA_with_Quant_Models/Level-06/Level-6.py)

### Good files for ML workflow

- [Level-29/Level-29.txt](/Users/adityakanthmanne/Downloads/Github Projects/Learn_DSA_with_Quant_Models/Level-29/Level-29.txt)
- [Level-33/Level-33.txt](/Users/adityakanthmanne/Downloads/Github Projects/Learn_DSA_with_Quant_Models/Level-33/Level-33.txt)
- [Level-50/Level-50.txt](/Users/adityakanthmanne/Downloads/Github Projects/Learn_DSA_with_Quant_Models/Level-50/Level-50.txt)

### Good files for portfolios

- [Level-56/Level-56.txt](/Users/adityakanthmanne/Downloads/Github Projects/Learn_DSA_with_Quant_Models/Level-56/Level-56.txt)
- [Level-58/Level-58.txt](/Users/adityakanthmanne/Downloads/Github Projects/Learn_DSA_with_Quant_Models/Level-58/Level-58.txt)
- [Level-66/Level-66.txt](/Users/adityakanthmanne/Downloads/Github Projects/Learn_DSA_with_Quant_Models/Level-66/Level-66.txt)

### Good files for risk

- [Level-75/Level-75.txt](/Users/adityakanthmanne/Downloads/Github Projects/Learn_DSA_with_Quant_Models/Level-75/Level-75.txt)
- [Level-84/Level-84.txt](/Users/adityakanthmanne/Downloads/Github Projects/Learn_DSA_with_Quant_Models/Level-84/Level-84.txt)
- [Level-100/Level-100.txt](/Users/adityakanthmanne/Downloads/Github Projects/Learn_DSA_with_Quant_Models/Level-100/Level-100.txt)

## 19. If You Want To Build Your Own Model

Use this template.

```python
import pandas as pd
import numpy as np

def load_data(path):
    df = pd.read_excel(path, parse_dates=["Date"])
    df = df.sort_values("Date").set_index("Date")
    return df

def build_features(df):
    out = df.copy()
    out["ret_1"] = out["Close"].pct_change()
    out["sma_10"] = out["Close"].rolling(10).mean()
    out["sma_20"] = out["Close"].rolling(20).mean()
    return out

def build_signal(df):
    out = df.copy()
    out["signal"] = (out["sma_10"] > out["sma_20"]).astype(int)
    return out

def backtest(df):
    out = df.copy()
    out["strategy_ret"] = out["signal"].shift(1) * out["ret_1"]
    out["equity"] = (1 + out["strategy_ret"].fillna(0)).cumprod()
    return out
```

This tiny template already matches the structure of many files in this repo.

## 20. Your Next Step As A Learner

Do this in order:

1. Read `Level-01`.
2. Load a small Excel file with `Date` and `Close`.
3. Recreate the Level-01 moving-average idea using your Excel file instead of `yfinance`.
4. Open `Level-06/Level-6.py` and explain each method in your own words.
5. Read `Level-29` and identify the sections: data, labels, features, model, validation, outputs.
6. Read `Level-56` and identify how model probabilities become weights.
7. Read `Level-75` and identify how losses become VaR/CVaR.

If you can do those seven things, you are no longer just reading code. You are starting to think like a developer.

## 21. Final Mental Model

Every serious script in this repository is doing some version of this:

```python
raw_data -> cleaned_data -> engineered_features -> decision_rule_or_model -> evaluation -> saved_outputs
```

If a file looks hard, do not panic. Ask:

1. What is the input?
2. What is the cleaned version?
3. What features are created?
4. What rule or model makes the decision?
5. How is performance measured?
6. What files are saved?

That six-question checklist will help you read almost everything in this repository.

## 22. Companion Guide

For the data structures and algorithms side of the project, read:

- [DATA_STRUCTURES_AND_ALGORITHMS.md](/Users/adityakanthmanne/Downloads/Github Projects/Learn_DSA_with_Quant_Models/DATA_STRUCTURES_AND_ALGORITHMS.md)

That file explains why the repository uses ideas like sliding windows, queues, binary search, heaps, graphs, dynamic programming, and more.
