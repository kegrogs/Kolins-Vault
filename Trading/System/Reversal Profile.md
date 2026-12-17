---
type: system
area: trading
tags:
  - "system"
  - "profiles"
---

# Reversal Profile


**Sequence:** the same side taken twice (e.g. Asia high taken in London, then London high taken in NY AM).
**Trade:** short to Midnight, London low, Asia low. Mirror for bullish.

- Wants the swept extreme resting inside a [[PDAs|PDA]].
- Not tagged Reversal when all previous session liquidity was already taken before the move (Dec 14; example [[2026-12-15]]).
- A weak sweep (e.g. one low taking the PM low/PDL) isn't enough when HTF context points the other way (Dec 14).
- **TTrades ≠ Kolin:** TTrades requires the reversal to happen at an HTF PD array. See [[TTrades vs Kolin]].


![[Reversal Profile.png]]

## Journal entries
```base
filters:
  and:
    - file.inFolder("Trading/Journal/Entries")
    - 'profile.contains("Reversal")'
views:
  - type: table
    name: Entries
    order:
      - file.name
      - trade_type
      - result
      - level_taken
      - target
    sort:
      - property: date
        direction: DESC
```

Back to [[Session Profiles]]
