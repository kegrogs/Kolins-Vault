---
type: system
area: trading
tags:
  - "system"
  - "rules"
updated: "2026-12-13"
---

# My 5 Trading Rules

1. **ENTER** on the 3m or 5m only after price reaches a 15m [[PDAs|PDA]] in the direction of the [[Session Profiles|session profile]] and 1h bias (longs at/below PD-EQ, shorts at/above). Default: wait for the 3m/5m failure swing and enter on acceptance through it (B). Alternates: the 3m/5m displacement out of the 15m FVG (A), or a resweep of a prior low/high into an HTF PDA. → [[Entry Model]]
2. **STOP** at the swing high/low of the 3m/5m failure swing I entered on. Resweep entries: beyond the reswept low/high and the body of the displacement candle. → [[Entry Model#Entry types (off a 15m PDA)]]
3. **TARGET** 2–3R at unprotected opposing session liquidity or a key open (Midnight, 6 AM, Noon, 6 PM). Move to BE at Midnight (fallback: 6 AM, or an unfilled HTF gap/ITH/ITL between entry and target), or at the nearer level when 2–3R only comes at a further one. → [[Targets and Breakeven]]
4. **SIZE** max $200 risk per trade on the funded 25k ($500 on a $50k account). → [[Sizing and Commitment]]
   - **Pre-trade:** decide exposure before the session (normal day = full size; news days follow the rule set in advance). Once the setup confirms, contracts, stop and order are set before the trigger candle closes. On the trigger, send it: no resizing, no moving it to demo, no waiting for a better fill.
5. **DON'T TRADE** on [[Seek and Destroy Profile|Seek and Destroy]] days; on [[Consolidation Profile|Consolidation]] days until one side of Asia/London is taken; when the target is HTF-protected; when entry is too close to Midnight/6 AM; outside the 9:30 NY AM window or the 6 PM daily open through the Asia session (Asia unpaused Dec 13; premarket ideas are tagged, not traded) → [[Trading Windows]]; or when I already have a position open.
