---
type: system
area: trading
tags:
  - "system"
  - "execution"
---

# Entry Model

Entries come off a 15m [[PDAs|PDA]], in the direction of the [[Session Profiles|profile]] and 1h bias.

## Entry types (off a 15m PDA)
| Entry | Trigger | Stop |
|---|---|---|
| **B (default)** | Wait for the smaller 3m/5m failure swing; enter on acceptance through it | Swing high/low of that failure swing |
| **A** | 3m/5m displacement out of the 15m FVG, before the failure swing forms | Swing of the entry timeframe |
| **Resweep** (added Dec 8) | Prior low/high reswept into a 4h/HTF PDA; can enter off the displacement | Beyond the reswept low/high and the displacement candle's body |
| **OB limit** (situational) | Limit at the CISD line | Far end/wick of the OB |

- **Failure swing:** level rejected, price displaces away, returns without retaking the high/low, then displaces toward the target.
- If the CISD is far away: look for an IFVG or a displacement/rejection, then a failure swing, then refine lower.
- **Naming:** "Accepted" = entry after a retest holds beyond a key open/level. A name for first-close-beyond entries is still open → [[Open Questions]].

## Lessons from the journal
- Bare 3m/1m CISD entries without a retest lost: [[2026-11-22]], [[2026-11-27]] (first trade), [[2026-11-16]].
- Resweep entry defined from [[2026-12-08]]; worked live on [[2026-12-08 3]] and [[2026-12-10]].
- Waiting for the 15m CISD avoided a loss on [[2026-12-07]].
- Really aggressive move lower: go up to the 15m and wait for structure. On [[2026-12-15 2]] the first 5m long stopped out; the second lined up on the 3m, 5m and 15m and hit ~3.9R.
- 5m retrace + displacement short off PDH + SMT went to BE: [[2026-12-16 2]].
- Probe vs acceptance entries: track which cluster wins ([[2026-12-06]]).
- 3m vs 5m as the evening entry timeframe is undecided ([[2026-12-08 2]]).

> [!info] Tests
> TTrades' CISD-series trigger for Entry B ([[TTrades vs Kolin]]); HTC's 15m failed displacement and protected-swing stop ([[HTC Model]]).
