## 1. Scope
- **In:** XAUUSD, technical rules only, long and short, any timeframe, costs from a config block

## 2. Strategy spec v0
Written for the **short**; the long is the mirror (30 ↔ 70, 40 ↔ 60, support ↔ resistance).
Decisions use **closed bars only**; market orders fill at the **next bar's open**.

### Indicators
RSI(14) and ATR(14), both with Wilder smoothing. RSI must match TradingView.

### Hill
An unbroken run of closed bars with RSI > `ob` (70).

### 2-hill pattern
- A hill ends on the first close back at or below `ob`. Hill 2 starts within `max_gap` bars of the bar that ended Hill 1, so at most 24 bars lie between them
- RSI must not close below `reset` (50) between them, or the pattern is cancelled
- Both hills must peak at RSI ≥ `ob + peak_buf` (71; 29 for a long), or the pattern is rejected (`small_hill`)
- If a third hill forms, use the last two

### Entry
From the bar that ended Hill 2 to `entry_window` bars after it, the first close with RSI ≤ `ob − entry_buf` (68) → **short at the next bar's open**. If RSI closes back above `ob` first, that is a third hill.

### S/R filter
Tested **on and off** (`sr.enabled` in the config). Checked on the signal bar, with only what was known when it closed.

1. **Levels:** resistance and support, each of them
   - a swing high (low) from the last `sr_lookback` bars, confirmed by `pivot_k` bars on each side by the signal bar, that formed before Hill 2 started (of equal highs, the first counts), or
   - the previous day's high (low); days roll at 22:00 UTC. Counts even when Hill 2 made it
2. **Lines:** levels within `sr_merge` × that bar's ATR become one line at their average price, resistance and support together. The closest two merge first, until all lines are further apart than that
3. **Check:** Hill 2's high must be within `sr_tol` × that bar's ATR of a line, above or below it. The line must have at least one resistance in it

A signal with no line near enough is rejected (`sr`). Switched off, every signal is kept and the line is still recorded.

### SMA-50 exhaustion filter
**Off in v0.** Definition for later: [[Backtest Plan - RSI 2 Hills - Details#SMA-50 exhaustion filter|Details]].

### Exits
Whichever hits first (or the stop / time stop below):
1. **RSI exit:** a bar closes with RSI ≤ `rsi_exit` (40) → close at the next bar's open, whatever the price
2. **S/R target, if one exists:** limit order at the nearest support at least `min_tp_atr` × ATR below the entry

### Stop loss
- **With an S/R target:** 0.5 × the distance to the target
- **Without one:** Hill 2's high + `sl_atr` × ATR
- **No trade** if the stop distance is < `min_sl_atr` × ATR or < 3 × the spread at the signal bar's close
- Report results separately for each stop type

### Time stop
Exit at the close of bar `max_hold`.

### Trade management
- One position at a time; ignore new patterns while in a trade
- Stop and target in the same bar → the 10 s bars decide which came first; same 10 s bar → assume the stop. Also run "always the stop" as a check

### Parameters
| Param | Default | Sweep later |
|---|---|---|
| `rsi_len` | 14 | 9, 14, 21 |
| `ob` / `os` | 70 / 30 | 65/35, 70/30, 75/25 |
| `max_gap` | 24 bars | 12, 24, 48 |
| `reset` | 50 | 40, 50, 60 |
| `peak_buf` | 1 | 0, 1, 2 |
| `entry_buf` | 2 | 0, 2, 5 |
| `entry_window` | 3 bars | 1, 3, 5 |
| `pivot_k` | 5 | 3, 5, 10 |
| `sr_lookback` | 200 bars | 100, 200, 400 |
| `sr_merge` | 1 ATR | 0.5, 1.0, 1.5 |
| `sr_tol` | 1 ATR | 0.5, 1.0, 1.5 |
| `min_tp_atr` | 0.5 | 0.5, 1.0 |
| `min_sl_atr` | 0.3 | 0.3, 0.5 |
| `sl_atr` | 0.5 | 0.25, 0.5, 1.0 |
| `rsi_exit` | 40 / 60 | 35, 40, 50 |
| `max_hold` | 30 bars | 15, 30, 60 |

Sweep **one parameter at a time**. Pick values whose neighbours are also good, never the single best cell.

## 3. Data
- Dukascopy XAUUSD 10-second bars, bid and ask, 2015-01-01 → 2026-12-02, in UTC, built from Dukascopy ticks. Six 31 Decs are mostly missing ([[Backtest Plan - RSI 2 Hills - Details#Data notes|data notes]])
- Distances are in **ATR** and results in **R**, never in dollars or pips

## 4. Costs model
- **Spread:** the real spread at each fill
- **Bid and ask:** signals use bid. Shorts sell at the bid and buy back at the ask; longs the opposite. A short's stop and target trigger on the ask, a long's on the bid
- **Gaps:** if price jumps past the stop, fill at the open of the first 10 s bar beyond it, not at the stop. On in every scenario
- **Commission and swap:** 0 for now. Report how many trades are held past rollover; if it's a large share, add a swap estimate before the holdout

### 4.1 Slippage scenarios
Always against us, in ATR. Run the backtest once, then re-price the trade log for each scenario.

| Scenario | Market entry / exit | Stop | Limit target | Used for |
|---|---|---|---|---|
| S0 Zero | 0 | 0 | 0 | Information only |
| S1 Good | 0.01 | 0.03 | 0 | Information only |
| S2 Typical | 0.03 | 0.05 | 0 | **The pass/fail result** |
| S3 Bad | 0.10 | 0.15 | 0 | Must stay above 0 |

Also report the slippage at which expectancy falls to +0.10R and to 0, overall and by year.

## 5. Charts
Charts check that the bot finds **your** pattern. Whether it makes money is decided only by [[#7. Pass or fail|§7]].

### 5.1 Blind labelling
Before any P&L is seen:
1. Plot 30 random detections + 10 random rejected setups, from development data
2. Each chart **ends at the entry bar**: no exit, no result, no later candles
3. Each chart shows **every resistance and support** the bot knew at its last bar: the swing highs and lows of the last `sr_lookback` bars, and the previous day's high and low, with the merged line each one is part of
4. You check each chart in this order, both on the same chart:
   1. **S/R:** are the resistance and support levels created properly?
   2. **RSI 2 Hills:** pattern / not a pattern, and why if not
5. Agree on **≥ 80%** → rules are frozen. Less → fix the definition and label a **new** random 30 + 10

### 5.2 Annotation record
The bot records every setup, rejected ones included, and charts draw only that record. [[Backtest Plan - RSI 2 Hills - Details#What the bot records|Fields]]

### 5.3 Chart views
One PNG per setup, plus an offline HTML trade browser. [[Backtest Plan - RSI 2 Hills - Details#Chart views|Details]]

### 5.4 Drawing rules
Show the ask, make S/R lines solid only from the bar where all their levels were known, use UTC. [[Backtest Plan - RSI 2 Hills - Details#Drawing rules|Details]]

### 5.5 Trade review after P&L
- Look at: a random 20, every same-bar stop/target case, every gap fill, the 10 best, the 10 worst, 10 random rejected setups
- Fixing a bug is free. **Changing a rule counts as a try**

## 6. Test design
| Split | Years | Use |
|---|---|---|
| Development | 2015–2021 | Pick the timeframe and parameters |
| Validation | 2022–2023 | Check they hold up; small tweaks only |
| Holdout | 2024–2026 | Run **once**, at the end |

**Timeframes:** M5, M15, M30, H1, on development data only. Report each one **before and after costs** (spread + slippage); pass or fail uses after costs only.

**Baselines to beat**
1. **Random entry:** same number of trades, same exits, random entry bars, 1,000 runs
2. **1 hill:** enter on the first RSI cross back below 70

**Report:** trades, win rate, average win/loss, expectancy, profit factor, t-stat, max drawdown, longest losing streak, MAE/MFE and exit reasons. Split by year, session and side.

## 7. Pass or fail
Agreed before running. Measured with real spread + **S2** slippage. **All** must hold:
- [x] ≥ 100 trades across development + validation, and ≥ 30 in the holdout
- [x] Expectancy ≥ +0.10R, with t-stat ≥ the bar for the number of tries ([[#7.1 Research rules|§7.1]]) (development + validation)
- [x] Profit factor ≥ 1.3
- [x] Beats random entry at the 95th percentile
- [x] Beats the 1-hill baseline
- [x] Positive in ≥ 60% of calendar years
- [x] Holdout expectancy > 0
- [x] Neighbouring parameter values are also positive
- [x] Still passes everything above at **2× spread**
- [x] Expectancy > 0 at slippage **S3**

If it fails → drop it or rethink it; **don't tune until it passes**.

### 7.1 Research rules
Why each rule exists: [[Honest Research Guide]].
1. Write the hypothesis **before** running
2. Log every run in [[Experiment Log - RSI 2 Hills]], failures included
3. The t-stat needed rises with the number of tries:

| Tries counted | t-stat needed |
|---|---|
| 1 | 2.0 |
| 2–10 | 2.5 |
| 11–50 | 3.0 |
| over 50 | stop and rethink the idea |

   The plan already uses about 33 tries, so expect to need **t ≥ 3.0**
4. Experiment on development data only. The holdout is run **once**
5. Changes from blind charts are free; changes made after seeing P&L count as tries
6. Never delete a failed run from the log

## 8. Account simulation
Only after a pass. [[Backtest Plan - RSI 2 Hills - Details#Account simulation|Details]]

## 9. Build steps
| # | Step | Status |
|---|---|---|
| M0 | Freeze the v0 rules | ✅ 2026-12-07 |
| M1 | Data: one loader for all years, resample to any timeframe | ✅ 2026-12-19 |
| M2 | Indicators, RSI checked against TradingView | ✅ 2026-12-21 |
| M3 | Pattern detector + blind charts for you to label | ✅ 2026-12-23 |
| M4 | Backtester + trade log | |
| M5 | Development run: 4 timeframes + both baselines | |
| M6 | Parameter sweep + validation | |
| M7 | Holdout, once → **Go / No-go** | |
