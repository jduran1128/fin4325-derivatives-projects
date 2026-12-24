# FIN 4325 Derivatives & Risk Management Projects

**Joshua Duran** · University of Texas at El Paso · Fall 2026 · Excel, VBA, Solver

Five connected projects built in Excel and VBA. Projects 1–3 build and manage a 10-stock equity portfolio. Projects 4–5 build and hedge a $48.1M corporate bond portfolio. Each folder has a summary, charts and the written report. Projects 4 and 5 also include the full Excel model with VBA.

| # | Project | What I did | Key result |
|---|---|---|---|
| 1 | [Value-Weighted Equity Portfolio](project-1-value-weighted-portfolio/) | Built a 10-stock value-weighted portfolio from 5 years of CRSP data and compared expected vs. actual 2025 results | $4.98M grew to $6.06M (+21.71%) in 2025 |
| 2 | [Volatility Forecasting & VaR](project-2-volatility-forecasting-var/) | Forecast monthly portfolio risk with EWMA and GARCH(1,1), re-estimated every month | GARCH tracked the April 2025 tariff shock within 0.09% |
| 3 | [Constant-Beta Futures Overlay](project-3-constant-beta-futures-overlay/) | Held portfolio beta at 0.96 with monthly S&P 500 E-mini futures positions | 28.94% return vs. 21.10% unhedged |
| 4 | [Bond Portfolio, Cash Flow Mapping & VaR](project-4-bond-portfolio-var/) | Optimized a 10-issuer bond portfolio, fit the Nelson–Siegel curve, mapped cash flows and measured VaR | 10-day 99% VaR ≈ $978K |
| 5 | [Treasury Futures Hedging](project-5-treasury-futures-hedging/) | Hedged the bond portfolio's rate risk with point and gap hedges in Treasury futures | 99%+ of value changes offset in every scenario |

**Skills used:** portfolio construction, CAPM and beta, variance-covariance risk models, EWMA and GARCH volatility forecasting, Value-at-Risk, futures hedging, duration and DV01, yield curve modeling, Excel Solver optimization, VBA macros and user-defined functions.

**Data:** CRSP monthly stock data via WRDS (used in the models, not posted here), CBOE VIX, U.S. Treasury yields, CME Treasury futures DV01s, and course-provided bond data.
