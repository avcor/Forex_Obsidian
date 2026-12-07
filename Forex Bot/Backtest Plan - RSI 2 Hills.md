---
tags:
  - bot
  - backtest
  - plan
status: v0-agreed
---
> Phase 1 plan: backtest [[RSI 2 Mountains]] (now **2 hills**) on technicals only. News comes later, see [[Strategy Engine on News]].
> Goal: a yes/no answer to "does this pattern have an edge on XAUUSD after costs?"
> This plan is **research only**: it tests the strategy and nothing else. No order placement, no broker connection. The broker is just a **cost profile** (a block of numbers in the config).

## 1. Scope
**In**
- XAUUSD only (EURUSD later, as a robustness check)
- Timeframe is an input: the bot resamples M1 data to whatever timeframe it's given
- Technical rules only. Same rules for long and short (mirror image)
- Costs from a **broker-neutral cost profile**: spread, slippage, commission, swap. Changing broker = changing the profile, no code change

**Out (not part of this plan)**
- News, sentiment, volume, regime filters
- Machine learning / "training"
- **Anything that places a trade**: order placement, broker APIs (XM, Pepperstone or any other), MT5, demo or live trading
- **Choosing the broker.** Pepperstone is the front-runner (because of its API), but it's decided later and doesn't change this test

## 2. Strategy spec v0 (mechanical)
Below is the **short** setup; the long setup is the mirror (30 ↔ 70, 40 ↔ 60, support ↔ resistance).
All decisions are made on **closed bars only** and fills happen on the **next bar's open**, so the bot never sees the future.

### Indicators (on the chosen timeframe)
- RSI(14), Wilder smoothing. Must match TradingView's values
- ATR(14)
- SMA(50), used only by the optional filter

### Hill
- A **hill** is an unbroken run of closed bars with RSI > `ob` (70)
- Each hill records: start bar, end bar, peak RSI, and the highest price high inside it

### Pattern: 2 hills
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
- Optional; **off** in the baseline
- Definition still pending (see Open questions)

### Exits (whichever hits first)
1. **RSI exit (main exit):** a bar closes with RSI ≤ `rsi_exit` (40) → close at the next bar's open, **whatever the price**. Trades are taken even when there's no S/R target. How a live bot would carry out this exit is out of scope
2. **S/R target (only if one exists):** the nearest **support** below the entry that's at least `min_tp_atr × ATR` away. Placed as a limit order

### Stop loss
A stop is still needed: without one, a trade's loss has no limit, so 1R can't be defined and the results can't be compared.
- **If there's an S/R target:** stop distance = **0.5 × distance to the target** (your 2:1 rule)
- **If there's no S/R target:** stop = Hill 2's price high + `sl_atr` × ATR (0.5)
- Every trade is tagged with which stop it used, and results are reported **separately for each stop type**
- Guard: if the stop distance is < `min_sl_atr × ATR` or < 3 × spread → **no trade** (too tight, it would just get hit by noise)
- Variant to test later: the Hill 2 stop on every trade

### Time stop
- Exit at the close if neither stop nor target is hit within `max_hold` bars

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

> Rule: we pick parameters from a **plateau** (where the neighbours are also good), never from the single best cell. That's 14 parameters, so the sweep is **one parameter at a time around the defaults**, not a full grid.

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
- **Spread:** the **real spread at the moment of each fill**, from the 10 s data (supersedes the constant-spread decision of 2026-12-02). Must still pass at **2× spread** (run at slippage S2, not stacked with S3). Dukascopy's spread is a stand-in for the broker's; the 2× test covers the difference
- **Commission:** profile value, 0 in the generic profile. Raw-spread accounts usually charge one; it goes in here when the broker is known
- **Slippage:** the scenario table below (§4.1), agreed 2026-12-07
- **Gaps (not optional):** if price gaps through a stop → fill at the price after the gap, not at the stop price. With 10 s data we find the first 10 s bar where the stop was crossed (on the **ask** for shorts, the **bid** for longs). If that bar *opened* beyond the stop, price jumped → fill at its open. Otherwise fill at the stop. Scenario slippage is added on top in both cases. Example: short, stop 4,420, news jumps price from 4,415 to 4,424 → fill at 4,424, not 4,420. This is fill realism, not broker slippage, so it stays whatever we decide about slippage
- **Stop and target in the same bar:** see §2 Trade management (10 s data decides; the old "stop first" rule is run as a check)
- **Limit of 10 s data:** the order of prices inside one 10 s bar is still unknown. That leftover uncertainty is small
- **Swap:** profile value, 0 in the generic profile. Report how many trades are held past rollover; if it's a large share, add a swap estimate before the holdout
- **Bid and ask:** shorts sell at the bid and buy back at the ask; longs the opposite. Signals and indicators use bid prices. A limit target only fills if the ask (shorts) or bid (longs) reaches it

### 4.1 Slippage scenarios (agreed 2026-12-07)
Per-broker gold slippage numbers mostly don't exist in public. Saxo publishes monthly gold figures; FXCM publishes figures for all instruments together; Pepperstone, XM and IC Markets only publish speed claims. So the matrix is built from **scenarios**, not brokers. Slippage is always against us, in ATR, because it comes from price moving while the order travels.

| Scenario | Entry (market) | RSI / time exit (market) | Stop | Limit target | Based on |
|---|---|---|---|---|---|
| S0 Zero | 0 | 0 | 0 | 0 | Upper bound, information only |
| S1 Good | 0.01 | 0.01 | 0.03 | 0 | Saxo gold, Jul–Oct 2026: market orders ≈ 0 net, stops slip in ~75% of cases by ~6 pips net |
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

**3. Pass rule.** §7 must hold at **S2** (the normal case). Expectancy must stay **> 0 at S3** (stress: slow broker, news fills; we don't ask for the full pass there, only that it doesn't lose money). S0 always flatters the strategy, so it's reported but never used for a decision. The 2× spread test runs at S2, so worst cases aren't stacked.

- **When a broker is chosen:** measure its real slippage (a demo account logging requested vs filled prices) and pick the matching row. That needs trade placement, so it belongs to the separate execution plan, not this one

## 5. How the examples are used
Your screenshots aren't test data; they're there so we read the pattern the same way. After the detector is built:
1. Plot **30 random detections** (price + RSI, with the hills marked)
2. You label each one: real pattern / not a pattern
3. If we agree on **≥ 80%**, the rules are frozen. If not, we fix the definition, **before** looking at any P&L

> Important: we fix the definition by looking at the charts, not by looking at profits.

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

## 7. Pass / fail (agree BEFORE running)
The strategy is "real" only if **all** of these hold:
All criteria are measured with **real spread + slippage scenario S2** (§4.1). Extra checks: expectancy > 0 at **S3**, and the full pass still holds at **2× spread**.
- [ ] ≥ 100 trades across development + validation, and ≥ 30 in the holdout
- [ ] Expectancy after costs ≥ +0.10R, with t-stat ≥ 2 (development + validation)
- [ ] Profit factor ≥ 1.3
- [ ] Beats the random-entry baseline at the 95th percentile
- [ ] Beats the 1-hill baseline
- [ ] Positive in ≥ 60% of calendar years
- [ ] Holdout expectancy > 0
- [ ] Neighbouring parameter values are also positive (no isolated lucky spike)

If it fails → drop it or rethink it; **don't tune until it passes**.

## 8. Account simulation (after it passes)
- Starting balance $100, risk per trade 10% of $100 = $10 = 1% of the notional $1,000 account
- Lot sizing is constrained by the cost profile's minimum lot (0.01 at most retail brokers). Trades where 0.01 lot already risks more than the allowed amount are **skipped and counted**
- Report:
  - probability of losing 50% / 100% of the $100 (Monte Carlo on the trade results in R)
  - expected worst losing streak

## 9. Build steps
| #   | Step                                                                                     | Output                     |
| --- | ---------------------------------------------------------------------------------------- | -------------------------- |
| M0  | Sign off this spec + answer the open questions                                           | Frozen v0 rules            |
| M1  | Data pipeline: Dukascopy download → clean → M1 parquet → resample to the given timeframe | `data/`                    |
| M2  | Indicators + checking RSI against TradingView                                            | Tests pass                 |
| M3  | Hill/pattern detector + chart plots                                                      | 30 charts for you to label |
| M4  | Backtester: event-driven, costs from the cost profile, R accounting                      | Trade log CSV              |
| M5  | Baseline run on development data, all 3 timeframes, plus both baselines                  | Report                     |
| M6  | One-at-a-time sweep + validation                                                         | Report                     |
| M7  | Holdout run (once) → decision                                                            | Go / No-go                 |
| →   | Phase 2: news filter from the economic calendar                                          | separate plan              |
| →   | Broker choice + anything that places trades (API, demo, live)                            | separate plan, only after a Go |

**Code layout (proposed)**
```
forex-bot/
  configs/rsi_2hills.yaml     # all params above
  src/data.py                 # download, clean, resample
  src/indicators.py           # RSI (Wilder), ATR, SMA, pivots
  src/detector.py             # hill + pattern state machine
  src/backtest.py             # bar-by-bar engine, fills, costs
  src/report.py               # metrics, baselines, plots
  tests/                      # indicator parity, synthetic-RSI detector tests
  data/ (gitignored)
```

## 10. Decisions
| Date       | Decision                                                                                                                                       |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| 2026-11-29 | The RSI 40/60 exit closes the trade whatever the price; trades are allowed without an S/R target. How a live bot carries out this exit → later |
| 2026-11-29 | Code lives in a separate repo: `~/IdeaProjects/forex-bot`                                                                                      |
| 2026-11-29 | ~~Account: XM Ultra Low, 0.01 lots~~ (superseded 2026-12-07)                                                                                   |
| 2026-11-29 | Pass criteria (§7) and parameter defaults accepted as-is; to be researched later                                                               |
| 2026-12-01 | (superseded 2026-12-07) Research data = **M1 bid + ask OHLC** (Dukascopy). 1-second data isn't needed; the 2026 1s set is kept only to check fills (M1 vs 1s give the same trades). 2026 is **holdout**: used for counting setups and costs only, never for tuning |
| 2026-12-01 | (superseded 2026-12-07) Dukascopy blocks automated downloads (bot protection). History comes from **HistData.com M1, bid only**. Its timestamps follow New York local time *with* daylight saving (not fixed EST as its docs say). Spread is modelled from the Dukascopy 2026 1s data by hour of day; the strategy must still pass at **2× spread** |
| 2026-12-02 | (superseded 2026-12-07) **v0 cost model = constant XM average spread** (no per-bar spread). 2026 data shows entries don't happen at wider-than-normal spreads (M30: median $0.68 at entries vs $0.68 overall). For old years, run **two versions**: (a) flat $ spread, (b) spread scaled to the gold price. Passes both → spread doesn't decide anything, no more data needed. Passes only (b) → get real spread samples for old years |
| 2026-12-07 | **Broker not decided** (XM dropped as a given; Pepperstone is the front-runner because of its API). The broker is only a cost profile in this plan |
| 2026-12-07 | **This plan only tests the strategy.** No trade placement, broker API, MT5, demo or live code. That's a separate plan, only after a Go at M7 |
| 2026-12-07 | **Data = Dukascopy 10 s bid + ask, 2015-01-01 → 2026-12-02** (supplied by you, in `~/XAUUSD`). Spread is now the **real spread at each fill**, for every year. The HistData and constant-spread decisions above no longer apply. 2026 is still holdout |
| 2026-12-07 | **Slippage = 4 scenarios in ATR** (S0 zero / S1 good / S2 typical / S3 bad, §4.1). Backtest runs once; scenarios re-price the trade log. **Pass at S2, expectancy > 0 at S3**; 2× spread test at S2. Report breakeven slippage overall and by year |
| 2026-12-07 | **Fills use the 10 s data:** stop gaps filled at the price after the jump; stop-vs-target in the same bar decided by 10 s order ("stop first" only inside one 10 s bar). The old "always stop first" rule is run as a check |

## 11. Open questions
1. **SMA-50 "exhausted (4 up or down)"**: which one? (Doesn't block anything: it's off in the baseline)
	- (a) 4+ closes in a row above SMA-50
	- (b) SMA-50 sloping up for 4+ bars
	- (c) price is ≥ N × ATR away from SMA-50
Answer - SMA-50 exhausted is just a term, I use to represent the fall of the SMA in a up or down trend. For example when SMA goes down it does not go down like straight line, it falls then line go somewhat straight then it falls again then after price stabilises. I am counting how many straight line (price sideways). 4 up means SMA is up trend, and there are 4 sideways price movement. 
Note - For first iteration I do not want it to be included, but we can add it later so that we can if it has impact or not. 
2. ~~**Mac + MT5:**~~ Closed 2026-12-07: no trading platform in this plan. Original question: the official `MetaTrader5` Python package is **Windows-only**. For the XM check we can export CSVs from the MT5 terminal. For the demo (Phase 5) we'll need a Windows VM/VPS or a different route.
Answer - We are not relying on MetaTrader or widows, thats an engineering thing. Our software should be able to run on any machine (mostly linux - servers are on this thats why). Account  XM.
3. ~~**Slippage: in or out, and how much?**~~ Closed 2026-12-07: in, as the 4 scenarios in §4.1, with the pass rule "pass at S2, positive at S3". See Decisions.
