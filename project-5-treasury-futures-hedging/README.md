# Project 5: Hedging Interest Rate Risk with Treasury Futures

**Excel, VBA, Solver**

## Goal
Protect the Project 4 bond portfolio from interest-rate moves using U.S. Treasury futures, and test how leverage changes the results.

## What I did
- **Point hedge:** one futures contract hedges the whole portfolio, sized with the contract's DV01 (dollar value of a 1 basis point move, from CME Treasury Analytics). Tested three parallel rate shifts.
- **Gap hedge:** 2-Year, 5-Year and 10-Year T-Note futures each hedge their own part of the yield curve, tested against four rate forecasts.
- **Leverage:** added 8% and 12% leverage on top of the hedges to see how a correct rate forecast adds return, and how a wrong one adds risk.

## Key results
| Scenario | Portfolio change | Futures position | Net |
|---|---|---|---|
| Point: +14 bp | −$417,320 | Short 496 10-Year | −$472 (99.89% offset) |
| Point: −9 bp | +$271,017 | Short 501 10-Year | +$341 (99.87% offset) |
| Point: +1 bp | −$29,980 | Short 758 5-Year | −$1 |
| Gap: Forecast 1 | −$501,373 | 14 × 2Y, 126 × 5Y, 493 × 10Y | −$1,316 |
| Gap: Forecast 2 | −$552,074 | 13 × 2Y, 123 × 5Y, 446 × 10Y | −$1,630 |
| Gap: Forecast 3 | −$239,376 | 15 × 2Y, 134 × 5Y, 709 × 10Y | −$417 |
| Gap: Forecast 4 | −$502,259 | 11 × 2Y, 119 × 5Y, 457 × 10Y | −$1,120 |
| Gap: Forecast 3 + 12% leverage | −$239,365 | 17 × 2Y, 150 × 5Y, 794 × 10Y | **+$28,427** |

![Hedge results](images/hedge_effectiveness.png)

## How the model works
- **VBA user forms** run the point and gap hedge scenarios, with options for contract choice and leverage.
- **VBA macros** pull Treasury rate data and rebuild the yield curve for each forecast.

## What I learned
No hedge is perfect: there is always a small leftover gain or loss. Leverage only pays off when the rate forecast is right.

## Excel model
The full workbook, with VBA macros, is in [`model/`](model/). Enable macros when you open it.

## Report
See [`report/`](report/).
