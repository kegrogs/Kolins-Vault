---
type: system
area: trading
tags:
  - "system"
  - "execution"
  - "psychology"
---

# Sizing and Pre-Trade Commitment (Dec 12)

- Max **$200** risk per trade on the funded 25k; no new trade while a position is open. ($500 on a $50k.)
- Decide exposure **before** the session (news days follow a rule set in advance).
- Once the setup confirms, set contracts, stop and order **before the trigger candle closes**.
- On the trigger, **send it**: no resizing, no moving to demo, no waiting for a better fill.
- A wide stop alone isn't a reason to pass: check R against the planned target, then size down to keep the same dollar risk ([[2026-12-11 2]]).

## Why this rule exists
The same commitment issue showed up three ways in one week:

| Day | How it showed up |
|---|---|
| [[2026-12-08 2]] | Hesitated on the trigger for a worse fill; 1 contract instead of the calculated 2 |
| [[2026-12-10]] | Valid funded setup moved to demo on a feeling |
| [[2026-12-11]] / [[2026-12-11 2]] | Couldn't commit to the 1m entry; passed a 2R 3m entry over stop size |

Earlier: missed 12/4 for not paying attention ([[2026-12-04]]); 11/12 missed waiting to refine on the 1m ([[2026-11-12]]).

> [!todo] Open
> Write the news-day exposure rule. Confirm Alpha's funded max drawdown vs the $200 cap. See [[Open Questions]].
