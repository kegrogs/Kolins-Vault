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
Become a hybrid athlete: strong, able to run, and mobile. 4 lifts and 3 runs a week (raised Dec 26), mobility every day, plus golf or a long walk on weekends when possible. Q3 milestone: the habit holding at that level.

## Current state
- No old injuries. Hasn't run in a while, so runs start as run/walk and build to 20 min nonstop by Feb 8.
- Exercises for each lift: [[Workout Plan]]
- Gym: at the apartment complex. Small, a few machines, a treadmill, some dumbbells.
- Plan (Dec 26): upper Mon and Fri, lower Wed and Sun; easy runs Mon and Fri at lunch, long run Sat. Rest Tue and Thu. Build up from 3 lifts and 2 runs, full week from Jan 11.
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
      - mobility
      - energy
    summaries:
      workout: Checked
      mobility: Checked
```

## Notes
- Dec 26: No lifts between work and dinner. They push dinner too close to bed, and I want that time for recovery, not digestion.

## Open loops
- [ ] Confirm the workout split for January (4 lifts, 3 runs; draft in [[Daily Routine]])
- [x] Pick the exercises for Upper A/B and Lower A/B → [[Workout Plan]] (Dec 26)
- [ ] List the machines and the heaviest dumbbells in the apartment gym, then finalize the swaps

Back to [[00 Life Hub]]
