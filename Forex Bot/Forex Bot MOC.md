---
type: moc
tags:
  - bot
  - moc
created: 2026-12-08
updated: 2026-12-08
---
> [!abstract] Forex Bot: map of the project
> Building a bot for XAUUSD in phases. Phase 1 asks one question: does the RSI 2 hills pattern have an edge after costs? Research only, no trading.

## Phase 1: RSI 2 hills (technical only)
| Note | What it holds |
|---|---|
| [[Backtest Plan - RSI 2 Hills]] | The spec: **current** rules only |
| [[Backtest Plan - RSI 2 Hills - Meta]] | History: every decision with its date, replaced decisions, answered questions |
| [[Experiment Log - RSI 2 Hills]] | Every backtest run, failures included, and the tries count |
| [[Honest Research Guide]] | Why each research rule exists, with examples |
| [[RSI 2 Mountains]] | The original pattern, from your own trading notes |

## Phase 2: news (later)
- [[Strategy Engine on News]]
- [[Bot News Crawler]]

## Outside the vault
- Code: `~/IdeaProjects/forex-bot`
- Data: `~/XAUUSD` (Dukascopy exports), built into `forex-bot/data/processed/duka/`

## Folders
```
Forex Bot/
  Forex Bot MOC.md        ← this map
  RSI 2 Hills/            ← Phase 1 working notes: plan + experiment log
  Meta/                   ← history: decisions, replaced decisions, answered questions
  Guides/                 ← how we work (research rules), not tied to one strategy
  Extras/                 ← Phase 2 news notes
```
- A new strategy gets its own folder next to `RSI 2 Hills/`; its Meta note goes in `Meta/`

## How notes are kept here
- **One job per note.** The plan says what's true **now**; its Meta note (in `Meta/`) says how we got there; the log records runs
- **Properties at the top** of each note: `type`, `up` (this map), and links to sibling notes
- **Links, not section numbers.** "§5.1" in a note is a clickable link to that heading
- **Callouts** for summaries (`abstract`), pointers (`info`), rules not to break (`important`) and caveats (`warning`)
- **History is never deleted.** A replaced decision is struck through in the Meta note, with a link to what replaced it
