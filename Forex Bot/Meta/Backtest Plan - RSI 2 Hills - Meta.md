---
type: meta
about: "[[Backtest Plan - RSI 2 Hills]]"
up: "[[Forex Bot MOC]]"
tags:
  - bot
  - backtest
  - meta
created: 2026-11-29
updated: 2026-12-08
---
> [!abstract] History of [[Backtest Plan - RSI 2 Hills]]
> The plan holds only the **current** rules. This note holds **how we got there**: every decision with its date, and every answered question.
> - Newest decisions go at the bottom, under their date
> - A replaced decision is never deleted: it's struck through, with a link to what replaced it
> - Each decision links to the part of the plan it changed

## Decisions

### 2026-11-29
- The RSI 40/60 exit closes the trade **whatever the price**; trades are allowed without an S/R target. How a live bot carries out this exit → separate execution plan. → [[Backtest Plan - RSI 2 Hills#Exits|Exits]]
- Code lives in a separate repo: `~/IdeaProjects/forex-bot`. → [[Backtest Plan - RSI 2 Hills#9. Build steps|§9]]
- Pass criteria and parameter defaults accepted as-is; to be researched later. → [[Backtest Plan - RSI 2 Hills#7. Pass or fail|§7]], [[Backtest Plan - RSI 2 Hills#Parameters|Parameters]]
- ~~Account: XM Ultra Low, 0.01 lots~~ → replaced [[#2026-12-07]]: broker not decided

### 2026-12-01
- ~~Research data = M1 bid + ask OHLC (Dukascopy); 1 s data only to check fills~~ → replaced [[#2026-12-07]]: 10 s bid + ask, all years
- ~~Dukascopy blocks automated downloads, so history from HistData.com M1, bid only (New York time with DST); spread modelled from 2026 1 s data by hour~~ → replaced [[#2026-12-07]]: you exported Dukascopy 10 s data

### 2026-12-02
- ~~v0 cost model = constant XM average spread; run flat-$ and price-scaled versions for old years~~ → replaced [[#2026-12-07]]: real spread at each fill

### 2026-12-07
- **Spec v0 frozen** (M0); all open questions closed. → [[Backtest Plan - RSI 2 Hills#9. Build steps|§9]]
- **Broker not decided** (Pepperstone is the front-runner because of its API). In this plan the broker is only a cost profile. → [[Backtest Plan - RSI 2 Hills#1. Scope|§1]]
- **This plan only tests the strategy.** No trade placement, broker API, MT5, demo or live code. That's a separate plan, only after a Go at M7. → [[Backtest Plan - RSI 2 Hills#1. Scope|§1]]
- Software runs on any OS, mostly Linux servers; no MetaTrader/Windows dependency. → [[Backtest Plan - RSI 2 Hills#1. Scope|§1]]
- **Data = Dukascopy 10 s bid + ask, 2015-01-01 → 2026-12-02** (supplied by you, in `~/XAUUSD`). Spread = **real spread at each fill**, every year. 2026 is holdout. → [[Backtest Plan - RSI 2 Hills#3. Data|§3]]
- **Slippage = 4 scenarios in ATR** (S0 zero / S1 good / S2 typical / S3 bad). Backtest runs once; scenarios re-price the trade log. **Pass at S2, expectancy > 0 at S3**; 2× spread test at S2. Report breakeven slippage overall and by year. → [[Backtest Plan - RSI 2 Hills#4.1 Slippage scenarios|§4.1]]
- **Fills use the 10 s data:** stop gaps filled at the price after the jump; stop vs target in the same bar decided by 10 s order ("stop first" only inside one 10 s bar). The old "always stop first" rule is run as a check. → [[Backtest Plan - RSI 2 Hills#4. Costs model|§4]], [[Backtest Plan - RSI 2 Hills#Trade management|Trade management]]
- **Risk stays $10 per trade** in the account simulation. Skipped trades are counted and reported by year; other sizing options tested later. → [[Backtest Plan - RSI 2 Hills#8. Account simulation|§8]]
- **Research rules + [[Experiment Log - RSI 2 Hills]]:** hypothesis first, every run logged, t-stat bar rises with the number of tries (2.0 → 2.5 → 3.0), holdout once. → [[Backtest Plan - RSI 2 Hills#7.1 Research rules|§7.1]]
- **SMA-50 exhaustion = counting steps** (flat or slightly dipping stretches of the SMA-50 inside a trend); 4 steps up → allows shorts. Off in v0; checked on 30 charts before it's switched on. → [[Backtest Plan - RSI 2 Hills#SMA-50 exhaustion filter|SMA-50 exhaustion filter]]

### 2026-12-08
- **Charts draw only what the bot recorded** (annotation record for every setup, rejected ones included); PNG per setup + offline HTML trade browser. → [[Backtest Plan - RSI 2 Hills#5.2 Annotation record|§5.2]]–[[Backtest Plan - RSI 2 Hills#5.4 Drawing rules|5.4]]
- **Blind labelling:** the 30-chart check hides everything after the entry bar; 10 rejected setups are labelled too; a failed check is redone on a new sample. → [[Backtest Plan - RSI 2 Hills#5.1 Blind labelling|§5.1]]
- **After P&L is seen,** trades to inspect are picked by rule, and rule changes from trade charts count as tries; only bug fixes are free. Guide: [[Honest Research Guide]]. → [[Backtest Plan - RSI 2 Hills#5.5 Trade review after P&L|§5.5]], [[Backtest Plan - RSI 2 Hills#7.1 Research rules|§7.1]]
- ~~Optional Pine Script export to draw trades on TradingView~~ → dropped the same day, on your call. → [[Backtest Plan - RSI 2 Hills#5.3 Chart views|§5.3]]
- **Decision history lives in this note**, not in the plan. The plan holds the current rules only.

## Answered questions

### Q1. SMA-50 "exhausted (4 up or down)": which one?
- **Asked:** options were (a) 4+ closes in a row above SMA-50, (b) SMA-50 sloping up for 4+ bars, (c) price ≥ N × ATR from SMA-50.
- **Your answer:** SMA-50 exhausted is just a term, I use to represent the fall of the SMA in a up or down trend. For example when SMA goes down it does not go down like straight line, it falls then line go somewhat straight then it falls again then after price stabilises. I am counting how many straight line (price sideways). 4 up means SMA is up trend, and there are 4 sideways price movement. For first iteration I do not want it to be included, but we can add it later so that we can if it has impact or not.
- **Follow-up (2026-12-07):** 4 steps up allows shorts: yes. A slight dip still counts as a step: yes.
- **Result:** [[Backtest Plan - RSI 2 Hills#SMA-50 exhaustion filter|SMA-50 exhaustion filter]]

### Q2. Mac + MT5
- **Asked:** the official `MetaTrader5` Python package is Windows-only.
- **Your answer:** We are not relying on MetaTrader or windows, thats an engineering thing. Our software should be able to run on any machine (mostly linux - servers are on this thats why).
- **Result:** [[Backtest Plan - RSI 2 Hills#1. Scope|§1]]

### Q3. Slippage: in or out?
- **Answer:** in, as 4 scenarios. Pass at S2, positive at S3.
- **Result:** [[Backtest Plan - RSI 2 Hills#4.1 Slippage scenarios|§4.1]]

### Q4. Position size vs the $10 risk
- **Asked:** 0.01 lot of 1 oz risks ~$13 on a 2026 M30 stop.
- **Answer:** keep $10 for now, report skipped trades by year.
- **Result:** [[Backtest Plan - RSI 2 Hills#8. Account simulation|§8]]
