# Statistical Arbitrage via Cointegration Analysis

An empirical investigation into whether economically related assets exhibit statistically exploitable mean-reverting relationships using correlation analysis, cointegration testing, stationarity diagnostics, and spread-based trading strategies.

---

## Overview

Statistical arbitrage is a quantitative trading approach that seeks to exploit temporary pricing dislocations between related financial assets. One of its most widely studied implementations is **pair trading**, where deviations from an expected long-run relationship are treated as potential trading opportunities.

A common assumption is that highly correlated assets form attractive pair-trading candidates. This project tests that assumption by comparing correlation with more rigorous statistical measures such as cointegration, stationarity, and mean-reversion characteristics.

Using five years of market data spanning equities, commodities, and cryptocurrencies, this study evaluates whether economic similarity alone is sufficient for identifying statistically valid arbitrage opportunities.

---

## Candidate Pairs

| Pair       | Motivation                                |
| ---------- | ----------------------------------------- |
| NVDA – AMD | Competing semiconductor firms             |
| TSLA – BYD | Global electric vehicle manufacturers     |
| GLD – SLV  | Precious metals with common macro drivers |
| BTC – ETH  | Leading cryptocurrencies                  |
| ASML – TSM | Semiconductor supply-chain linkage        |

**Sample Period:** January 2020 – June 2025

---

## Methodology

### Analysis Pipeline

1. Download historical adjusted closing prices using Yahoo Finance.
2. Compute daily log returns and return correlations.
3. Test candidate pairs for cointegration using the Engle-Granger framework.
4. Estimate hedge ratios via Ordinary Least Squares (OLS).
5. Construct stationary spreads.
6. Validate stationarity using the Augmented Dickey-Fuller (ADF) test.
7. Estimate mean-reversion half-life.
8. Generate z-score based trading signals.
9. Backtest a simple spread-trading strategy.
10. Evaluate risk-adjusted performance using Sharpe ratio.

### Statistical Metrics

* **Correlation** — Measures short-term co-movement between asset returns.
* **Cointegration Test** — Evaluates the existence of a stable long-run equilibrium relationship.
* **ADF Test** — Validates spread stationarity.
* **Half-Life** — Estimates the speed of mean reversion.
* **Hurst Exponent** — Measures long-term persistence versus mean reversion.
* **Sharpe Ratio** — Evaluates risk-adjusted strategy performance.

---

## Trading Strategy

A spread is constructed using the estimated hedge ratio between two assets.

Trading signals are generated using the spread z-score:

* **Long Spread:** z-score < -2
* **Short Spread:** z-score > 2
* **Exit:** Mean reversion toward equilibrium

Strategy performance is evaluated using annualized returns and Sharpe ratios.

---

## Results

| Pair     | Correlation | Cointegration p-value | ADF p-value | Half-Life | Sharpe |
| -------- | ----------- | --------------------- | ----------- | --------- | ------ |
| NVDA–AMD | 0.722       | 0.502                 | 0.265       | 113.8     | 0.249  |
| TSLA–BYD | 0.133       | 0.020                 | 0.005       | 29.6      | 1.098  |
| GLD–SLV  | 0.757       | 0.667                 | 0.421       | 148.7     | 1.278  |
| BTC–ETH  | 0.827       | 0.836                 | 0.639       | 569.4     | 0.314  |
| ASML–TSM | 0.701       | 0.517                 | 0.276       | -0.201    |        |

---

## Key Findings

* High correlation does **not** imply cointegration.
* Several highly correlated pairs failed both cointegration and stationarity tests.
* TSLA–BYD was the only pair exhibiting statistically significant evidence of both cointegration and stationarity.
* Faster mean-reverting spreads generally produced stronger risk-adjusted performance.
* Correlation alone proved unreliable as a pair-selection criterion.

### Main Insight

The strongest statistical arbitrage candidate was **not** the most highly correlated pair. Instead, long-run equilibrium relationships identified through cointegration provided substantially stronger evidence of tradable mean-reverting behavior.

---

## Visualizations

The project includes:

* Normalized price comparisons
* Spread dynamics
* Z-score evolution
* Rolling correlations
* Rolling cointegration stability
* Correlation vs Sharpe analysis
* Half-life vs Sharpe analysis

All figures are automatically exported to:

```text
report_assets/pairs_trading_cointegration/
```

---

## Repository Structure

```text
cointegration-arbitrage/
│
├── main.ipynb
├── README.md
├── Cointegration_Analysis.pdf
│
└── report_assets/
    └── pairs_trading_cointegration/
        ├── normalized_prices_*.png
        ├── spread_*.png
        ├── zscore_*.png
        ├── rolling_corr_*.png
        ├── rolling_cointegration_*.png
        ├── correlation_vs_sharpe.png
        ├── half_life_vs_sharpe.png
        ├── final_results.csv
        └── final_results.tex
```

---

## Installation

```bash
pip install numpy pandas matplotlib yfinance statsmodels scikit-learn
```

---

## Usage

Run the notebook:

```bash
jupyter notebook main.ipynb
```

or execute all cells sequentially.

The notebook automatically:

* Downloads data
* Performs statistical analysis
* Generates figures
* Exports results
* Saves report assets

---

## Future Extensions

* Dynamic hedge-ratio estimation
* Transaction cost modelling
* Regime-aware pair selection
* Kalman Filter based spread estimation
* Larger cross-sectional asset universe
* Out-of-sample validation
* Machine learning based signal generation

---

## Author

**Anshuman Mishra**
Indian Institute of Technology Madras

Quantitative Research • Statistical Learning • Financial Data Analysis
