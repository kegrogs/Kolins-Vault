---
type: system
area: trading
tags:
  - "system"
  - "profiles"
---

# Consolidation Profile


**Sequence:** London takes neither the Asia high nor the Asia low.
**Trade:** wait for one side to be taken, then target the other. No trade until a side is taken ([[5 Rules|Rule 5]]).

- TTrades equivalent: NY manipulation (NY sweeps the London range, CISD, distribution).


![[Consolidation - Seek N Destroy.png]]

## Journal entries
```base
filters:
  and:
    - file.inFolder("Trading/Journal/Entries")
    - 'profile.contains("Consolidation")'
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
