---
type: guide
up: "[[Forex Bot MOC]]"
plan: "[[Backtest Plan - RSI 2 Hills]]"
tags:
  - bot
  - backtest
  - guide
created: 2026-12-08
updated: 2026-12-08
---
> [!abstract] Why each research rule in [[Backtest Plan - RSI 2 Hills]] exists
> How each rule protects the result, and what goes wrong without it. Runs are logged in [[Experiment Log - RSI 2 Hills]].

> [!warning] Numbers marked *illustration* are made up to show the mechanism; they are not results.

## The one idea behind all of it
A backtest doesn't fail because someone cheats. It fails because **every look at the data is a chance to fit to luck**, and our brains take that chance without asking. Twelve years of gold contain thousands of random wiggles. Look at them often enough, change the rules often enough, and some version of the rules will line up with the wiggles. It will look like an edge and it will vanish live.

Each rule below either **limits how many times we look**, **counts the looks we do take**, or **keeps a piece of data we've never looked at** for the final answer.

| Rule | Protects against |
|---|---|
| 1. Pass/fail agreed before running | Moving the goalposts |
| 2. Hypothesis first | Explaining any result after the fact |
| 3. Log every run, keep failures | Forgetting how many tries it took |
| 4. The bar rises with the tries | Winning the lottery and calling it skill |
| 5. Blind chart labelling | Profit quietly shaping the pattern definition |
| 6. Chart record, not recomputed | Checking the plotting code instead of the bot |
| 7. Trades to inspect picked by rule | Hunting for reasons only in losers |
| 8. Plateau, not peak | Choosing the one lucky parameter value |
| 9. Beat the baselines | An "edge" that comes from the market, not the pattern |
| 10. Realistic costs | An edge smaller than the spread |
| 11. No look-ahead | Using information the bot couldn't have had |
| 12. Enough trades | A good run of 20 trades |
| 13. Data roles fixed, holdout once | Having no honest test left |

---

## Before running

### 1. Agree pass/fail before running
- **Plan:** [[Backtest Plan - RSI 2 Hills#7. Pass or fail|§7]]
- **Rule:** the pass criteria are written and frozen before any P&L is seen.
- **Why it works:** a target set in advance can't bend toward the result.
- **If we skip it** *(illustration)*: the run comes back with profit factor 1.22. The plan said 1.3. "Well, 1.2 is fine for gold, the spread is wide." Next run, t-stat 1.8: "1.8 is close to 2." Every criterion slides toward whatever came out, and in the end anything passes. The bar only means something if it's fixed before you know what it has to clear.

### 2. Write the hypothesis first
- **Plan:** [[Backtest Plan - RSI 2 Hills#7.1 Research rules|§7.1]], rule 1
- **Rule:** before each run, write what you expect to change and why, in the log row.
- **Why it works:** a written prediction can be **wrong**. If it can't be wrong, it's not a test.
- **If we skip it** *(illustration)*: turning the S/R filter on raises expectancy, mostly in the London session. Afterwards: "of course, London is where the real levels get respected." If it had been better in New York, we'd have said "of course, NY has the volume." Any result gets a story. With the hypothesis written first, "S/R on → fewer trades, **higher win rate**, same average win", we can check it: if expectancy went up but win rate didn't move, the story was wrong and the gain is probably luck.

---

## While running

### 3. Log every run, keep the failures
- **Plan:** [[Backtest Plan - RSI 2 Hills#7.1 Research rules|§7.1]], rules 2 and 6
- **Rule:** every run gets a row, failures included. Rows are never deleted.
- **Why it works:** the number of tries is half of the result. "+0.20R after 1 try" and "+0.20R after 30 tries" are completely different claims.
- **If we skip it** *(illustration)*: 15 variations are run over two weekends; 14 lose, 1 makes +0.22R with t = 2.3. Only the winner gets written down. Three months later the note says "1 try, t 2.3, passes." It actually needed t ≥ 3.0. Also, a deleted failure ("S/R off doesn't work") gets tried again later as if new, and counted as try 1 again.

### 4. The bar rises with the tries
- **Plan:** [[Backtest Plan - RSI 2 Hills#7.1 Research rules|§7.1]], rule 3
- **Rule:** the t-stat needed for a pass goes 2.0 → 2.5 → 3.0 as tries add up; over 50 tries, stop and rethink.
- **Why it works:** suppose the pattern has **no edge at all**. With a t ≥ 2.0 bar, a single try still passes by luck about 2.3% of the time. That's fine for one try, but the chances add up:

| Tries, no real edge | Chance at least one passes t ≥ 2.0 by luck | … passes t ≥ 3.0 by luck |
|---|---|---|
| 1 | 2% | 0.1% |
| 10 | 21% | 1% |
| 28 (this plan) | **48%** | **4%** |

  *(Rough: it assumes the tries are independent. Neighbouring sweep cells are correlated, so the true numbers are somewhat lower, but the direction is the same.)*
- **If we skip it:** at 28 tries with the 2.0 bar, it's close to a coin flip whether a strategy with no edge "passes". That's why the plan's realistic bar is t ≥ 3.0.

---

## Charts

### 5. Blind chart labelling
- **Plan:** [[Backtest Plan - RSI 2 Hills#5.1 Blind labelling|§5.1]]
- **Rule:** when checking that the bot finds *your* pattern, each chart ends at the entry bar. No exit, no R, no candles after entry. A failed check is redone on a **new** random sample.
- **Why it works:** it splits two questions. "Is this the pattern I mean?" is answered by eye, without P&L. "Does the pattern make money?" is answered by the stats, once, with tries counted. Changes made in the blind step are free because profit can't have influenced them.
- **If we skip it** *(illustration)*: you're labelling 30 charts with results showing.
  - Trade A lost 1R. "Hill 2 is a bit far from Hill 1, that's not really my pattern."
  - Trade B won 2R with the same gap. "Looks fine."
  - You "fix the definition" by cutting `max_gap` from 20 to 12, which removes A and keeps B.

  That's curve fitting dressed up as a definition fix. It's logged as `chart`, so it counts as **zero tries**, and the backtest now looks better than the strategy is. Nobody cheated: the eye just goes easier on winners.
- **Why hiding the R isn't enough:** if the candles after entry are visible, you can see price fall after a short. You know the result without being told.
- **Why a new sample on a retry:** fixing the rules until the *same* 30 charts agree just tunes the rules to those 30 charts.

### 6. The chart draws what the bot recorded; it doesn't recompute
- **Plan:** [[Backtest Plan - RSI 2 Hills#5.2 Annotation record|§5.2]]
- **Rule:** the backtester writes an annotation record (hills, levels, stop, fills) for every setup; the chart draws only that.
- **Why it works:** you're checking the bot, not a second copy of the logic.
- **If we skip it** *(illustration)*: the plotting code finds swing highs as soon as they form; the backtester (correctly) waits `pivot_k` bars to confirm them. The charts show a neat resistance line touching Hill 2 on every trade, so you approve them. The bot actually used an older, different level on a third of them. Or the reverse: the bot has the bug and the chart, recomputed correctly, hides it.

### 7. Trades to inspect are picked by rule
- **Plan:** [[Backtest Plan - RSI 2 Hills#5.5 Trade review after P&L|§5.5]]
- **Rule:** after P&L is seen, look at a random 20, every same-bar stop/target case, every gap fill, the 10 worst and 10 best trades, and a random 10 rejected setups. A rule change made from these charts counts as a try; only bug fixes are free.
- **Why it works:** looking at winners and losers side by side stops you finding "patterns" that are in both.
- **If we skip it** *(illustration)*: you open only the 10 worst losers and notice 7 had a long Hill 2. New rule: skip long Hill 2s. But 6 of the 10 best winners had long Hill 2s too. The rule removed winners just as much, and it's a P&L-driven change logged as if it came from charts.

---

## Reading results

### 8. Pick parameters from a plateau, not the peak
- **Plan:** [[Backtest Plan - RSI 2 Hills#Parameters|§2 Parameters]], [[Backtest Plan - RSI 2 Hills#7. Pass or fail|§7]]
- **Rule:** a parameter value is only trusted if its neighbours are also good.
- **Why it works:** a real effect changes gradually as you nudge a parameter. Luck produces isolated spikes.
- **If we skip it** *(illustration)*:

| `entry_buf` | 0 | 2 | 5 |
|---|---|---|---|
| Spike | +0.02R | **+0.31R** | −0.04R |
| Plateau | +0.15R | +0.18R | +0.14R |

  The spike row has the better best cell, but why would 2 work and 0 and 5 not? Picking it means betting on the one cell luck favoured. The plateau row is less exciting and far more likely to hold up live.

### 9. Beat the baselines
- **Plan:** [[Backtest Plan - RSI 2 Hills#6. Test design|§6]]
- **Rule:** the strategy must beat **random entries** (same number of trades, same exits) and the **1-hill** version.
- **Why it works:** it separates the pattern's edge from everything else: the exits, the stop logic, the market's trend.
- **If we skip it** *(illustration)*: the strategy makes +0.15R. Random entries with the same exits make +0.14R. Almost all the "edge" comes from the exit rules or from the period, not from the 2-hill pattern. The RSI 40 exit might simply cut losers early. Without the baseline we'd credit the pattern. The 1-hill baseline asks the same about waiting for the second hill: if 1 hill makes +0.15R too, the second hill adds nothing except fewer trades.

### 10. Realistic costs
- **Plan:** [[Backtest Plan - RSI 2 Hills#4. Costs model|§4]]
- **Rule:** real spread at each fill, slippage scenario S2 for the pass, still positive at S3, still passing at 2× spread.
- **Why it works:** costs are subtracted from every trade, and they're largest relative to the moves exactly in the development years.
- **If we skip it** *(illustration)*: in 2015 the M30 spread was about 0.16 ATR. With a 0.5 ATR stop, the spread alone costs 0.16 ÷ 0.5 = **0.32R per trade**. A strategy showing +0.25R without costs is actually **−0.07R**. Tight stops make it worse: every halving of the stop doubles the cost in R.

### 11. No look-ahead
- **Plan:** [[Backtest Plan - RSI 2 Hills#2. Strategy spec v0|§2]] (closed bars, next-bar fills, pivot lag)
- **Rule:** decisions on closed bars only; fills at the next bar's open; a swing high only counts `pivot_k` bars after it formed; the previous-day high only after the day has closed.
- **Why it works:** the bot sees exactly what it would have seen live, nothing more.
- **If we skip it** *(illustration)*: the code counts a swing high as resistance on the bar it forms. Hill 2's high *is* that swing high, so the S/R filter passes at the exact top every time. The win rate jumps to 70%. Live, the level appears 5 bars later, after the move has started, and the edge disappears. Look-ahead bugs are the most common reason a backtest looks too good. **A result that looks too good is a reason to hunt for a bug, not to celebrate.**

### 12. Enough trades
- **Plan:** [[Backtest Plan - RSI 2 Hills#7. Pass or fail|§7]] (≥ 100 dev + validation, ≥ 30 holdout)
- **Rule:** no verdict on a small sample, however good it looks.
- **Why it works:** with few trades, one streak decides the result.
- **If we skip it** *(illustration)*: 20 trades, 12 wins at +1.5R, 8 losses at −1R → expectancy +0.50R, which looks great. Add one ordinary 7-loss streak and it becomes 27 trades at +0.11R. The t-stat already captures this. The trade minimum stops us arguing "but the expectancy is so high".

---

## The end

### 13. Data roles are fixed; the holdout is run once
- **Plan:** [[Backtest Plan - RSI 2 Hills#7.1 Research rules|§7.1]], rule 4
- **Rule:** experiment freely on development (2015–2021); validation (2022–2023) for checking with small tweaks; holdout (2024–2026) run **once**, at the end.
- **Why it works:** the holdout is the only data no decision has touched, so it's the only honest preview of live trading.
- **If we skip it** *(illustration)*: the holdout comes back at −0.05R. Looking closer, the losses are mostly shorts during the 2024–26 gold rally. So you add "no shorts while SMA-50 is rising" and rerun: +0.12R, pass. But the holdout has now shaped a rule, so it's development data. There is no untouched test left. The first months of **live trading** become the real holdout, paid for with real money.
- **"Just a quick look" counts too.** Seeing the holdout's results once, even without changing anything, influences every later decision.

---

## Quick check before trusting any result
- [ ] Was the pass/fail fixed before this run?
- [ ] Was the hypothesis written first, and did the result match the *mechanism* (win rate, trade count), not only the P&L?
- [ ] How many tries does the log show, and does the t-stat clear the bar for that number?
- [ ] Is the chosen parameter on a plateau?
- [ ] Does it beat random entry and 1 hill?
- [ ] Does it still pass at S2 and 2× spread, and stay positive at S3?
- [ ] If it looks surprisingly good: has look-ahead been ruled out?
- [ ] Has the holdout been kept untouched until now?
