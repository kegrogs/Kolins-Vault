---
type: system
area: trading
tags:
  - journal
  - process
---

# Journaling Process

## Notion databases
| Database | Purpose | Status |
|---|---|---|
| **Trading Journal - Claude** | One row per trade/day: profile, level taken, HTF PDA, BE level, target, result, notes, HTF/CTF/LTF/Dashboard screenshots | **Active**: the only place trades and no-trade days get logged |
| **HTF Failure Swing Tracking** | Tracking only: label, direction, level created off, supporting PDA (yes/no), PDA type, timeframes, chart. See [[HTF Failure Swings]] | Active |
| **Weekly Recap** | Taken trades with entry model, R, P/L, rules followed, issue, correction | Retired Dec 3, 2026 |

This vault mirrors the journal ([[Journal]]): one note per entry, screenshots embedded.

## Entry rules
- **Labels:** M/D/YY, with " 2", " 3" for extra same-day entries. Logged in date order; don't change the label format or sorting. Vault notes use `YYYY-MM-DD` (+ ` 2`, ` 3`).
- **Trade Type** on every entry: Trade Taken / Trade Missed / No Trade Day, decided from the context in the Notes, not a rigid rule or the title.
- **Notes** hold any issues seen and corrections to make, for reviews.
- **Missed setups** get a reason-not-taken line, so taken vs missed can be compared at recaps.
- **Premarket** (pre-9:30) ideas are tagged separately (DEMO/TAPE) and kept out of the "missed" count.
- Discretionary BE exits and eval-sized TPs go in Notes, not as an issue.
- PDA types include BPR; PWH/PDH are logged as levels taken, not PDAs or targets.

## Weekly recap routine
Sunday 8 PM: review the week's journal (taken vs missed, with reasons), then go through the HTF charts as they stand to build the week's game plan. Use [[Weekly Recap Template]]; recaps live in [[Weekly Recaps]].

See also: [[Trader Profile]] · [[00 Trading Home]]
