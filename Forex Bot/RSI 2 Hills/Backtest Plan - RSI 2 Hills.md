---
type: plan
status: v0-frozen
up: "[[Forex Bot MOC]]"
meta: "[[Backtest Plan - RSI 2 Hills - Meta]]"
log: "[[Experiment Log - RSI 2 Hills]]"
pattern: "[[RSI 2 Mountains]]"
aliases:
  - RSI 2 Hills Plan
tags:
  - bot
  - backtest
  - plan
created: 2026-11-29
updated: 2026-12-08
---
> [!abstract] Phase 1 plan
> Backtest [[RSI 2 Mountains]] (now **2 hills**) on technicals only. News comes later, see [[Strategy Engine on News]].
> **Goal:** a yes/no answer to "does this pattern have an edge on XAUUSD after costs?"
> This plan is **research only**: it tests the strategy and nothing else. No order placement, no broker connection. The broker is just a **cost profile** (a block of numbers in the config).

> [!info] This note holds the **current** rules only
> Decisions (with dates), replaced decisions and answered questions: [[Backtest Plan - RSI 2 Hills - Meta]].
> Runs: [[Experiment Log - RSI 2 Hills]] · Why the research rules exist: [[Honest Research Guide]]

## 1. Scope
**In**
- XAUUSD only (EURUSD later, as a robustness check)
- Timeframe is an input: the bot resamples M1 bars (built from the 10 s data) to whatever timeframe it's given. The 10 s bars are kept for fills ([[#4. Costs model|§4]])
- Technical rules only. Same rules for long and short (mirror image)
- Costs from a **broker-neutral cost profile**: spread, slippage, commission, swap. Changing broker = changing the profile, no code change
- Software runs on **any OS** (mostly Linux servers). No Windows-only or MetaTrader dependency

**Out (not part of this plan)**
- News, sentiment, volume, regime filters
- Machine learning / "training"
- **Anything that places a trade**: order placement, broker APIs (XM, Pepperstone or any other), MT5, demo or live trading
- **Choosing the broker.** Pepperstone is the front-runner (because of its API), but it's decided later and doesn't change this test

## 2. Strategy spec v0
Below is the **short** setup; the long setup is the mirror (30 ↔ 70, 40 ↔ 60, support ↔ resistance).
All decisions are made on **closed bars only** and fills happen on the **next bar's open**, so the bot never sees the future.

### Indicators
On the chosen timeframe:
- RSI(14), Wilder smoothing. Must match TradingView's values
- ATR(14)
- SMA(50), used only by the optional filter

### Hill
- A **hill** is an unbroken run of closed bars with RSI > `ob` (70)
- Each hill records: start bar, end bar, peak RSI, and the highest price high inside it

### 2-hill pattern
- Hill 1 ends (RSI closes back ≤ 70), then Hill 2 starts **within `max_gap` bars**
- Between the two hills RSI must **not** close below `reset` (50). If it does, it's a new move and the pattern is cancelled
- If a third hill forms, the bot uses the **last two** hills

### Entry
- After Hill 2 ends, the first bar that closes with RSI ≤ `ob − entry_buf` (70 − 2 = 68) is the trigger
- This must happen within `entry_window` bars of Hill 2 ending. This is the "comes under 70 a little bit" rule
- Enter **short at the next bar's open**

### S/R filter
- Hill 2's price high must be within `sr_tol × ATR` of a **resistance** level
- Resistance levels are:
  - confirmed swing highs (fractal, `pivot_k` bars on each side, so there's a `pivot_k`-bar confirmation lag) within the last `sr_lookback` bars
  - the previous day's high (days roll at 22:00 UTC)
- To be tested both **on and off**

### SMA-50 exhaustion filter
- **Off in v0** (your call); added later as a variation, to see if it has an impact
- **Your idea:** a trend doesn't move in a straight line. The SMA-50 moves, goes flat or dips slightly while price moves sideways, then moves again. Each sideways stretch is a **step**. "4 up" = SMA-50 in an uptrend that has already had **4 steps**: the trend is tired, so it **allows a short**. "4 down" is the mirror, for longs
- **Mechanical version (draft numbers, checked on charts before it's switched on):** shown for an uptrend; a downtrend is the mirror
  - **SMA slope** = (SMA now − SMA `slope_len` bars ago) ÷ ATR. It's in ATR so "flat" means the same in 2015 and 2026
  - A bar is **moving up** if slope ≥ `flat_tol`. Anything below that (flat **or dipping**) is a **pause**
  - A **step** = at least `min_flat` pause bars in a row, with the SMA moving up before and after it
  - **Dip vs trend change:** the uptrend survives a dip as long as the SMA stays within `trend_break` × ATR of its highest value in this trend. If it falls further, the uptrend is over and the step count resets to 0
  - **Filter for shorts:** the uptrend has ≥ `n_steps` steps when the trigger fires. Longs: the mirror

| Param | Draft default | Sweep later |
|---|---|---|
| `slope_len` | 5 bars | 3, 5, 10 |
| `flat_tol` | 0.1 ATR | 0.05, 0.1, 0.2 |
| `min_flat` | 5 bars | 3, 5, 10 |
| `n_steps` | 4 | 2, 3, 4, 5 |
| `trend_break` | 1.0 ATR | 0.5, 1.0, 2.0 |

- **Before using it:** plot 30 trends with the detected steps marked, and you check that the bot counts steps the way you do (same blind ≥ 80% rule as [[#5.1 Blind labelling|§5.1]]). Fix the definition on charts, before looking at P&L
- Turning it on is a **try** under [[#7.1 Research rules|§7.1]], and so is each sweep value

### Exits
Whichever hits first:
1. **RSI exit (main exit):** a bar closes with RSI ≤ `rsi_exit` (40) → close at the next bar's open, **whatever the price**. Trades are taken even when there's no S/R target. How a live bot would carry out this exit is out of scope
2. **S/R target (only if one exists):** the nearest **support** below the entry that's at least `min_tp_atr × ATR` away. Placed as a limit order

### Stop loss
A stop is still needed: without one, a trade's loss has no limit, so 1R can't be defined and the results can't be compared.
- **If there's an S/R target:** stop distance = **0.5 × distance to the target** (your 2:1 rule)
- **If there's no S/R target:** stop = Hill 2's price high + `sl_atr` × ATR (0.5)
- Every trade is tagged with which stop it used, and results are reported **separately for each stop type**
- Guard: if the stop distance is < `min_sl_atr × ATR` or < 3 × spread (the real spread at the signal bar's close) → **no trade** (too tight, it would just get hit by noise)
- Variant to test later: the Hill 2 stop on every trade

### Time stop
- Exit at the close of bar `max_hold` if neither stop nor target was hit. It's a market order, so it gets the market-exit slippage ([[#4.1 Slippage scenarios|§4.1]])

### Trade management
- One position at a time; ignore new patterns while in a trade
- If the stop and the target are both inside the same bar → look at the **10 s bars** inside it to see which was hit first. If both are inside the same 10 s bar → assume **the stop** (the conservative choice). The old rule (always assume the stop) is also run, as a check: a big difference between the two means many trades hinge on this detail

### Parameters
| Param | Default | Sweep later |
|---|---|---|
| `rsi_len` | 14 | 9, 14, 21 |
| `ob` / `os` | 70 / 30 | 65/35, 70/30, 75/25 |
| `max_gap` | 20 bars | 10, 20, 40 |
| `reset` | 50 | 40, 50, 60 |
| `entry_buf` | 2 | 0, 2, 5 |
| `entry_window` | 3 bars | 1, 3, 5 |
| `pivot_k` | 5 | 3, 5, 10 |
| `sr_lookback` | 200 bars | 100, 200, 400 |
| `sr_tol` | 0.5 ATR | 0.25, 0.5, 1.0 |
| `min_tp_atr` | 0.5 | 0.5, 1.0 |
| `min_sl_atr` | 0.3 | 0.3, 0.5 |
| `sl_atr` | 0.5 | 0.25, 0.5, 1.0 |
| `rsi_exit` | 40 / 60 | 35, 40, 50 |
| `max_hold` | 30 bars | 15, 30, 60 |

> [!important] Plateau rule
> We pick parameters from a **plateau** (where the neighbours are also good), never from the single best cell. That's 14 parameters, so the sweep is **one parameter at a time around the defaults**, not a full grid.

## 3. Data
| Use                     | Source                                            | Why                                                                          |
| ----------------------- | ------------------------------------------------- | ---------------------------------------------------------------------------- |
| Research (long history) | Dukascopy XAUUSD **10-second** bars, bid **and** ask, 2015-01-01 → 2026-12-02 | Real spread on every 10 s bar. Built into `forex-bot/data/processed/duka/` (one 10 s + one M1 parquet per year) |
| Broker check (later)    | The chosen broker's own gold M1 history + spread  | Only once a broker is picked: confirms signals and spreads on its prices match the research data. Not needed for the pass/fail answer |

- Everything in **UTC** (the files say "EET"; that's Athens time with daylight saving, converted on load)
- Known gaps: 31 Dec is missing every year (the export stops at 30 Dec), plus 2–3 holiday days a year; 2026 ends 2 Dec. A 2-hour stretch on 2026-12-02 (19:00–21:00 UTC) had ask quotes missing and is dropped
- Spread measured from the data (M30 bars, median):

| Year | Gold price | Spread $ | M30 ATR $ | Spread in ATR |
|---|---|---|---|---|
| 2015 | 1,168 | 0.31 | 1.89 | **0.16** |
| 2018 | 1,262 | 0.24 | 1.54 | 0.15 |
| 2020 | 1,773 | 0.40 | 3.79 | 0.11 |
| 2023 | 1,945 | 0.33 | 2.81 | 0.12 |
| 2025 | 3,344 | 0.58 | 7.06 | 0.08 |
| 2026 | 4,411 | 0.66 | 13.03 | **0.05** |

  Relative to the size of moves, spread in the development years is **about 3× what it is in 2026**. Costs matter most exactly where we tune. Spread widens at the daily rollover (21:00–23:00 UTC)
- Gold went from about $1,100 to $4,000+ over this period, so **all distances are in ATR and all results are in R**. Never in dollars or pips
- **Why ATR:** ATR(14) is the average size of one bar (high to low, including gaps), so it measures how fast the market is moving right now
  - The same $ means different things over time: $0.50 is 0.26 ATR on M30 in 2015 but 0.04 ATR in 2026. ATR makes 2015 and 2026 comparable
  - The rules adapt to the market: stop, S/R tolerance, minimum target and minimum stop are all in ATR, so one rulebook works in calm and wild years
  - It converts directly to R: cost in R = cost in ATR ÷ stop distance in ATR. A 0.05 ATR cost is 0.05R with a 1 ATR stop, but 0.10R with a 0.5 ATR stop. Tight stops suffer more
  - Slippage is price moving while the order travels, and it moves further when the market is fast, which ATR measures
  - Costs fixed in $ (commission per lot, a fixed broker markup) stay in $ in the cost profile
  - ATR always comes from closed bars, so it never uses the future
- Broker spec, filled into the cost profile once a broker is chosen (not before):
  - contract size: oz per lot, and how this differs by account type
  - typical spread, commission per lot
  - min lot, lot step
  - swap

## 4. Costs model
All costs come from one **cost profile** in the config. v0 uses a generic profile; a real broker's numbers replace it later.
- **Spread:** the **real spread at the moment of each fill**, from the 10 s data. Must still pass at **2× spread** (run at slippage S2, not stacked with S3). Dukascopy's spread is a stand-in for the broker's; the 2× test covers the difference
- **Commission:** profile value, 0 in the generic profile. Raw-spread accounts usually charge one; it goes in here when the broker is known
- **Slippage:** scenarios in [[#4.1 Slippage scenarios|§4.1]]
- **Gaps (not optional):** if price gaps through a stop → fill at the price after the gap, not at the stop price. With 10 s data we find the first 10 s bar where the stop was crossed (on the **ask** for shorts, the **bid** for longs). If that bar *opened* beyond the stop, price jumped → fill at its open. Otherwise fill at the stop. Scenario slippage is added on top in both cases. Example: short, stop 4,420, news jumps price from 4,415 to 4,424 → fill at 4,424, not 4,420. This is fill realism, not broker slippage, so it's on in **every** scenario, S0 included
- **Stop and target in the same bar:** see [[#Trade management|§2 Trade management]] (10 s data decides; the old "stop first" rule is run as a check)
- **Limit of 10 s data:** the order of prices inside one 10 s bar is still unknown. That leftover uncertainty is small
- **Swap:** profile value, 0 in the generic profile. Report how many trades are held past rollover; if it's a large share, add a swap estimate before the holdout
- **Bid and ask:** shorts sell at the bid and buy back at the ask; longs the opposite. Signals and indicators use bid prices. A limit target only fills if the ask (shorts) or bid (longs) reaches it

### 4.1 Slippage scenarios
Per-broker gold slippage numbers mostly don't exist in public. Saxo publishes monthly gold figures; FXCM publishes figures for all instruments together; Pepperstone, XM and IC Markets only publish speed claims. So the matrix is built from **scenarios**, not brokers. Slippage is always against us, in ATR, because it comes from price moving while the order travels.

| Scenario | Entry (market) | RSI / time exit (market) | Stop | Limit target | Based on |
|---|---|---|---|---|---|
| S0 Zero | 0 | 0 | 0 | 0 | Upper bound, information only |
| S1 Good | 0.01 | 0.01 | 0.03 | 0 | Saxo gold, Jul–Oct 2026: market orders ≈ 0 net, stops slip in ~75% of cases by ~6 pips net (Saxo doesn't state its gold pip size, so this is a rough guide) |
| S2 Typical | 0.03 | 0.03 | 0.05 | 0 | Our 2026 1-second data: price moves a median 0.02–0.03 ATR in the 1–2 s after a bar opens |
| S3 Bad | 0.10 | 0.10 | 0.15 | 0 | Same data, the worst 1 bar in 10 (≈0.08–0.10 ATR); news, slow broker, dealing desk |

**1. One run covers every scenario.** Entries come from RSI on closed bars; exits from RSI, price touching the stop/target, or the time limit. None of these depend on *our* fill price, so slippage never changes which trades happen or when they exit. The backtest runs **once**; each scenario re-prices the trade log:
> R in a scenario = base R − (entry slippage + exit slippage for how the trade closed) ÷ stop distance (all in ATR)

| Example (stop 1.0 ATR away) | Base | Slippage at S2 | S2 result |
|---|---|---|---|
| Stopped out | −1.00R | 0.03 + 0.05 = 0.08 | −1.08R |
| Won via RSI exit | +1.50R | 0.03 + 0.03 = 0.06 | +1.44R |
| Won via limit target | +2.00R | 0.03 + 0 = 0.03 | +1.97R |

This is exact, not an estimate: one-position-at-a-time and lot sizing (based on the planned stop) don't change either. Any new scenario later costs seconds, not a re-run.

**2. Breakeven slippage.** The report gives the slippage (S2's shape, scaled up or down) at which expectancy falls to **+0.10R** and to **0**, overall and **by year**. Illustration with made-up numbers: expectancy +0.25R with no slippage, ~2 slippable fills per trade and a 1 ATR stop → each 0.01 ATR of slippage costs 0.02R → hits +0.10R at 0.075 ATR (≈ $1.00 per fill in 2026), and 0 at 0.125 ATR. A broker that slips $0.20 leaves plenty of margin; one that slips $0.90 means the edge is fragile. This is the one number to compare a real broker against later.

**3. Pass rule.** [[#7. Pass or fail|§7]] must hold at **S2** (the normal case). Expectancy must stay **> 0 at S3** (stress: slow broker, news fills; we don't ask for the full pass there, only that it doesn't lose money). S0 always flatters the strategy, so it's reported but never used for a decision. The 2× spread test runs at S2, so worst cases aren't stacked.

**4. When a broker is chosen.** Measure its real slippage (a demo account logging requested vs filled prices) and pick the matching row. That needs trade placement, so it belongs to the separate execution plan, not this one

## 5. Charts
Your screenshots aren't test data; they're there so we read the pattern the same way. Charts answer two separate questions, and they're kept apart:

| Question | How it's answered | P&L visible? |
|---|---|---|
| 1. Does the code find the pattern **you** mean? | Blind labelling ([[#5.1 Blind labelling\|§5.1]]) | **No** |
| 2. Does the pattern **make money**? | The [[#7. Pass or fail\|§7]] stats | Yes |

"Correct" in question 1 means **the bot followed the rules, and the rules match what you see**. It does not mean "the trade won": a perfect pattern can lose, and that's information for question 2, not a detector bug. Why this split matters, with examples: [[Honest Research Guide]].

### 5.1 Blind labelling
At M3, before any P&L has been seen.
1. Plot **30 random detections** from development data, plus **10 random rejected setups** (patterns cancelled by `reset`, `max_gap`, `entry_window`, the S/R filter or the stop guard). The rejected ones check the bot isn't throwing away patterns you'd take
2. **Blind:** each chart **ends at the entry bar**. Hills, trigger, S/R level, stop and target levels are drawn; candles after entry, the exit and the R are **not**. Hiding the R alone isn't enough: if you can see price fall after a short, you know the result
3. You label each one: real pattern / not a pattern, plus one line of why when it's "not"
4. If we agree on **≥ 80%**, the rules are frozen. If not, we fix the definition and label a **new** random 30 + 10 (re-using the same 30 would tune the rules to those 30 charts)
5. Changes made here are logged as `chart` and don't count as tries ([[#7.1 Research rules|§7.1]])

> [!important]
> We fix the definition by looking at the charts, not by looking at profits.

### 5.2 Annotation record
**The bot writes down what it did; the chart only draws that.** The chart never works out hills, levels or stops by itself. If it did, we'd be looking at what the plotting code thinks, not what the backtester did, and bugs hide in that gap.
- For **every setup** (traded, rejected or skipped because a trade was open), the bot writes an **annotation record**: status and reason, Hill 1 and Hill 2 (start, end, peak RSI, peak price), trigger bar, the S/R level used (price, source pivot / previous-day high, and the bar where the pivot was confirmed), target, stop and stop type, entry (time, bid, ask), exit (time, price, reason, decided by 10 s data?, gap fill?), R at S0–S3, MAE/MFE
- The renderer draws only these objects (shaded hills, lines, markers). New things the bot logs later (e.g. SMA-50 steps) get drawn without new chart logic
- Indicator values are saved from the run, or calculated on the full history and then cut. Calculating RSI on just a window around the trade gives different values (Wilder warm-up)

### 5.3 Chart views
Two views, both reading the same annotation record:
- **PNG per setup** (matplotlib): price panel (candles, hills shaded, S/R, target, stop, entry/exit arrows) over an RSI panel (70 / 68 / 50 / 40 lines). Used for [[#5.1 Blind labelling|§5.1]] and can be put straight into notes and the experiment log. Has the blind mode of [[#5.1 Blind labelling|§5.1]]
- **HTML trade browser** (TradingView's open-source Lightweight Charts library, saved locally so it works offline): next/previous trade, filters by year, side, exit reason, stop type, traded/rejected. A **10 s inset** for trades where the stop and target were in the same bar, or a stop was filled across a gap

### 5.4 Drawing rules
So that correct trades don't look wrong:
- **Bid and ask:** candles are bid (signals use bid). A short's stop and target trigger on the **ask**, so a faint ask high/low overlay and the spread at entry are always drawn. Without it, trades get "stopped by a candle that never touched the line"
- **Pivot lag:** an S/R line starts at the bar where the pivot was **confirmed** (pivot + `pivot_k`), not at the pivot itself. Otherwise the chart suggests the bot saw the level before it could have
- **Times in UTC**, days rolling at 22:00 UTC, the same as the backtest

### 5.5 Trade review after P&L
From M5 onwards, trade charts are still used to check fills and catch bugs, but:
- **Which trades are looked at is picked by rule, not by eye:** a random 20, **every** same-bar stop/target case, **every** gap fill, the 10 worst and 10 best trades, and a random 10 rejected setups
- A **bug fix** (the bot didn't do what the rules say) is logged as `fix` and doesn't count
- A **rule change** (the bot did what the rules say, but you'd rather it didn't) is logged as `P&L` and **counts as a try**, even if it "came from a chart"

## 6. Test design
**Data splits (by time, never shuffled)**
- **Development:** 2015 – 2021. Pick the timeframe and parameters here
- **Validation:** 2022 – 2023. Check that results hold up; small tweaks only
- **Holdout:** 2024 – 2026. Run **once**, at the end. This period is a strong gold uptrend, so it's a harsh test for a reversal strategy, and that's on purpose

**Timeframes to compare** (on development data only): M15, M30, H1. M5 only if costs leave room.

**Baselines (the strategy has to beat both)**
1. **Random entry:** same number of trades and the same exits, but random entry bars. Run 1,000 times. Answers: does the *entry* have an edge?
2. **1 hill:** enter on the first RSI cross back below 70. Answers: does waiting for the *second* hill add value?

**Metrics**
- Number of trades, win rate
- Average win/loss in R, expectancy in R, profit factor
- Max drawdown in R, longest losing streak
- t-stat of expectancy
- Results by year, by session (Asia/London/NY) and by side (long/short)
- How far trades went against and for us before closing (MAE/MFE)
- How each trade ended: S/R target / RSI exit / stop / time stop

## 7. Pass or fail
**Agreed before running.** All criteria are measured with **real spread + slippage scenario S2** ([[#4.1 Slippage scenarios|§4.1]]). The strategy is "real" only if **all** of these hold:
- [ ] ≥ 100 trades across development + validation, and ≥ 30 in the holdout
- [ ] Expectancy after costs ≥ +0.10R, with t-stat ≥ **the bar for the number of tries so far** ([[#7.1 Research rules|§7.1]]; 2.0 only for a first try) (development + validation)
- [ ] Profit factor ≥ 1.3
- [ ] Beats the random-entry baseline at the 95th percentile
- [ ] Beats the 1-hill baseline
- [ ] Positive in ≥ 60% of calendar years
- [ ] Holdout expectancy > 0
- [ ] Neighbouring parameter values are also positive (no isolated lucky spike)
- [ ] Still passes everything above at **2× spread** (with S2 slippage)
- [ ] Expectancy > 0 at slippage **S3**

If it fails → drop it or rethink it; **don't tune until it passes**.

### 7.1 Research rules
Trial and error is how research works; failing fast is good. The risk is specific: try enough variations on the same data and one will look good **by luck**. Each try is a lottery ticket. These rules keep the results honest. Every run is recorded in [[Experiment Log - RSI 2 Hills]]. Why each rule works, and what happens without it: [[Honest Research Guide]].

1. **Hypothesis first.** Write what you expect and why *before* running. It stops us explaining a lucky result afterwards
2. **Log every run, failures included.** Date, what changed, result. The number of tries matters as much as the best result
3. **The bar rises with the tries.** The t-stat needed for a pass depends on how many tries have been counted (rough Bonferroni correction):

| Tries counted | t-stat needed |
|---|---|
| 1 | 2.0 |
| 2–10 | 2.5 |
| 11–50 | 3.0 |
| over 50 | stop and rethink the idea |

   Be aware: the plan itself already uses about **28 tries** (3 timeframes + ~25 cells in the one-at-a-time sweep). So the realistic bar for the final answer is **t ≥ 3.0**. The plateau rule ([[#Parameters|§2]]) helps, but it doesn't remove the count
4. **Data roles are fixed.** Experiment freely on **development** (2015–2021) only. **Validation** (2022–2023) is for checking, small tweaks only. **Holdout** (2024–2026) is run **once**, at the end. Looking at it "just to see" uses it up, and then there's no honest test left
5. **Charts, not profits.** A change that comes from **blind** labelling ([[#5.1 Blind labelling|§5.1]]: before any P&L, outcome hidden) is free. A change that comes from "this made more money" is a try and counts under rule 3. So is a rule change made from trade charts once P&L has been seen ([[#5.5 Trade review after P&L|§5.5]]); only bug fixes stay free
6. **Failures stay in the log.** A failed variation is evidence about what doesn't work. Rows are never deleted

## 8. Account simulation
Only run after the strategy passes [[#7. Pass or fail|§7]].
- Starting balance $100, risk per trade 10% of $100 = $10 = 1% of the notional $1,000 account
- Uses the trade results at **S2** slippage
- **Known issue:** a stop of about 1 ATR on M30 was about **$13 per oz in 2026** (vs ~$2 in 2015). If 0.01 lot = 1 oz, the smallest trade already risks more than $10, so **most 2026 trades get skipped**. Decision: keep $10 for now and report **skipped trades by year**. Options to test later as variations: an account where 0.01 lot < 1 oz (micro/cent), a higher risk or balance, a smaller timeframe
- Lot sizing is constrained by the cost profile's minimum lot (0.01 at most retail brokers). Trades where 0.01 lot already risks more than the allowed amount are **skipped and counted**
- Report:
  - probability of losing 50% / 100% of the $100 (Monte Carlo on the trade results in R)
  - expected worst losing streak

## 9. Build steps
| #   | Step                                                                                     | Output                     |
| --- | ---------------------------------------------------------------------------------------- | -------------------------- |
| M0  | Sign off this spec + answer the open questions                                           | Frozen v0 rules. ✅ 2026-12-07 (all open questions closed) |
| M1  | Data pipeline: Dukascopy CSV export (by you) → clean → 10 s + M1 parquet per year → resample to the given timeframe | `data/`. 🟡 Per-year parquet built 2026-12-07; still to do: one loader that joins all years |
| M2  | Indicators + checking RSI against TradingView                                            | Tests pass. 🟡 RSI/ATR/SMA written, textbook tests pass; still to do: pivots, and a TradingView comparison (needs one RSI export from you) |
| M3  | Hill/pattern detector + annotation record ([[#5.2 Annotation record\|§5.2]]) + PNG renderer with blind mode ([[#5.3 Chart views\|§5.3]])   | 30 detections + 10 rejected setups, blind, for you to label ([[#5.1 Blind labelling\|§5.1]]) |
| M4  | Backtester: event-driven, 10 s fills, costs from the cost profile, R accounting           | Trade log CSV + annotation record for every setup + S0–S3 re-pricing + breakeven slippage + HTML trade browser ([[#5.3 Chart views\|§5.3]]) |
| M5  | Baseline run on development data, all 3 timeframes, plus both baselines                  | Report                     |
| M6  | One-at-a-time sweep + validation                                                         | Report                     |
| M7  | Holdout run (once) → decision                                                            | Go / No-go                 |
| →   | Phase 2: news filter from the economic calendar                                          | separate plan              |
| →   | Broker choice + anything that places trades (API, demo, live)                            | separate plan, only after a Go |

**Code layout (proposed)**
```
forex-bot/
  configs/rsi_2hills.yaml          # strategy params + cost profile + slippage scenarios
  scripts/build_bidask_10s.py      # Dukascopy bid+ask CSV -> 10 s + M1 parquet (exists)
  src/forex_bot/data.py            # load, clean, resample (exists)
  src/forex_bot/indicators.py      # RSI (Wilder), ATR, SMA (exist); pivots (to do)
  src/forex_bot/detector.py        # hill + pattern state machine
  src/forex_bot/backtest.py        # bar-by-bar engine, 10 s fills, costs
  src/forex_bot/report.py          # metrics, baselines, slippage scenarios, plots
  src/forex_bot/viz.py             # PNG per setup from the annotation record (blind mode for §5.1)
  scripts/build_trade_browser.py   # annotation record + bars -> one offline HTML trade browser
  tests/                           # indicator parity, synthetic-RSI detector tests
  data/ (gitignored)
```

## 10. Open questions
None right now.

> [!info] Answered questions and every decision, with dates: [[Backtest Plan - RSI 2 Hills - Meta]]
