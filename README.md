### Jagteshwar Singh — Quantitative Finance & Financial Engineering

**Focus Areas:** Derivatives Pricing & Tail-Risk Modeling · Systematic Futures & Statistical Arbitrage · Convex Portfolio Optimization · Stochastic Simulation · Sequence Modeling

- **Prospective MS-QCF Candidate** | Quantitative Research & Algorithmic Trading (`EPAT`) · **CFA Level II Candidate** (May 2027)
- **Founder:** [Daksum Capitals](https://daksumcapitals.com) (proprietary quantitative trading on personal capital)
- **Core Stack:** `Python` (`NumPy`, `SciPy`, `pandas`, `statsmodels`, `CVXPY`, `scikit-learn`, `PyTorch`), `Excel/VBA`, `Git`
- **Connect:** [GitHub](https://github.com/jagteshwar13) · [LinkedIn](https://linkedin.com/in/jagteshwarsodhi) · [Email](mailto:jagteshwarsingh30@gmail.com)

---

### Featured Quantitative Repositories

| Repository | Quantitative Focus | Key Results |
| :--- | :--- | :--- |
| **[`systematic-plateau-engine`](https://github.com/jagteshwar13/systematic-plateau-engine)** | Walk-Forward Parameter Audits & Negative-Result Research | Audited dynamic plateau parameter rotation vs. static defaults on `SPY` (`turtle_atr`, `donchian_hl`) and `^HSI` (`down_streak`) across a 45-row `reports/audit_summary.csv` baseline (`main` @ `247ef46`); documented **-0.118 to -0.280 Sharpe gaps** on `SPY` from selection lag and weak OOS rank persistence (`exp/switch-margin-spy` kept unmerged). |
| **[`uranium-stat-arb`](https://github.com/jagteshwar13/uranium-stat-arb)** | Statistical Arbitrage & Multiple-Testing Audit | Walk-forward Engle-Granger & OU half-life engine across 6 uranium tickers (**1,500 OOS days**, `t -> t+1` lag, `0x/1x/2x` friction); **`URA/UEC`** was the sole Deflated Sharpe Ratio (DSR) survivor at `1x` (**0.860 Sharpe**, **0.543 DSR**, `-3.88%` max DD) while `UEC/CCJ` collapsed under multiple-testing adjustment (`3.95e-7` DSR). |
| **[`monte-carlo-var-cvar-engine`](https://github.com)** | Tail-Risk & Stochastic Simulation (`VaR` / `CVaR`) | Benchmarked Historical, Gaussian, MLE Student-t, and 1,000-path GBM Monte Carlo on AAPL (2018–2024); quantified a **~52 bps/day Gaussian CVaR underestimation** (`-3.85%` vs. `-4.37%` empirical). |
| **[`futures-oi-momentum-strategy`](https://github.com)** | Systematic Futures & Microstructure Backtesting | Built a contract-grouped (`03/06/09/12`) `SMA(5)` + 10-day Open Interest momentum engine across **43 years (1977–2020, 2,001 trades)**; achieved **1.17 profit factor** and **+0.173% net expectancy** after 5 bps slippage. |
| `lstm-price-prediction` *(in progress)* | Deep Sequence Modeling & Return Forecasting | Building walk-forward LSTM baselines for multi-horizon price/return prediction with strict leakage checks, out-of-sample CV, and benchmark comparisons against static/linear baselines. |

---

### Engineering Standards
- **Modular Architecture:** Core mathematical models isolated in `src/` with automated `pytest` unit tests.
- **Strict Validation:** Out-of-sample walk-forward windows, lookahead prevention, and explicit basis-point slippage modeling.
- **Empirical Candor:** Archiving inconclusive or negative ablations on separate branches rather than overwriting audited baselines.
