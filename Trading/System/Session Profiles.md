---
type: system
area: trading
tags:
  - "system"
  - "profiles"
---

# Session Profiles

The day is read through which session took which side's liquidity, framed by previous-day high, low and EQ and by what [[PDAs]] price is respecting. Bullish and bearish are mirrors.

| Profile | Sequence | How he trades it |
|---|---|---|
| [[Continuation Profile\|Continuation]] | Asia high taken before/during London; London low taken before/during NY AM | Long to London high |
| [[Reversal Profile\|Reversal]] | Same side taken twice (e.g. Asia high in London, then London high in NY AM) | Short to Midnight, London low, Asia low |
| [[Consolidation Profile\|Consolidation]] | London takes neither Asia high nor low | Wait for one side to be taken, target the other |
| [[Seek and Destroy Profile\|Seek and Destroy]] | London takes both Asia high and low | No-trade day; preserve capital |
| Bearish continuation (his variant) | Asia low taken, then London high taken after London | Expect lower; ES SMT at the high supports |
| Asia sequence | NY AM high, PM develops, Asia takes PM high or low | Target opposing liquidity (unpaused Dec 13) |

- For continuation and reversal, he wants the swept session extreme resting inside a PDA.
- PD high/low/EQ added Dec 7: e.g. PDL taken with a profile that suggests higher = look for reversal longs. See [[Bias and Levels]].

## Journal entries by profile
```base
filters:
  and:
    - file.inFolder("Trading/Journal/Entries")
views:
  - type: table
    name: By profile
    groupBy:
      property: profile
      direction: ASC
    order:
      - file.name
      - trade_type
      - result
      - level_taken
    sort:
      - property: date
        direction: DESC
```
