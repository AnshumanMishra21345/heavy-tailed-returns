# Statistical Arbitrage through Cointegration-Based Pair Trading

An empirical investigation into whether highly correlated assets necessarily form profitable statistical arbitrage opportunities. This project evaluates multiple economically related asset pairs using correlation analysis, cointegration testing, stationarity diagnostics, mean-reversion analysis, and spread-based trading strategies.

---

## Overview

Pair trading is one of the most widely studied statistical arbitrage strategies. The core idea is that economically related assets should maintain a stable long-run relationship, causing temporary deviations to eventually revert toward equilibrium.

A common misconception is that highly correlated assets automatically constitute attractive pair-trading candidates. This project demonstrates that correlation alone can be misleading and that cointegration provides a more reliable framework for identifying statistically valid mean-reverting relationships.

Using market data spanning equities, commodities, and cryptocurrencies, this study evaluates whether economically intuitive pairs exhibit statistically exploitable mean reversion.

---

## Research Questions

1. Does high return correlation imply cointegration?
2. Which candidate pair exhibits the strongest mean-reverting behavior?
3. Does faster mean reversion translate into superior trading performance?
4. Is correlation an effective pair-selection criterion for statistical arbitrage?

---

## Candidate Pairs

| Pair       | Motivation                                        |
| ---------- | ------------------------------------------------- |
| NVDA – AMD | Competing semiconductor firms                     |
| TSLA – BYD | Global electric vehicle manufacturers             |
| GLD – SLV  | Precious metals with common macroeconomic drivers |
| BTC – ETH  | Dominant cryptocurrencies                         |
| ASML – TSM | Semiconductor supply-chain linkage                |

Sample Period: **January 2020 – June 2025**

---

## Methodology

The analysis pipeline consists of:

1. Return correlation analysis
2. Engle-Granger cointegration testing
3. Augmented Dickey-Fuller (ADF) stationarity testing
4. Hedge ratio estimation using OLS
5. Spread construction
6. Mean-reversion half-life estimation
7. Z-score based signal generation
8. Strategy backtesting and performance evaluation

### Correlation

Daily log returns are computed as:

[
r_t = \ln\left(\frac{P_t}{P_{t-1}}\right)
]

Correlation measures short-term co-movement between assets.

### Cointegration

Cointegration is evaluated using the Engle-Granger framework.

The hedge ratio is estimated via:

[
y_t = \alpha + \beta x_t + \varepsilon_t
]

and the spread is constructed as:

[
S_t = y_t - \beta x_t
]

### Stationarity

Spread stationarity is validated using the Augmented Dickey-Fuller (ADF) test.

### Mean-Reversion Half-Life

The speed of reversion is estimated through:

[
\Delta S_t = \alpha + \theta S_{t-1} + \varepsilon_t
]

with half-life:

[
HL = \frac{-\ln(2)}{\theta}
]

### Trading Strategy

Signals are generated using spread z-scores:

* Long spread when ( z < -2 )
* Short spread when ( z > 2 )

Performance is evaluated using annualized returns and Sharpe ratios.

---

## Key Results

| Pair     | Correlation | Cointegration p-value | ADF p-value | Half-Life | Sharpe |
| -------- | ----------- | --------------------- | ----------- | --------- | ------ |
| NVDA–AMD | 0.722       | 0.502                 | 0.265       | 113.8     | 0.249  |
| TSLA–BYD | 0.133       | 0.020                 | 0.005       | 29.6      | 1.098  |
| GLD–SLV  | 0.757       | 0.667                 | 0.421       | 148.7     | 1.278  |
| BTC–ETH  | 0.827       | 0.836                 | 0.639       | 569.4     | 0.314  |
| ASML–TSM | 0.701       | 0.517                 | 0.276       | 124.3     | -0.201 |

---

## Main Findings

* High correlation does **not** imply cointegration.
* TSLA–BYD was the only pair exhibiting statistically significant evidence of both cointegration and stationarity.
* Faster mean-reverting spreads generally produced stronger risk-adjusted performance.
* Correlation alone proved unreliable as a pair-selection criterion.

### Core Insight

The strongest statistical arbitrage candidate was **not** the most highly correlated pair. Instead, long-run equilibrium relationships identified through cointegration provided substantially stronger evidence of tradable mean-reverting behavior.

---

## Repository Structure

```text
pairs_trading_cointegration/
│
├── report_assets/
│   └── pairs_trading_cointegration/
│       ├── normalized_prices_*.png
│       ├── spread_*.png
│       ├── rolling_corr_*.png
│       ├── rolling_cointegration_*.png
│       ├── correlation_vs_sharpe.png
│       ├── half_life_vs_sharpe.png
│       └── final_results.csv
│
├── pairs_trading_cointegration.ipynb
├── report.pdf
└── README.md
```

---

## Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Statsmodels
* yFinance

---

## Future Extensions

* Dynamic hedge-ratio estimation
* Transaction cost modelling
* Regime-aware signal generation
* Larger cross-sectional asset universe
* Out-of-sample validation
* Kalman filter based pair trading
* Machine learning driven spread forecasting

---

## Author

**Anshuman Mishra**
Indian Institute of Technology Madras

Quantitative Research | Statistical Learning | Financial Data Analysis
