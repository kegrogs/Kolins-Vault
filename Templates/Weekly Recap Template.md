---
type: review
area: trading
week_of: {{date:YYYY-MM-DD}}
tags:
  - weekly-recap
---

# Weekly Recap · week of {{date:MMM D}}

## The week in the journal
```base
filters:
  and:
    - file.inFolder("Trading/Journal/Entries")
    - 'date >= date("{{date:YYYY-MM-DD}}") - "7d"'
views:
  - type: table
    name: This week
    groupBy:
      property: trade_type
      direction: ASC
    order:
      - file.name
      - result
      - profile
      - level_taken
```

## Taken vs missed
- Taken:
- Missed (and why):
- Rules followed / broken ([[5 Rules]]):
- Commitment rate (valid setups taken live / valid setups):
- R banked vs R available:
- Workouts and average sleep score:
- Losses reviewed (valid setups / total):
- Paper options swings (open, results, terms learned):
- Comfort-zone challenge (this week / next week):

## Recurring issue
## Correction for next week

## Game plan (HTF charts)
- Weekly / daily bias:
- Key levels and draws:
- News days and exposure rule:
