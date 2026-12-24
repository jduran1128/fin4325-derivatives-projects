# Project 1: Value-Weighted Equity Portfolio

**Excel, VBA, CRSP**

## Goal
Build a value-weighted portfolio of 10 assigned stocks using five years of monthly data, estimate its expected return and risk, then compare those expectations against what actually happened in 2025.

## What I did
- Formed the portfolio from monthly CRSP data, January 2020 to December 2024, weighting each stock by market value: FAST, TRGP, FANG, KEYS, ZS, MCHP, EBAY, INSM, LVS and MSCI.
- Estimated each stock's beta with CAPM and built a variance-covariance matrix to measure portfolio risk.
- Tracked the portfolio through 2025, starting with $4.98 million.
- Analyzed the April 2, 2025 "Liberation Day" tariff selloff and which stocks drove the gains and losses.

## Key results
| Metric | Result |
|---|---|
| Portfolio beta | ≈ 0.96 |
| Expected 2025 return (CAPM, 16.40% market) | 15.95% |
| Forecast annual risk (std. dev.) | 28.82% |
| Actual 2025 risk | 23.53% |
| Concentration (Herfindahl) | ≈ 0.11 |
| Starting value | $4.98M |
| Ending value (2025) | $6.06M |
| 2025 return | +21.71% |
| Sharpe ratio | 0.42 |
| Best performer | INSM, +152% |
| Worst performer | MSCI, −3% |

![Expected vs. actual returns](images/expected_vs_actual.png)

## What I learned
The portfolio beat its CAPM forecast by 5.8 points, but almost all of that came from one stock: INSM, a drug developer, gained 152%, a company-specific move that beta can't predict. Oil-linked names (TRGP, FANG) and MSCI missed badly. Beta captures market risk, not company-specific events.

## Excel model
The workbook is not posted because it contains licensed CRSP data from WRDS. Screenshots of the model are available on request.

## Report
See [`report/`](report/).
