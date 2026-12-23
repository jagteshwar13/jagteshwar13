### Jagteshwar Singh — Quantitative Finance & Financial Engineering

**Focus Areas:** Derivatives Pricing & Tail-Risk Modeling · Systematic Futures & Statistical Arbitrage · Convex Portfolio Optimization · Stochastic Simulation

- **Prospective MS-QCF Candidate** | Quantitative Research & Algorithmic Trading (`EPAT`)
- **Core Stack:** `Python` (`NumPy`, `SciPy`, `pandas`, `statsmodels`, `CVXPY`, `scikit-learn`), `Excel/VBA`, `Git`
- **Connect:** [LinkedIn](https://linkedin.com) · [Email](mailto:jagteshwarsingh30@gmail.com)

---

### Featured Quantitative Repositories

| Repository | Quantitative Focus | Key Results |
| :--- | :--- | :--- |
| **[`monte-carlo-var-cvar-engine`](https://github.com)** | Tail-Risk & Stochastic Simulation (`VaR` / `CVaR`) | Benchmarked Historical, Gaussian, MLE Student-t, and 1,000-path GBM Monte Carlo on AAPL (2018–2024); quantified a **~52 bps/day Gaussian CVaR underestimation** (`-3.85%` vs. `-4.37%` empirical). |
| **[`futures-oi-momentum-strategy`](https://github.com)** | Systematic Futures & Microstructure Backtesting | Built a contract-grouped (`03/06/09/12`) `SMA(5)` + 10-day Open Interest momentum engine across **43 years (1977–2020, 2,001 trades)**; achieved **1.17 profit factor** and **+0.173% net expectancy** after 5 bps slippage. |
| **[`uranium-stat-arb`](https://github.com/jagteshwar13/uranium-stat-arb)** | Statistical Arbitrage & Multiple-Testing Audit | Walk-forward Engle-Granger & OU half-life engine across 6 uranium tickers (**1,500 OOS days**, `t -> t+1` lag, `0x/1x/2x` friction); **`URA/UEC`** was the sole Deflated Sharpe Ratio (DSR) survivor at `1x` (**0.860 Sharpe**, **0.543 DSR**, `-3.88%` max DD) while `UEC/CCJ` collapsed under multiple-testing adjustment (`3.95e-7` DSR). |

---

### Engineering Standards
- **Modular Architecture:** Core mathematical models isolated in `src/` with automated `pytest` unit tests.
- **Strict Validation:** Out-of-sample walk-forward windows, lookahead prevention, and explicit basis-point slippage modeling.
