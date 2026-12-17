---
type: note
area: trading
tags:
  - "model"
  - "test"
  - "ttrades"
---

# TTrades vs Kolin

Full notes: [[TTrades Concept Library|TTrades Concept Library]] (28 sections, 22 candidate rules). Differences are **tests, not rule changes**.

**The model in brief:** get bias from an HTF C2/C3 closure at a POI, confirm with a CISD on the paired LTF (1h→5m, 4h→15m), let the next HTF candle's wick form, enter with the stop on that wick, target untaken highs/lows of prior HTF candles (2R minimum).

| Topic | TTrades | Kolin |
|---|---|---|
| Entry B trigger | Close through the open of the opposing-candle series | Close through the last failure-swing high/low → [[Entry Model]] |
| Bias trigger | 1h candle closure itself | 1h PDA respect + 15m levels → [[Bias and Levels]] |
| EQ | EQ of the specific HTF swing candle | Previous-day EQ |
| SMT | Both directions, plus continuation SMT and PSP | Longs only → [[Confluence]] |
| Session profiles | Reversal must happen at an HTF PD array; extra S&D flag when London made most of the daily range | Swept extreme in a PDA is wanted, not coded → [[Session Profiles]] |
| Trade management | Partials and structure trail; Unicorn uses no BE | BE at Midnight → [[Targets and Breakeven]] |
| Time | NY kill zone from 8:30; skips Mondays | 9:30 open; trades Mondays → [[Trading Windows]] |
| Risk | 7–10% of max drawdown per trade | $200 fixed (check Alpha's drawdown) → [[Sizing and Commitment]] |

## Top candidate tests
- CISD-series trigger for Entry B
- 1h C2/C3 gate before 5m entries
- Entry in the first half of the 1h candle
- Hold to the 1h close, or 2R partial plus runner
- London-range S&D flag
- News-tier, Monday and day-4 filters
- ITH/ITL definition for the BE fallback

Full list: [[TTrades Concept Library#Candidate rules for the backtest (not applied, for Kolin to pick)|22 candidate rules]].
