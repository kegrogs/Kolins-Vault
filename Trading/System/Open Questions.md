---
type: system
area: trading
tags:
  - "system"
  - "todo"
---

# Open Questions and Things to Test

- [ ] Complete entry model: why a trade stops out and a same-idea re-entry wins, and how to cut those losses ([[2026-11-30 2]]).
- [ ] Name for entries on the first close beyond a level ("Accepted" is taken for retest entries).
- [ ] Premarket: whether pre-9:30 entries become their own tradable rule ([[2026-11-30]], [[2026-12-02]]).
- [ ] Evening window: 6–8 PM vs starting at the 8 PM Asia open.
- [ ] Evening as the main window for the next 10–15 setups? Suggested by Claude, not decided. Numbers in [[Trading Windows]].
- [x] When to resume Asia-session trading. Unpaused Dec 13.
- [ ] News-day exposure rule (set in advance).
- [ ] Skip Fri Dec 18 (OPEX)? Leaning yes as of Dec 16 ([[2026-12-18 OPEX Brief]]).
- [ ] 3m vs 5m as the evening entry timeframe.
- [ ] HTF failure swings without a sweep: build rules from [[HTF Failure Swings]].
- [ ] HTC tests: 1h+ targets, 15m-leg discount, BOS confirmation, structure trail, protected-swing stop, evening HTC, day type written before the session → [[HTC Model]].
- [ ] TTrades tests: CISD-series trigger, 1h closure gate, time filters, partials/runners, S&D flag → [[TTrades vs Kolin]].
- [ ] Does price need to touch PD-EQ/the PDA exactly, or is a near miss plus a failure swing enough ([[2026-12-15]])?
- [ ] Does the PD-EQ filter apply to where the setup forms or to the entry price ([[2026-12-15]])?
- [ ] Does the 15m+ CISD requirement against HTF bias still apply after an HTF low is swept ([[2026-12-15 2]])?
- [ ] How often does NQ/ES disagreement on PDL/PWL and 4H gaps lead to a poor trade ([[2026-12-16]])?
- [ ] Evening PDH + SMT shorts against bullish 4H displacement: two in a row to BE ([[2026-12-13]], [[2026-12-16 2]]). Keep tracking.
- [ ] Backup way to enter when the Alpha Trader app won't load ([[2026-12-15 2]]).
- [ ] Confirm the funded account's max drawdown to check the $200 risk cap → [[Prop Accounts]].
- [ ] When NQ and ES show an SMT and two different profiles, is "take the profile that fits the extension (overextended → reversal)" a rule? First case: [[2026-12-21]] (hindsight, ~2.6R).
- [ ] Does a pre-planned "done for the week" stop override an A+ setup that matches the written plan? First case: [[2026-12-22]] (passed ~3.7R short; Kolin in hindsight: should have taken it).
- [ ] Devil's mark before the objective: when a DM (wickless candle) sits between entry and the HTF target, is the DM the realistic TP (or TP1 / tighter trail)? Two cases: [[2026-12-21 2]], [[2026-12-22]]. Also log cases where price ran through the DM to the objective.
