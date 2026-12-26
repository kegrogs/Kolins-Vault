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
- Plan (Dec 26): 2 lifts and 2 easy runs a week, with Tue, Thu and Sun for recovery.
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
- Dec 26: No lifts between work and dinner. They push dinner too close to bed, and I want that time for recovery, not digestion.

## Open loops
- [ ] Pick the 4 fixed workout days for January (Dec 26 draft, to confirm: lifts Mon and Fri 7:15 AM, runs Wed 6:15 AM and Sat morning. See [[Daily Routine]])

Back to [[00 Life Hub]]
