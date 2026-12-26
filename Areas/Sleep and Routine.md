---
type: hub
area: sleep
updated: "2026-12-17"
tags:
  - hub
---

# Sleep and Routine

Sleep is usually 10 to 11 PM, up 7:00 to 7:15 AM (updated Dec 26). Getting out of bed is hard ("comfortable"), and breaking that is a goal in itself.

## Goal (2027)
10:30 PM to 7 AM (Tue 10 PM to Wed 6 AM for the run). Out of bed at the first alarm. Evening session hard stop at 9 PM. Daily rhythm: [[Daily Routine]].

## Log
Scored each day in the daily note ([[Daily Note Template]]).
```base
filters:
  and:
    - file.inFolder("Daily")
views:
  - type: table
    name: Sleep
    limit: 28
    sort:
      - property: date
        direction: DESC
    order:
      - file.name
      - sleep
      - first_alarm
      - energy
      - mood
    summaries:
      sleep: Average
      first_alarm: Checked
```

## Notes
- 

## Open loops
- [ ] Score sleep 1 to 5 every day until the Whoop is back

Back to [[00 Life Hub]]
