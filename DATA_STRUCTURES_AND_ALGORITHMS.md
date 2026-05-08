# Data Structures And Algorithms Guide

This repository teaches quant models through DSA ideas. That is powerful because a lot of quant code is really:

- data structures for storing market information
- algorithms for transforming that information efficiently

This guide explains the main DSA ideas in plain English and maps them to the levels in the repo.

## 1. Why DSA Matters In Quant Code

Quant code is not only about finance formulas. It is also about:

- storing data efficiently
- updating calculations without recomputing everything
- searching large spaces
- managing graphs, trees, and matrices
- simulating many scenarios quickly

If you understand the DSA side, you will understand why the code is written in a particular way.

## 2. The Main DSA Progression In This Repo

| Level | DSA Idea | Quant Use |
| --- | --- | --- |
| 1 | Sliding window | moving averages |
| 2 | Strings and parsing | option ticker decoding |
| 3 | Hashmaps | portfolio weights |
| 4 | Linked-list style traversal | time-series cleaning |
| 5 | Stack | option payoff evaluation |
| 6 | Queue / deque | real-time analytics |
| 7 | Binary search | implied volatility solving |
| 8 | Random simulation | Monte Carlo pricing |
| 9 | pathwise estimation | Greeks and hedging |
| 10-14 | matrix and grid logic | surfaces and networks |
| 15 | clustering and union-find style grouping | regimes |
| 16 and 26 | dynamic programming | trade scheduling |
| 17 | segment tree | fast range queries |
| 18 | trie | ticker autocomplete |
| 19 | bitmasks | option combinations |
| 20 | greedy | execution scheduling |
| 21 | sliding windows | rolling metrics |
| 22 | prefix sums | cumulative returns and drawdowns |
| 23 | heap | top movers |
| 24-25 | graphs | market network structure |
| 27-28 | RL state/action loops | trading agents |
| 29+ | event pipelines and leakage-safe splits | ML research |
| 56+ | matrix allocation and covariance logic | portfolios |
| 75+ | tail estimation and dependency structures | risk |

## 3. The Early Levels In Plain English

### Level 1: Sliding window

Idea:

- keep a fixed-size recent block of values
- compute rolling statistics on that block

Tiny example:

```python
prices = [10, 11, 12, 13]
window = 3
```

The rolling averages are:

- `[10, 11, 12] -> 11`
- `[11, 12, 13] -> 12`

Why it matters:

- moving averages
- rolling volatility
- ATR
- rolling correlations

### Level 2: Strings

Idea:

- finance encodes information inside text
- you need slicing, splitting, and regex to decode it

Example:

`AAPL240621C125`

Possible meaning:

- underlying: AAPL
- expiry: 2024-06-21
- option type: call
- strike: 125

### Level 3: Hashmaps

Idea:

- use keys for fast lookup

Example:

```python
weights = {"AAPL": 0.2, "MSFT": 0.3}
```

This lets you quickly answer:

- what is the target weight for AAPL?
- how much capital should go there?

### Level 4: Linked-list style traversal

You do not need to literally build linked lists often in pandas-heavy code. The important mental model is:

- move one record at a time
- compare each point with the next point
- clean anomalies along the way

That is useful for:

- removing duplicates
- handling missing timestamps
- fixing outliers

### Level 5: Stack

Idea:

- last in, first out

Typical use:

- expression evaluation

Quant use:

- evaluating option payoff combinations

### Level 6: Queue

Idea:

- first in, first out
- perfect for streaming windows

Quant use:

- rolling mean
- rolling volatility
- rolling Sharpe

Why `deque` is so useful:

- appending is fast
- dropping the oldest item is fast

### Level 7: Binary search

Idea:

- if the answer lies in a sorted or monotonic space, repeatedly cut the interval in half

Quant use:

- solving implied volatility from option price

Why it works:

- as volatility goes up, Black-Scholes call price usually goes up
- so the function is monotonic in the relevant region

## 4. Mid-Level DSA Ideas

### Monte Carlo simulation

Core idea:

- simulate many random paths
- average the outcomes

Quant use:

- option pricing
- VaR estimation
- stress testing

### Dynamic programming

Core idea:

- break a large optimization problem into smaller overlapping subproblems

Quant use:

- trade scheduling
- cooldown-constrained trading logic

### Segment tree

Core idea:

- preprocess an array so range queries are fast

Quant use:

- intraday high/low queries
- repeated min/max lookups over windows

### Trie

Core idea:

- tree for prefix searching

Quant use:

- ticker autocomplete
- symbol search

### Bitmasking

Core idea:

- use bits to represent whether each component is present

Quant use:

- enumerating option leg combinations

### Greedy algorithms

Core idea:

- choose the locally best action at each step

Quant use:

- simple execution schedulers
- fill allocation

### Prefix sums

Core idea:

- precompute cumulative sums so later range calculations are cheap

Quant use:

- cumulative returns
- drawdowns
- contribution tracking

### Heaps

Core idea:

- keep access to smallest or largest element efficiently

Quant use:

- top-N movers
- ranking candidates

### Graphs

Core idea:

- nodes connected by edges

Quant use:

- correlation networks
- connectedness
- spillover structure
- influence ranking

## 5. ML And Research Workflow As Algorithms

The later levels are not only "machine learning". They are also algorithm design.

### Event filtering

Example:

- CUSUM selects meaningful event times

Why it is algorithmic:

- you do not label every timestamp
- you choose timestamps based on state changes

### Triple-barrier labeling

Idea:

- upper profit barrier
- lower stop barrier
- vertical time barrier

This is an algorithm for turning future paths into labels.

### Purged time-series cross-validation

Idea:

- ordinary random cross-validation leaks future information in time-series data
- purging and embargo reduce overlap contamination

This is a data-splitting algorithm.

### Calibration and bet sizing

Idea:

- raw model outputs are not always reliable probabilities
- calibration improves probability interpretation
- position size can then depend on confidence

## 6. Portfolio Construction As DSA

At first, portfolio code looks like finance only. But it is full of DSA and algorithmic thinking.

### Covariance matrices

Used for:

- minimum variance
- risk parity
- HRP
- Black-Litterman

This is matrix programming.

### Clustering

Used for:

- regime detection
- HRP tree building
- grouping correlated assets

### Rebalancing logic

Used for:

- state transitions over time
- turnover control
- cost-aware allocation updates

## 7. Risk Engines As Algorithms

### Rolling historical risk

Algorithm:

1. choose a rolling window
2. collect recent losses
3. compute quantile
4. compute average beyond quantile

### Bootstrap and copula engines

Algorithm:

1. estimate distribution structure
2. sample scenarios
3. compute portfolio outcomes
4. summarize tail metrics

### EVT

Algorithm:

1. convert returns to losses
2. choose a tail threshold
3. isolate exceedances
4. fit tail parameters
5. estimate extreme loss measures

### Connectedness and spillovers

Algorithm:

1. fit a dynamic system
2. decompose forecast error variance
3. interpret directional influence

## 8. What To Practice If You Want To Master The Repo

### Practice 1: Rebuild rolling mean without pandas

Goal:

- understand sliding windows deeply

### Practice 2: Parse ten option ticker strings manually

Goal:

- become comfortable with strings and regex

### Practice 3: Build a tiny portfolio dictionary

Goal:

- understand mappings and weights

### Practice 4: Compute VaR from a Python list of losses

Goal:

- understand quantiles and tail averaging

### Practice 5: Draw the pipeline of one advanced script

Suggested choices:

- `Level-29`
- `Level-56`
- `Level-75`
- `Level-100`

For each file, answer:

1. what is the data input?
2. what is the DSA idea?
3. what is the financial output?

## 9. Final DSA Mental Model

In this repository:

- rolling indicators are sliding windows
- live analytics are queues
- strategy combinations are stacks
- volatility solving is binary search
- scheduling is dynamic programming
- ranking is heaps
- clustering and spillovers are graphs
- risk engines are tail algorithms on time-series arrays

If you keep that mapping in mind, the code stops looking random. It becomes a set of repeatable patterns.
