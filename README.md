# Cross-Sectional Portfolio Optimization

**Turning MPT & HRP into signal-driven, monthly-rebalanced strategies — and testing whether
cross-sectional construction overfits less than the static versions**

**Author:** Michael-Nikolas Fotopoulos · **Date:** June 2026

---

## Overview

The companion projects [efficient-frontier-mpt](https://github.com/Michael-Nikolas-FTP/efficient-frontier-mpt)
and [hierarchical-risk-parity](https://github.com/Michael-Nikolas-FTP/hierarchical-risk-parity)
build **static, one-shot** allocations. This project makes them **cross-sectional and dynamic**: the
optimizer's inputs become *relative rankings of stocks against each other* at each date, the
portfolio **rebalances monthly**, and the return view comes from **cross-sectional factor scores**
instead of a noisy historical mean.

Two long-only strategies on the same **213 US equities, 10-year daily data (2016–2026)**:
- **CS-MPT** — each month, the max-Sharpe portfolio using the **composite factor score as expected
  returns** (shrunk covariance, 5% position cap).
- **CS-HRP** — Hierarchical Risk Parity base weights **tilted by the same factor score**.

Benchmarks: **Equal-Weight** (the no-signal cross-section) and a buy-and-hold **S&P 500**.
Validated with the same **10-fold purged cross-validation** as the other two repos.

**Factors** (causal, price-based, cross-sectionally z-scored): 12–1 **momentum**, **low-volatility**,
1-month **reversal**, blended by **IC-IR weighting**.

![Cross-sectional signal](cross_sectional_signal.png)

---

## Key Results

### The headline: cross-sectional construction barely overfits

| Sharpe | In-sample | **Out-of-sample** | gap |
|---|---:|---:|---:|
| **CS-MPT** | 1.00 | **0.87** | small |
| **CS-HRP** | 0.61 | 0.59 | ~none |
| Equal-Weight | 0.68 | 0.68 | — |
| S&P 500 | 0.53 | 0.53 | — |

Compare the **static** Max-Sharpe portfolio from the MPT project, which collapsed **1.57 → 0.58**.
A cross-sectional score is a *relative ranking re-derived from fresh data each month* — not a fixed
expected-return vector fit to the past — so there is far less to overfit. **That is the point of
this repo.**

### Full out-of-sample tear-sheet (10-fold purged CV)

| Avg across 10 OOS folds | **CS-MPT** | **CS-HRP** | Equal-Weight | S&P 500 |
|---|---:|---:|---:|---:|
| Annual return | 26% | 15% | 17% | 15% |
| **Sharpe** | **1.01** | 0.77 | 0.88 | 0.70 |
| Sortino | 1.40 | 1.01 | 1.17 | 0.92 |
| Max drawdown (per fold) | −16% | −12% | −13% | −15% |

**Pooled OOS path:** CS-MPT Sharpe **0.87** (grows ×7.9), CS-HRP 0.59 (×3.2), Equal-Weight 0.68
(×4.0), S&P 500 0.53 (×3.1). Fold-by-fold, the S&P beats CS-MPT in only **3/10** folds, CS-HRP in
4/10, Equal-Weight in 2/10.

![Out-of-sample purged CV](oos_purged_cv.png)

### Read CS-MPT critically (the honest part)
CS-MPT's strong OOS numbers ride a **high-volatility / momentum tilt**: the IC-IR fit *flips* the
low-volatility factor (weight ≈ −0.5) because, in this **survivor** universe, the high-volatility
names were the winners. That tilt pays — but at a **−41% drawdown** (worse than the S&P) and is
**inflated by survivorship**. **CS-HRP** expresses the identical signal far more gently: a
diversified, risk-parity tilt with lower drawdown and a modest, robust edge.

![Growth vs S&P 500](growth_vs_sp500.png)
![Rolling Sharpe](rolling_sharpe.png)

---

## How Cross-Sectionality Enters

| | Static (other repos) | Cross-sectional (here) |
|---|---|---|
| Return view | sample mean μ (overfits) | **cross-sectional factor score** (relative rank) |
| Cadence | one allocation | **monthly rebalance** |
| MPT | max-Sharpe on μ | max-Sharpe on **score** |
| HRP | inverse-variance tree | tree weights **tilted by score** |

Factors are combined by **Information-Coefficient** weighting (IC-IR = mean IC / std IC). In-sample
uses the full-sample IC-IR; the OOS CV **re-fits IC-IR on each training split** and applies it to
the held-out fold (1-rebalance embargo).

---

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook cross_sectional_portfolio_optimization.ipynb
```

Reads a local EODHD SQLite DB if present; otherwise falls back to the **bundled** price panel and
S&P 500 series in `data/`, so it runs end-to-end with no database or network.

---

## Caveats
- **Survivorship bias** is the dominant one — it directly manufactures the high-vol premium CS-MPT
  exploits. A point-in-time, delisting-inclusive universe would shrink these results.
- **Long-only & price-only** — no shorting, only price-based factors. Fundamentals and a long-short
  build are the natural extensions.
- **Costs** — monthly turnover is not modelled; CS-MPT's concentration makes it the most
  cost-sensitive.

---

## Repository Structure
```
cross_sectional_portfolio_optimization.ipynb   # main notebook
cross_sectional_signal.png      # Figure 1 — factor ICs + quintile-sorted returns
risk_performance.png            # Figure 2 — equity / drawdown / VaR / avg weights
growth_vs_sp500.png             # Figure 3 — growth of $1 vs benchmarks
rolling_sharpe.png              # Figure 4 — rolling 1-year Sharpe
oos_purged_cv.png               # Figure 5 — 10-fold purged out-of-sample validation
data/universe_adj_close.csv.gz  # bundled split-adjusted price panel
data/sp500.csv.gz               # bundled S&P 500 benchmark
requirements.txt
```

---

*Project 3 of a series. Companions: [efficient-frontier-mpt](https://github.com/Michael-Nikolas-FTP/efficient-frontier-mpt)
(Markowitz / Monte-Carlo) and [hierarchical-risk-parity](https://github.com/Michael-Nikolas-FTP/hierarchical-risk-parity)
(López de Prado HRP). Together they trace one theme: the most impressive in-sample optimizer is
rarely the most trustworthy out-of-sample.*
