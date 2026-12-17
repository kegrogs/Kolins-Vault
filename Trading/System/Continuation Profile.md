---
type: system
area: trading
tags:
  - "system"
  - "profiles"
---

# Continuation Profile


**Sequence (bullish):** Asia high taken before/during London; London low taken before/during NY AM.
**Trade:** long to London high. Mirror for bearish.

- Wants the swept London low resting inside a [[PDAs|PDA]].
- Once price reaches the objective (London high), the profile is complete and the HTF can take over: [[2026-12-14 2]].
- **Bearish variant (his):** Asia low taken, then London high taken after London → expect lower. External ES SMT at the high supports. See [[Confluence]].
- TTrades equivalent: London reversal / NY continuation ([[TTrades Concept Library#21. Session profiles (ICT daily profile series, older but maps directly to Kolin)|§21]]).


![[Continuation Profile.png]]

## Journal entries
```base
filters:
  and:
    - file.inFolder("Trading/Journal/Entries")
    - 'profile.contains("Continuation")'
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
