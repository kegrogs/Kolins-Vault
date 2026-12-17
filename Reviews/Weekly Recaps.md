---
type: index
area: trading
tags:
  - "review"
---

# Weekly Recaps

Sunday 8 PM: review the week's journal (taken vs missed), then build the week's game plan from the HTF charts. Use [[Weekly Recap Template]].

Year review: [[2026 Year in Review]] · [[2027 Goals]]

```base
filters:
  and:
    - file.inFolder("Reviews")
    - file.hasTag("weekly-recap")
views:
  - type: table
    name: Recaps
    order:
      - file.name
      - week_of
    sort:
      - property: file.name
        direction: DESC
```
