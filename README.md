### Jagteshwar Singh — Quantitative Finance & Financial Engineering

**Focus Areas:** Derivatives Pricing & Tail-Risk Modeling · Systematic Futures & Statistical Arbitrage · Convex Portfolio Optimization · Stochastic Simulation

- **Prospective MS-QCF Candidate (Georgia Tech)** | Quantitative Research & Algorithmic Trading (`EPAT`)
- **Core Stack:** `Python` (`NumPy`, `SciPy`, `pandas`, `statsmodels`, `CVXPY`, `scikit-learn`), `Excel/VBA`, `Git`
- **Connect:** [LinkedIn](https://linkedin.com) · [Email](mailto:jagteshwarsingh30@gmail.com)

---

### Featured Quantitative Repositories

| Repository | Quantitative Focus | Key Results |
| :--- | :--- | :--- |
| **[`monte-carlo-var-cvar-engine`](https://github.com)** | Tail-Risk & Stochastic Simulation (`VaR` / `CVaR`) | Benchmarked Historical, Gaussian, MLE Student-t, and 1,000-path GBM Monte Carlo on AAPL (2018–2024); quantified a **~52 bps/day Gaussian CVaR underestimation** (`-3.85%` vs. `-4.37%` empirical). |
| **[`futures-oi-momentum-strategy`](https://github.com)** | Systematic Futures & Microstructure Backtesting | Built a contract-grouped (`03/06/09/12`) `SMA(5)` + 10-day Open Interest momentum engine across **43 years (1977–2020, 2,001 trades)**; achieved **1.17 profit factor** and **+0.173% net expectancy** after 5 bps slippage. |
| **`cvar-portfolio-optimization`** *(In Progress)* | Convex Tail-Risk Portfolio Allocation | Walk-forward Rockafellar–Uryasev CVaR minimization vs. Mean-Variance & Risk Parity with turnover penalties. |
| **`implied-vol-pca`** *(In Progress)* | Volatility Surface & Factor Decomposition | Term-structure & skew PCA decomposition with out-of-sample surface reconstruction. |

---

### Engineering Standards
- **Modular Architecture:** Core mathematical models isolated in `src/` with automated `pytest` unit tests.
- **Strict Validation:** Out-of-sample walk-forward windows, lookahead prevention, and explicit basis-point slippage modeling.

