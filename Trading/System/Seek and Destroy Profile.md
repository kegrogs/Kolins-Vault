---
type: system
area: trading
tags:
  - "system"
  - "profiles"
---

# Seek and Destroy Profile


**Sequence:** London takes both the Asia high and the Asia low (both sides of PS 1 taken).
**Trade:** none. No-trade day; preserve capital ([[5 Rules|Rule 5]]). Rule added Oct 27 ([[2026-10-27]]).

- **TTrades extra flag (test):** London already made most of the daily range. Usually comes before news.


![[Consolidation - Seek N Destroy.png]]

## Journal entries
```base
filters:
  and:
    - file.inFolder("Trading/Journal/Entries")
    - 'profile.contains("Seek N Destroy")'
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
