# Project 4: Bond Portfolio Optimization, Cash Flow Mapping & Value-at-Risk

**Excel, VBA, Solver**

## Goal
Build a $48.1M portfolio of 10 corporate bonds that hits a value target, a duration target and a diversification limit, then measure how much it could lose from interest-rate moves.

## What I did
1. **Optimization:** used Excel Solver to choose how many bonds to buy from each issuer so the portfolio hit its value and duration targets, stayed under a 0.30 Herfindahl limit, and held at least 4,000 bonds of every issuer.
2. **Yield curve:** fit the Nelson–Siegel model to daily U.S. Treasury yields (3 months to 20 years) to estimate rates at any maturity.
3. **Projected prices:** used the fitted curve plus each bond's yield spread to forecast future yields and dirty prices.
4. **Cash flow mapping:** projected every coupon, principal repayment and planned sale, then mapped those cash flows onto standard Treasury maturities.
5. **Value-at-Risk:** built a variance-covariance matrix from daily yield changes and modified durations to estimate daily risk and a 10-day 99% VaR.

## Key results
| Metric | Result |
|---|---|
| Portfolio value | $48,080,454 (target $48.1M, within the $20K tolerance) |
| Duration | 6.34 years (target 6.34) |
| Concentration (HHI) | 0.11 (limit 0.30) |
| Projected cash flows through March 2033 | $68.0M |
| Daily risk | ≈ $132,751 |
| 10-day 99% VaR | ≈ $978,125 (about 2.0% of portfolio value) |

![Portfolio weights](images/portfolio_weights.png)

![Cash flows](images/cash_flows.png)

## How the model works
- **Solver** handles portfolio optimization and the Nelson–Siegel curve fit.
- **VBA user-defined functions** price each bond on any date.
- **VBA macros** build the cash flow schedule and map it to Treasury maturities.

## What I learned
A reconciliation check caught a –$22 million cash-flow error before I reported results. Small data mistakes can matter more than big ideas.

## Excel model
The full workbook, with VBA macros, is in [`model/`](model/). Enable macros when you open it.

## Report
See [`report/`](report/).
