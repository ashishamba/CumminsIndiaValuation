# Cummins India Ltd (NSE: CUMMINSIND) | Comprehensive Equity Valuation

An intrinsic and relative valuation of Cummins India Ltd, built in Excel from public filings and market data.
Prepared as coursework for Business Valuation (Year III, Semester V), BCom Professional Accounting, Shiv Nadar University Chennai.

**Download:** [`CumminsIndiaValuationAshish.xlsx`](./CumminsIndiaValuationAshish.xlsx)
**Author:** Ashish Ambashankar | [LinkedIn](https://www.linkedin.com/in/ashishamba)
**Price reference:** CMP of Rs. 4,251 as of 7 October 2026
**Verdict:** Sell. Probability-weighted fair value of Rs. 2,544, implying 40.1% downside.

---

## The question

Cummins India earns a ~26% ROCE with almost no debt, and the market prices it at about 50x trailing earnings. Can any defensible set of cash flow assumptions justify that price?

## Valuation summary

All values in Rs. per share. Upside or downside is measured against the CMP of Rs. 4,251.

| Valuation Method | Value | vs CMP | Signal |
|---|---|---|---|
| Dividend Discount Model (3-stage) | 4,299 | +1.1% | Undervalued |
| Free Cash Flow to Equity | 1,737 | (59.1%) | Overvalued |
| Free Cash Flow to Firm | 1,702 | (60.0%) | Overvalued |
| Revenue Multiples (P/S, EV/Sales) | 2,975 | (30.0%) | Overvalued |
| Earnings Multiples (P/E, EV/EBITDA) | 3,333 | (21.6%) | Overvalued |
| Book Value Multiples (P/BV) | 2,693 | (36.7%) | Overvalued |
| Present Value of Growth Opportunities | 3,631 | 85.4% of CMP | |

FCFE and FCFF land within Rs. 36 of each other, which is what you would expect for a company with almost no debt.

## Scenario analysis

| | Bear | Base | Bull |
|---|---|---|---|
| DDM | 879 | 4,170 | 6,161 |
| FCFE | 798 | 1,737 | 2,472 |
| FCFF | 844 | 1,701 | 2,449 |
| Average value per share | 840 | 2,536 | 3,694 |
| Probability | 20% | 50% | 30% |

**Probability-weighted value: Rs. 2,544 (40.1% below CMP).** Even the Bull case average does not reach the current price.

Key drivers by scenario:

| Driver | Bear | Base | Bull |
|---|---|---|---|
| High growth rate | 15.0% | 30.2% | 31.0% |
| High growth years (DDM) | 5 | 10 | 10 |
| Terminal growth | 5.0% | 6.0% | 7.0% |
| Terminal ROE / ROCE | 15% | 18% | 25% |
| Cost of equity / WACC | 14.5% | 13.7% | 13.0% |

## Thesis in brief

The DCF models assume Cummins India settles into the economics of a mature capital goods company over time: an 18% ROE and ROCE, with 6% nominal growth that tracks long-run Indian GDP. To justify today's price, the market has to believe the current ~25.7% ROCE lasts well beyond the explicit forecast window. That belief rests on three tailwinds: demand for data center generator sets, India's role as a global sourcing hub within the Cummins Inc. network, and pricing power.

The relative valuation points the same way. Much of the gap comes from the compressor and pump makers in the peer set, which carry lower growth premiums. Against Kirloskar Oil Engines alone, the closest direct peer, the premium is small, but that still does not overturn the DCF conclusion.

## Supporting indicators

| Indicator | Value | Read |
|---|---|---|
| Altman Z-Score | 28.5 | No distress risk |
| Piotroski F-Score | 7 / 9 | Strong fundamentals |
| Graham Number | Rs. 766 | CMP is 5.6x |
| Peter Lynch Fair Value (growth capped at 25%) | Rs. 2,130 | CMP is about 2x |
| Economic Value Added (FY26) | Rs. 1,216 Cr | Earns well above cost of capital |
| Equity Spread (FY26) | Rs. 1,437 Cr | ROE of 30.6% vs Ke of 13.7% |

The business is high quality. The problem is the price.

## Cost of capital

| Input | Value |
|---|---|
| Risk-free rate | 7.24% |
| Equity risk premium | 7.00% |
| Regression beta | 0.93 |
| Cost of equity (CAPM) | 13.74% |
| Pre-tax cost of debt (synthetic rating, ICR of 258x) | 7.64% |
| WACC | 13.74% (debt is 0.02% of capital) |

## Model structure

| Sheet | Purpose |
|---|---|
| Cover, Index Legend | Title page and colour key for sheet types |
| Thesis | Valuation summary and investment thesis |
| Historical Monthly, Regression Beta | Monthly price data and beta regression |
| Financials | FY16 to FY26 income statement and balance sheet |
| Ke, WACC | Cost of equity and cost of capital |
| R&D Adj., Adjustments, Reinvestment, Growth Rate | Capitalised R&D, adjusted earnings, reinvestment rate and fundamental growth |
| DDM, FCFE, FCFF | Intrinsic valuation models |
| Revenue, Earnings and Book Value Multiples | Peer comparison and regressions against Kirloskar Oil Engines, Kirloskar Brothers, Kirloskar Pneumatic and others |
| Economic Value & Equity Spread | EVA and equity spread |
| Performance Indicators | Altman Z, Piotroski F, Graham Number, Peter Lynch fair value |
| Growth Option Valuation | No-growth value vs PVGO |
| Scenarios | Bear, Base and Bull valuation engine with probability weighting |

## Sources

- Cummins India annual reports, FY16 to FY26
- NSE price data for CUMMINSIND and the benchmark index
- Peer company financials from annual reports
- Damodaran's synthetic rating table for the default spread

## Limitations

- The terminal ROE of 18% is a judgement call. If Cummins India holds a ROCE above 25% indefinitely, intrinsic value rises sharply.
- The peer set mixes engine makers with compressor and pump makers, which pulls peer multiples down.
- The FCFE and FCFF models use a 5-year explicit window, which is short for a company with a long runway for growth.

---

*For educational and portfolio purposes only. Not investment advice.*
