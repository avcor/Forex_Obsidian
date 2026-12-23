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
- **Spec v0 frozen** (M0). → [[Backtest Plan - RSI 2 Hills#9. Build steps|§9]]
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

### 2026-12-18
- **The plan holds only what's needed to run and judge the test.** Reasons, examples and build details moved to [[Backtest Plan - RSI 2 Hills - Details]]. No rule, number or pass criterion changed. → [[Backtest Plan - RSI 2 Hills]]

### 2026-12-19
- **M5 added to the development timeframes** (was "only if costs leave room"); it counts as one more try, about 29 in total. Spread is a much bigger share of an M5 trade in 2015–2021 than in 2026, so every timeframe is reported before and after costs: that shows whether a fail comes from the pattern or from the costs. Pass or fail still uses after costs. → [[Backtest Plan - RSI 2 Hills#6. Test design|§6]]
- **Data is Dukascopy only**, one 10-second file per year. Days it doesn't have stay missing, on your call. → [[Backtest Plan - RSI 2 Hills - Details#Data notes|Data notes]]

### 2026-12-20
- **Equal highs:** when neighbouring bars share the same high, the first one is the swing high, so a flat top gives one level, not several. Swing lows are the mirror. The plan didn't cover this case. → [[Backtest Plan - RSI 2 Hills#S/R filter|S/R filter]]
- **Engineering guidelines** live in the code repo (`CLAUDE.md` and `CONTRIBUTING.md`). Commit titles are `[CU-<ClickUp ID>] - Name`, and each message carries the task link. → [[Backtest Plan - RSI 2 Hills#9. Build steps|§9]]

### 2026-12-21
- **Counting bars for `max_gap` and `entry_window`:** a hill ends on the bar that closes back at or below 70, and both windows count from that bar. Hill 2 may start up to 20 bars after it (at most 20 bars between the hills), and the entry may be that bar or one of the 3 after it. Read from the earlier plan wording ("Hill 1 ends (RSI closes back ≤ 70), then Hill 2 starts within `max_gap` bars") and the config. → [[Backtest Plan - RSI 2 Hills#2-hill pattern|2-hill pattern]], [[Backtest Plan - RSI 2 Hills#Entry|Entry]]
- **A hill can be used twice:** each hill pairs with the one before it, so after hills 1+2 give a signal, hills 2+3 can give another; one position at a time still applies. If hill 3 starts before hills 1+2 gave a signal, the signal belongs to hills 2+3. → [[Backtest Plan - RSI 2 Hills#2-hill pattern|2-hill pattern]]
- **Cancelled patterns are recorded:** every pair of hills in a row is a setup with one outcome: signal, `max_gap`, `reset`, `entry_window` (no signal in time) or third hill (replaced by hills 2+3). When both `max_gap` and `reset` apply, it counts as `max_gap`. Each is stored at the bar where its outcome is known. → [[Backtest Plan - RSI 2 Hills#5.2 Annotation record|§5.2]]
- **S/R is checked on the signal bar**, on your call: that bar's ATR sets the tolerance, the `sr_lookback` bars count back from it (the signal bar is the last of them), a swing high counts only if it is confirmed by then, and "the previous day" is the one before the signal bar's day. → [[Backtest Plan - RSI 2 Hills#S/R filter|S/R filter]]
- **"Within" means either side**, on your call: Hill 2's high may stop up to `sr_tol` × ATR short of the level or poke up to that far past it. → [[Backtest Plan - RSI 2 Hills#S/R filter|S/R filter]]
- **Hill 2's own top is not its resistance**, on your call: a swing high counts only if its bar is before Hill 2 started. Otherwise Hill 2's top, confirmed `pivot_k` bars later, would make the filter pass on itself. Hill 1's top still counts, so a double top passes. → [[Backtest Plan - RSI 2 Hills#S/R filter|S/R filter]]
- **The previous day's high always counts**, on your call, even when Hill 2 runs across 22:00 UTC and made that high itself. → [[Backtest Plan - RSI 2 Hills#S/R filter|S/R filter]]
- **A signal that fails S/R is recorded** as outcome `sr`, read from the earlier plan wording that listed "the S/R filter" among the reasons a setup is rejected. The nearest level is the one recorded. With the filter off, signals are kept and the level is still recorded, so both runs come from one record. → [[Backtest Plan - RSI 2 Hills#5.2 Annotation record|§5.2]]
- **You check S/R before the pattern**, on your call: on each §5.1 chart you first check that the resistance and support levels are created properly, then label the RSI 2 Hills pattern, both on the same chart. So each chart shows every level the bot knew at its last bar, not only the one it used. → [[Backtest Plan - RSI 2 Hills#5.1 Blind labelling|§5.1]]

### 2026-12-23
- **First blind check failed: 29 of 40 (72%), 32 needed.** The bot gave 9 signals you rejected, all with a hill that barely crossed 70 (30 for a long), and rejected 2 you accepted. The changes below come from your labels, before any P&L, so they don't count as tries. → [[Backtest Plan - RSI 2 Hills#5.1 Blind labelling|§5.1]]
- **Hill size:** both hills must peak at RSI ≥ 71 (≤ 29 for a long), `peak_buf` = 1. Outcome `small_hill`, checked after `max_gap` and `reset`. A hill that is too small is still a hill: it pairs with its neighbours, and a new one still ends the wait for a signal. → [[Backtest Plan - RSI 2 Hills#2-hill pattern|2-hill pattern]]
- **`max_gap` is 24 bars** (was 20): you accepted 24 and rejected 46. → [[Backtest Plan - RSI 2 Hills#2-hill pattern|2-hill pattern]]
- **The dip limit (`reset`) stays 50.** 60 was considered after chart 12, but 50 already rejects that chart, and 60 would reject four charts you accepted. → [[Backtest Plan - RSI 2 Hills#2-hill pattern|2-hill pattern]]
- **Close levels become one line** (`sr_merge` = 1 ATR), at their average price, resistance and support together. A line counts for a short only if it has a resistance in it. On the 11 charts where you drew lines, this gives about 9 lines (you drew about 6) and finds 55 of your 63. → [[Backtest Plan - RSI 2 Hills#S/R filter|S/R filter]]
- **`sr_tol` is 1 ATR** (was 0.5), on your call. Of the 23 charts you accepted, 22 have Hill 2 that close to a line. → [[Backtest Plan - RSI 2 Hills#S/R filter|S/R filter]]
- **S/R stays a switch**, on your call: the filter is on, and can be turned off to test the strategy without it. → [[Backtest Plan - RSI 2 Hills#S/R filter|S/R filter]]
- **Tries:** `peak_buf` and `sr_merge` join the parameter sweep, so the plan uses about 33 tries (was 29). The t-stat needed doesn't change. → [[Backtest Plan - RSI 2 Hills#7.1 Research rules|§7.1]]
- **Second blind check passed: 37 of 40 (92%), so the rules are frozen.** 40 new random charts, none from the first round. You accepted all 30 signals and the S/R lines on every chart. The 3 the bot rejected and you accepted: one hill at RSI 29.6 (`small_hill`) and two with Hill 2 too far from a line (`sr`). No rule was changed for them. → [[Backtest Plan - RSI 2 Hills#5.1 Blind labelling|§5.1]]
- **Hill size is only lightly tested by that check:** one of the 40 charts had a hill that was too small, and the 7 you rejected all had hills 44 or more bars apart. The `peak_buf` sweep (70, 71, 72) is the real test. → [[Backtest Plan - RSI 2 Hills#Parameters|Parameters]]
