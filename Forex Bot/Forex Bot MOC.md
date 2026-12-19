## Phase 1: RSI 2 hills (technical only)
| Note | What it holds |
|---|---|
| [[Backtest Plan - RSI 2 Hills]] | The spec: **current** rules only |
| [[Backtest Plan - RSI 2 Hills - Details]] | Background: reasons, examples, build details |
| [[Sprint Plan - RSI 2 Hills]] | **What to do next**: sprints, tasks, who does what |
| [[Backtest Plan - RSI 2 Hills - Meta]] | History: every decision with its date |
| [[Experiment Log - RSI 2 Hills]] | Every backtest run, failures included, and the tries count |
| [[Honest Research Guide]] | Why each research rule exists, with examples |
| [[RSI 2 Mountains]] | The original pattern, from your own trading notes |

## Phase 2: news (later)
- [[Strategy Engine on News]]
- [[Bot News Crawler]]

## Outside the vault
- Code: `~/IdeaProjects/forex-bot`
- Data: `~/XAUUSD`, one 10-second bid/ask CSV per year (Dukascopy)

## Folders
```
Forex Bot/
  Forex Bot MOC.md        ← this map
  RSI 2 Hills/            ← Phase 1 working notes: plan, details, sprint plan, experiment log
  Meta/                   ← history: decisions with dates
  Guides/                 ← how we work (research rules), not tied to one strategy
  Extras/                 ← Phase 2 news notes
```
- A new strategy gets its own folder next to `RSI 2 Hills/`; its Meta note goes in `Meta/`

## How notes are kept here
- **One job per note.** The plan says what's true **now**; its Meta note (in `Meta/`) says how we got there; the log records runs
- **Links, not section numbers.** "§5.1" in a note is a clickable link to that heading
- **History is never deleted.** A replaced decision is struck through in the Meta note, with a link to what replaced it
