## SMA-50 exhaustion filter
- **Off in v0** (your call); added later as a variation, to see if it has an impact
- **Your idea:** a trend doesn't move in a straight line. The SMA-50 moves, goes flat or dips slightly while price moves sideways, then moves again. Each sideways stretch is a **step**. "4 up" = SMA-50 in an uptrend that has already had **4 steps**: the trend is tired, so it **allows a short**. "4 down" is the mirror, for longs
- **Mechanical version (draft numbers, checked on charts before it's switched on):** shown for an uptrend; a downtrend is the mirror
  - **SMA slope** = (SMA now − SMA `slope_len` bars ago) ÷ ATR. It's in ATR so "flat" means the same in 2015 and 2026
  - A bar is **moving up** if slope ≥ `flat_tol`. Anything below that (flat **or dipping**) is a **pause**
  - A **step** = at least `min_flat` pause bars in a row, with the SMA moving up before and after it
  - **Dip vs trend change:** the uptrend survives a dip as long as the SMA stays within `trend_break` × ATR of its highest value in this trend. If it falls further, the uptrend is over and the step count resets to 0
  - **Filter for shorts:** the uptrend has ≥ `n_steps` steps when the trigger fires. Longs: the mirror

| Param         | Draft default | Sweep later    |
| ------------- | ------------- | -------------- |
| `slope_len`   | 5 bars        | 3, 5, 10       |
| `flat_tol`    | 0.1 ATR       | 0.05, 0.1, 0.2 |
| `min_flat`    | 5 bars        | 3, 5, 10       |
| `n_steps`     | 4             | 2, 3, 4, 5     |
| `trend_break` | 1.0 ATR       | 0.5, 1.0, 2.0  |

- **Before using it:** plot 30 trends with the detected steps marked, and you check that the bot counts steps the way you do (same blind ≥ 80% rule as [[Backtest Plan - RSI 2 Hills#5.1 Blind labelling|§5.1]]). Fix the definition on charts, before looking at P&L
- Turning it on is a **try** under [[Backtest Plan - RSI 2 Hills#7.1 Research rules|§7.1]], and so is each sweep value

## Data notes
- One source: **Dukascopy ticks**, built into one 10-second bid/ask CSV per year, in UTC
- Known gaps: market holidays (Good Friday, some Christmas and New Year days); 2026 ends 2 Dec. On 31 Dec of 2018, 2019, 2020, 2021, 2024 and 2025 only 00:00–01:00 UTC exists, so about 21 trading hours are missing on each. Treat them like a holiday
- **Short days:** on most US holidays trading stops early, usually leaving a 3.5–5.5 hour hole until the 22:00–23:00 UTC reopen, or closing early into the weekend. Apart from holidays, two daily reopens were more than 30 minutes late: 9 Mar 2015 (1 hour) and 30 Jun 2015 (almost 3 hours)
- A 10 s bar exists only if a quote arrived in it, so quiet periods have no rows. Checked on every file: no duplicate or out-of-order times, no broken bars, ask always above bid
- Spread measured from the data (M30 bars, median):

| Year | Gold price | Spread $ | M30 ATR $ | Spread in ATR |
|---|---|---|---|---|
| 2015 | 1,168 | 0.31 | 1.89 | **0.16** |
| 2018 | 1,262 | 0.24 | 1.54 | 0.15 |
| 2020 | 1,773 | 0.40 | 3.79 | 0.11 |
| 2023 | 1,945 | 0.33 | 2.81 | 0.12 |
| 2025 | 3,344 | 0.58 | 7.06 | 0.08 |
| 2026 | 4,411 | 0.66 | 13.03 | **0.05** |

  Relative to the size of moves, spread in the development years is **about 3× what it is in 2026**. Costs matter most exactly where we tune. Spread is widest just after the daily reopen: in the 22:00 UTC hour it's 1.3–2.8× the 19:00 level depending on the year, and still 1.1–1.6× at 23:00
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

## Costs notes
- **Spread:** the **real spread at the moment of each fill**, from the 10 s data. Must still pass at **2× spread** (run at slippage S2, not stacked with S3). Dukascopy's spread is a stand-in for the broker's; the 2× test covers the difference
- **Commission:** profile value, 0 in the generic profile. Raw-spread accounts usually charge one; it goes in here when the broker is known
- Gap example: short, stop 4,420, news jumps price from 4,415 to 4,424 → fill at 4,424, not 4,420. This is fill realism, not broker slippage
- **Limit of 10 s data:** the order of prices inside one 10 s bar is still unknown. That leftover uncertainty is small

## Slippage notes
Per-broker gold slippage numbers mostly don't exist in public. Saxo publishes monthly gold figures; FXCM publishes figures for all instruments together; Pepperstone, XM and IC Markets only publish speed claims. So the matrix is built from **scenarios**, not brokers. Slippage is always against us, in ATR, because it comes from price moving while the order travels.

| Scenario | Based on |
|---|---|
| S0 Zero | Upper bound, information only |
| S1 Good | Saxo gold, Jul–Oct 2026: market orders ≈ 0 net, stops slip in ~75% of cases by ~6 pips net (Saxo doesn't state its gold pip size, so this is a rough guide) |
| S2 Typical | 2026 1-second data (no longer kept): price moves a median 0.02–0.03 ATR in the 1–2 s after a bar opens. The 10 s files fit this: a median 0.04 ATR over the first 10 s of an M30 bar, about the same every year 2015–2026 |
| S3 Bad | Same 1-second data, the worst 1 bar in 10 (≈0.08–0.10 ATR); news, slow broker, dealing desk. In the 10 s files the worst 1 in 10 is 0.13–0.16 ATR over the first 10 s |

**1. One run covers every scenario.** Entries come from RSI on closed bars; exits from RSI, price touching the stop/target, or the time limit. None of these depend on *our* fill price, so slippage never changes which trades happen or when they exit. The backtest runs **once**; each scenario re-prices the trade log:
> R in a scenario = base R − (entry slippage + exit slippage for how the trade closed) ÷ stop distance (all in ATR)

| Example (stop 1.0 ATR away) | Base | Slippage at S2 | S2 result |
|---|---|---|---|
| Stopped out | −1.00R | 0.03 + 0.05 = 0.08 | −1.08R |
| Won via RSI exit | +1.50R | 0.03 + 0.03 = 0.06 | +1.44R |
| Won via limit target | +2.00R | 0.03 + 0 = 0.03 | +1.97R |

This is exact, not an estimate: one-position-at-a-time and lot sizing (based on the planned stop) don't change either. Any new scenario later costs seconds, not a re-run.

**2. Breakeven slippage.** The report gives the slippage (S2's shape, scaled up or down) at which expectancy falls to **+0.10R** and to **0**, overall and **by year**. Illustration with made-up numbers: expectancy +0.25R with no slippage, ~2 slippable fills per trade and a 1 ATR stop → each 0.01 ATR of slippage costs 0.02R → hits +0.10R at 0.075 ATR (≈ $1.00 per fill in 2026), and 0 at 0.125 ATR. A broker that slips $0.20 leaves plenty of margin; one that slips $0.90 means the edge is fragile. This is the one number to compare a real broker against later.

**3. Pass rule.** [[Backtest Plan - RSI 2 Hills#7. Pass or fail|§7]] must hold at **S2** (the normal case). Expectancy must stay **> 0 at S3** (stress: slow broker, news fills; we don't ask for the full pass there, only that it doesn't lose money). S0 always flatters the strategy, so it's reported but never used for a decision. The 2× spread test runs at S2, so worst cases aren't stacked.

**4. When a broker is chosen.** Measure its real slippage (a demo account logging requested vs filled prices) and pick the matching row. That needs trade placement, so it belongs to the separate execution plan, not this one

## What the bot records
- For **every setup** (traded, rejected or skipped because a trade was open), the bot writes an **annotation record**: status and reason, Hill 1 and Hill 2 (start, end, peak RSI, peak price), trigger bar, the S/R line used (price, and the bar where all its levels were known), every resistance and support known at the setup's last bar with the line it is merged into (for the S/R check of [[Backtest Plan - RSI 2 Hills#5.1 Blind labelling|§5.1]]), target, stop and stop type, entry (time, bid, ask), exit (time, price, reason, decided by 10 s data?, gap fill?), R at S0–S3, MAE/MFE
- The renderer draws only these objects (shaded hills, lines, markers). New things the bot logs later (e.g. SMA-50 steps) get drawn without new chart logic
- Indicator values are saved from the run, or calculated on the full history and then cut. Calculating RSI on just a window around the trade gives different values (Wilder warm-up)

## Chart views
Two views, both reading the same annotation record:
- **PNG per setup** (matplotlib): price panel (candles, hills shaded, S/R, target, stop, entry/exit arrows) over an RSI panel (70 / 68 / 50 / 40 lines). Used for [[Backtest Plan - RSI 2 Hills#5.1 Blind labelling|§5.1]] and can be put straight into notes and the experiment log. Has the blind mode of [[Backtest Plan - RSI 2 Hills#5.1 Blind labelling|§5.1]]
- **HTML trade browser** (TradingView's open-source Lightweight Charts library, saved locally so it works offline): next/previous trade, filters by year, side, exit reason, stop type, traded/rejected. A **10 s inset** for trades where the stop and target were in the same bar, or a stop was filled across a gap

## Drawing rules
So that correct trades don't look wrong:
- **Bid and ask:** candles are bid (signals use bid). A short's stop and target trigger on the **ask**, so a faint ask high/low overlay and the spread at entry are always drawn. Without it, trades get "stopped by a candle that never touched the line"
- **Pivot lag:** an S/R line is solid only from the bar where the last of its levels was **confirmed** (pivot + `pivot_k`), and dotted before that. Otherwise the chart suggests the bot saw the level before it could have
- **Times in UTC**, days rolling at 22:00 UTC, the same as the backtest

## Account simulation
Only run after the strategy passes [[Backtest Plan - RSI 2 Hills#7. Pass or fail|§7]].
- Starting balance $100, risk per trade 10% of $100 = $10 = 1% of the notional $1,000 account
- Uses the trade results at **S2** slippage
- **Known issue:** a stop of about 1 ATR on M30 was about **$13 per oz in 2026** (vs ~$2 in 2015). If 0.01 lot = 1 oz, the smallest trade already risks more than $10, so **most 2026 trades get skipped**. Decision: keep $10 for now and report **skipped trades by year**. Options to test later as variations: an account where 0.01 lot < 1 oz (micro/cent), a higher risk or balance, a smaller timeframe
- Lot sizing is constrained by the cost profile's minimum lot (0.01 at most retail brokers). Trades where 0.01 lot already risks more than the allowed amount are **skipped and counted**
- Report:
  - probability of losing 50% / 100% of the $100 (Monte Carlo on the trade results in R)
  - expected worst losing streak

## Code layout
```
forex-bot/
  configs/rsi_2hills.yaml          # strategy params + cost profile + slippage scenarios
  scripts/build_from_jforex_ticks.py  # Dukascopy ticks -> one 10 s CSV per year (exists)
  src/forex_bot/data.py            # load and check the yearly files, resample bid + ask (exists)
  src/forex_bot/indicators.py      # RSI (Wilder), ATR, SMA, pivots, previous-day levels (exist)
  src/forex_bot/detector.py        # hill + pattern state machine
  src/forex_bot/backtest.py        # bar-by-bar engine, 10 s fills, costs
  src/forex_bot/report.py          # metrics, baselines, slippage scenarios, plots
  src/forex_bot/viz.py             # PNG per setup from the annotation record (blind mode for §5.1)
  scripts/build_trade_browser.py   # annotation record + bars -> one offline HTML trade browser
  tests/                           # indicator parity, synthetic-RSI detector tests
  data/ (gitignored)
```
