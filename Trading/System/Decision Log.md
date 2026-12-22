---
type: system
area: trading
tags:
  - system
  - log
---

# Decision Log

Dated changes to the system, plus the finer definitions behind the rules. The current rules live in [[5 Rules]].

## Timeline
| Date | Decision |
|---|---|
| Oct 23, 2026 | Started the session-profile system (bought the Alpha 25k zero). |
| Oct 27 | New rule: no-trade day when both sides of PS 1 are taken ([[Seek and Destroy Profile]]). |
| Dec 1 | Stay out of the Asia session until timing and entries are narrowed down. |
| Dec 2 | Pre-9:30 ideas tagged "Premarket (outside rules)"; "Missed" is only for in-window setups. |
| Dec 2 | "Bearish continuation" variant: Asia low taken, then London high after London → expect lower (ES SMT at the high supports). |
| Dec 3 | Weekly Recap database retired; recaps happen in Sunday sessions. Weekly recap routine: Sunday 8 PM. |
| Dec 3 | Profile definitions set from his profile charts; Consolidation and Seek and Destroy split into two profiles. |
| Dec 3 | Profile vs bias conflict needs a supporting PDA plus a **15m+ CISD**. |
| Dec 3 | BE fallback when Midnight isn't between entry and target: 6 AM, or an unfilled HTF gap / ITH / ITL. |
| Dec 3 | Floated moving the evening window to the 8 PM Asia open; untested. |
| Dec 4 | Biggest issue named: missing setups / not executing. Taken vs missed compared at recaps. |
| Dec 4 | No rule to wait for the daily to rebalance before longing. |
| Dec 6 | "Accepted" = entry after a retest holds beyond a key open/level. Name for first-close entries still open. |
| Dec 7 | Added PD high / low / EQ to the framework; PD-EQ used as the premium/discount filter. |
| Dec 7 | Timeframe roles: 1h+ bias, 15m levels/continuations, 3m or 5m entry (1m used less). |
| Dec 7 | Entry A (displacement out of the 15m FVG) and Entry B (failure swing acceptance, default). |
| Dec 8 | Resweep entry added: enter off the displacement; stop below the reswept low and the displacement body. |
| Dec 8 | Passed the Alpha 25k evaluation. |
| Dec 12 | Risk: $200 max per trade on the funded 25k ($500 on a 50k); no new trade with a position open. |
| Dec 12 | Pre-trade commitment rule added under Rule 4. |
| Dec 12 | TTrades concept library and HTC model adopted as test references ([[TTrades vs Kolin]], [[HTC Model]]). |
| Dec 13 | Obsidian vault set up as the home for the system, journal and recaps. |
| Dec 13 | Asia session / daily open trading unpaused; entry models are set. Journal entries tagged by session (NY AM, Premarket, Daily Open, Asia). |
| Dec 13 | Scheduled briefs set up: weekday morning news brief + game plan (8:45 AM) and Sun–Thu evening game plan (5:45 PM). A first read before his own charts. |
| Dec 14 | Not tagged Reversal when all previous session liquidity was already taken before the move ([[Reversal Profile]]). |
| Dec 14 | HTF context (PDH/PDL/PD-EQ, daily C2, HTF gaps, weekly targets) sets the bias alongside the day's profile. A weak sweep isn't enough to make a reversal profile valid against it. |
| Dec 14 | Once a profile completes its objective, the HTF can take over ([[2026-12-14 2]]). |
| Dec 16 | Noted for reference: when price is really aggressive moving lower, go up to the 15m and wait for HTF structure before the entry ([[2026-12-15 2]]). |
| Dec 16 | Feels stronger in Asia right now and sees more opportunity there for the current system. |
| Dec 16 | Briefs cut to only the necessary information; low-impact (yellow) news left out. |
| Dec 16 | "FVG" added as a Target tag in the Notion journal. |
| Dec 16 | Year review done ([[2026 Year in Review]]); 2027 goals and daily routine set ([[2027 Goals]], [[Daily Routine]]). |
| Dec 16 | Q1 2027: evening session primary, NY AM A+ setups only. Reset rule: after a loss or missed move, the session is over. |
| Dec 17 | Growth goals added to [[2027 Goals]]: get good at losing (loss review every loss), options/weekly swings on paper only, one comfort-zone challenge a week. |
| Dec 17 | Journal entries now track mood before/after and emotions (before, at the trigger, after). Sleep, workout, energy and office/remote moved to the daily note ([[00 Life Hub]]). |
| Dec 18 | Vault updates automatically from any chat (phone or Mac) through GitHub, Mac on or off; Obsidian Git pulls every 5 min. Charts go to Notion and the vault every time; nightly Notion chart sync at 9:12 PM. Briefs recreated with TradingView + Notion connected ([[Vault Automation]]). |
| Dec 21 | Scaling plan: start small, work each account to payout, fund the next account from payouts, scale with profits, repeat ([[2027 Goals]]). |
| Dec 21 | Once the day's profit is secured, no reason to give it back: later setups that session are passed on purpose and logged as reference, not as Trade Missed ([[2026-12-21 3]]). |
| Dec 21 | Main outcome goal raised from a first $10k month to a first $20k month ([[2027 Goals]]). |

## Finer definitions
**Profiles**
- Continuation (bull): Asia high taken before/during London, London develops, London low taken before/during NY AM → long to London high. Wants the swept London low resting inside a PDA.
- Reversal (bear): Asia high taken before/during London, then London high taken before/during NY AM (same side twice) → short to Midnight, London low, Asia low.
- Bullish read (12/3): Asia develops, Asia low taken during London, London low taken after London closes → overnight/prior-day key opens, London high and Asia high are the DOLs above.
- Asia-session sequence: NY AM takes its high, NY PM develops, Asia needs the PM low or high taken first. Longs: PM low taken → 3m/5m CISD or rejection → retrace → entry. Ideally Asia entries before 8 PM, since the move is often already happening once 8 PM volume kicks in.
- Consolidation: wait for one side of London/Asia to be taken, then target the other. Seek and Destroy: no-trade day, preserve capital.

- Fading the profile: the profile points one way, but price is too overextended vs previous session liquidity for the move to make sense (e.g. a bearish reversal with price far above PSL), so the draw stays the other way. A trade in the HTF direction after the profile completes is not this.

**PDAs and respect**
- FVG: only invalidated (becomes IFVG) when a candle **closes** through it; a wick into or through still counts as respect.
- OB: a single candle or short series; CISD level = open of the candle that started the opposing move; OB runs from that open to the wick. Can be tapped several times. Invalidated when price trades through it; **a wick through the far end counts**.
- OB limit entry: limit at the CISD line, stop at the far end/wick of the OB.
- IFVG retest can be used as confluence like an FVG retest, but rarely used.
- EQ/OTE: price retraces to 50% (EQ) or deeper (OTE 0.62–0.79, 0.705 mid) and moves out = respected; moving back through the whole range without support = invalidated.
- Respect is judged by what the next candle(s) do.

**Entries**
- Entry sequence: usually a CISD/OB with a retest creating a failure swing, then refine lower. If the CISD is far away: IFVG or displacement/rejection, then failure swing, then refine.
- Failure swing (from the video concept): level rejected, price displaces away, returns without retaking the high/low, then displaces toward the target. Prefers short in-and-out trades on his own lower timeframes.
- The 3m/5m CISD retest and the lower-timeframe refinement were one process (not two entries); aiming for 2–2.5R+.

**Targets and protection**
- Targets: low-resistance, unprotected levels. HTF protection outranks LTF ("the HTF holds the higher power").
- Pass when the target is a protected swing (e.g. the high that formed the daily ITH) or entry is too close to Midnight/6 AM.
- "No sweep, no trade" is not a rule: an HTF failure swing with supporting PDAs can be enough. Tracked in [[HTF Failure Swings]].

**Chart conventions**
- White labeled lines (e.g. "30m + 15m ITL") mark the upper edge of a 30m FVG; after a strong move, expect a retrace to rebalance them.
- Key opens: Midnight, 6 AM, Noon, 6 PM (9:30 and 10 AM used less).

Back to [[00 Trading Home]]
