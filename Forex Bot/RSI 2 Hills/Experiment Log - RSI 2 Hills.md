---
type: log
up: "[[Forex Bot MOC]]"
plan: "[[Backtest Plan - RSI 2 Hills]]"
tags:
  - bot
  - backtest
  - log
created: 2026-12-07
updated: 2026-12-08
---
> [!abstract] Every backtest run of [[Backtest Plan - RSI 2 Hills]] goes here, **including failures**
> Rules: plan [[Backtest Plan - RSI 2 Hills#7.1 Research rules|§7.1]]. Why they work: [[Honest Research Guide]].

## Tries so far
| Tries counted | t-stat bar now |
|---|---|
| **0** | 2.0 |

Update this after every counted run. Bar: 1 try → **2.0** · 2–10 → **2.5** · 11–50 → **3.0** · over 50 → stop and rethink the idea.

## How to log a run
1. **Before running:** add the row with #, date, data, hypothesis and change. Leave the result columns empty
2. **Run** (development data only, unless it's the planned validation or holdout run)
3. **After:** fill in the results, and whether it counts as a try. Never delete a row; a wrong run gets a note, not a deletion

**Counts as a try:** any run where we saw the P&L and could have kept or dropped the change because of it. That includes the timeframe comparison (M15/M30/H1 = 3 tries) and every cell of the parameter sweep.
**Doesn't count:** bug fixes and data fixes (still logged, marked `fix`), and rule changes made from the **blind** chart labelling (plan [[Backtest Plan - RSI 2 Hills#5.1 Blind labelling|§5.1]]) before any P&L was seen (marked `chart`). A rule change made from trade charts **after** P&L was seen is `P&L` and counts (plan [[Backtest Plan - RSI 2 Hills#5.5 Trade review after P&L|§5.5]]).

Columns:
- **Source:** `plan` (in the plan from the start), `chart` (came from looking at charts), `P&L` (came from looking at results)
- **Results** are at slippage **S2** with real spread, unless the row says otherwise
- **Verdict:** `keep` / `drop` / `fix` / `info`

## Runs
| # | Date | Data | Hypothesis (written before running) | Change vs baseline | Source | Counts? | Trades | Exp R | t | PF | Verdict | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | | |
