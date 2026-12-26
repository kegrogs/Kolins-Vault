---
type: hub
area: fitness
updated: "2026-12-17"
tags:
  - hub
---

# Fitness

Workouts (runs, lifting) make the whole day better. They have not been consistent lately.

## Goal (2027)
4 workouts a week, plus golf or a long walk on weekends when possible. Q3 milestone: the habit holding at 4 a week.

## Current state
- Plan: workout after work on 4 days, 10 minutes of movement at 6 AM.
- Whoop band comes back once trading is profitable.

## Log
Scored each day in the daily note ([[Daily Note Template]]).
```base
filters:
  and:
    - file.inFolder("Daily")
views:
  - type: table
    name: Workouts
    limit: 28
    sort:
      - property: date
        direction: DESC
    order:
      - file.name
      - workout
      - workout_type
      - energy
    summaries:
      workout: Checked
```

## Notes
- 

## Open loops
- [ ] Pick the 4 fixed workout days for January (Dec 26 draft: Mon, Wed, Fri at 6:15 AM and Sat morning, to confirm. See [[Daily Routine]])

Back to [[00 Life Hub]]
