---
type: note
area: trading
tags:
  - model
  - ttrades
source: "https://www.youtube.com/@ttrades_edu"
---

> [!info] Comparison to my system: [[TTrades vs Kolin]]. Back to [[00 Trading Home]].

# TTrades concept library (Fractal Model "TTFM" + older ICT-era content)

Source: youtube.com/@ttrades_edu. Built from video transcripts. Per-video notes are in `videos/<video_id>.md`; the list of what's been read is in `CATALOG.md`.
Kolin's own definitions (RULES_SPEC.md, trading-context) stay as they are. This file only says where TTrades matches or differs. **TTrades ≠ Kolin** lines are differences worth testing, not changes to make.

All times New York. HTF = higher timeframe, LTF = lower timeframe.

---

## 0. The model in one paragraph
Price can't reverse without a swing point. Get a bias from HTF candle closures (C2/C3 closure at a point of interest). Confirm it on the paired LTF with a CISD. Then, inside the next HTF candle, wait for that candle's wick to form (a new protected swing / IC-CISD at a POI near the candle open, early in the candle). Enter, stop on that wick, target the untaken highs/lows of prior HTF candles (2R minimum), or hold to the HTF candle close.

## 1. Timeframe pairings (fractal)
| HTF (closure / bias) | LTF (CISD / entry) |
|---|---|
| Monthly | Daily |
| Weekly | 4h |
| Daily | 1h (or 30m) |
| 4h | 15m |
| 1h | 5m |
| 15m | 1m |
| 30m | 3m |
- Session rule for confirming the daily wick: Asia → 1h CISD or 4h closure. London → 15m/30m CISD or 4h closure. NY → 5m/15m CISD or 1h closure (Mo9QMtotQyo).
- Pre-9:30 entries: use 15m, not 5m (5m pre-market setups get swept).
- **Kolin:** 1h bias, 15m levels, 5m entry. Matches TTrades' 1h/5m pairing, with 15m PDAs layered in. TTrades would use the 1h candle closure itself as the setup trigger.

## 2. Candle numbering
C1 = candle before the swing. C2 = the swing-high/low candle. C3 = next. C4 = continuation. From C5–C6 on, a new phase of price is likely, so be careful.

## 3. Continuation vs reversal closure
- **Continuation closure:** the candle takes the prior candle's low and closes below it → expect more downside (mirror for highs).
- **Reversal closure:** it takes the prior low but closes back inside (above it) → expect a reversal.
- Daily bias: close below the PDL → continuation lower. Sweep the PDL and close back inside → bullish reversal.

## 4. Candle 2 (C2) closure
- **Mechanical (bull):** `C2.low < C1.low AND C2.close > C1.low`. Bear: `C2.high > C1.high AND C2.close < C1.high`.
- Required: a HTF POI (FVG, or an old high/low being swept) plus bias. The pattern alone "is unlikely to work".
- Next: C3 expected to expand. If C3 closes beyond C2's extreme, expect C4 to expand too.
- Weaker if C2 already expanded (shallow reversal wick, big body).
- Sources: tyoxl1l-6iI, TNybDCtwBnc.

## 5. Candle 3 (C3) closure
- Use when C2 is NOT a reversal closure (it closed beyond C1).
- **Mechanical (bull):** `C3.low >= C2.low (no new low) AND C3.close > max(C2.open, C2.close)` (closes above C2's body). Bear mirror.
- Then trade C4. If there's neither a C2 nor a C3 closure, the model doesn't align: no trade.
- Source: MsuEQQl7L6s.

## 6. CISD (Change in State of Delivery)
- **Definition:** price reaches an important level (sweeps a high/low or enters an FVG), then CLOSES through the opening price of the series of opposing candles that delivered it there.
- **Mechanical (bull):** find the low at the POI. Take the run of consecutive down-close candles that made it. Level = the open of the first candle in that run (the highest open). CISD = a close above that level. Bear: up-close series, close below its first open.
- **Validity:** a HTF C2/C3 closure plus a CISD inside that HTF candle on the paired LTF. A CISD without a HTF closure doesn't count.
- **Quality:** a V-shaped reversal into the CISD. A CISD that comes only after consolidating half the candle is usually just a range.
- A failed CISD usually means a consolidation: one side gets swept, then price goes to the other.
- Sources: vn1RYjhJUnQ, -wr4xATE37g, CHIK5oBRKiw (pending).
- **Kolin:** his "5m failure swing acceptance" (Entry B) is the same mechanic. **TTrades ≠ Kolin (engine):** RULES_SPEC Entry B uses "close above the last 5m swing high before the lowest low". TTrades uses "close above the open of the down-close candle series into the low". That's usually a lower, earlier trigger. Worth testing both.

## 7. Protected swing
- A high/low that should hold while the trend continues. It's the invalidation.
- Type 1: a sweep of a short-term low, then a CISD close above → the low is protected. (With SMT, the sweep can happen on the correlated asset only.)
- Type 2: a reach into an FVG, then a CISD close → the low is protected.
- A trend is a chain of protected swings. Each new one is a fresh place to enter with a tight stop.
- "A protected swing is only protected until it hits liquidity." Common pattern: take the target liquidity, sweep the protected swing, then the real move.

## 8. Ideal formation
- The HTF C2/C3 closure itself also closes through the opposing-candle series. So the HTF candle is both a closure AND a protected swing.
- Variant: C2 is not ideal, but C3 closes beyond C2 AND through the series → trade C4.
- Mark the opposing-series open and the candle EQ. The next candle should make a shallow wick there.
- Source: SF61vCsBl1A.

## 9. EQ (equilibrium) of a HTF candle
- 50% of the range.
- C2 in a bull swing that closed bearish (or doji) → EQ of close-to-low (the wick). Bull swing, C2 closed bullish → EQ of the whole range. Mirror for bear.
- C3: always the whole range.
- The next candle should form its wick on the favourable side of that EQ (bull: hold above it, no closes below). If it doesn't respect it, expect failure or reduced range.
- **T-spot** = the zone (from the indicator) where the next HTF candle's wick should form, roughly between the C2 close and the EQ.
- Sources: Q8JxhjQzZNk, CqMIh-Vvhbg.
- **Kolin:** PD-EQ (previous-day 50%) for longs/shorts. **TTrades ≠ Kolin:** TTrades uses the EQ of the specific HTF swing candle (with the close-to-wick rule), plus a separate swing-based dealing range (§14). Kolin's PD-EQ is close to TTrades' "daily candle EQ" when the daily is the HTF.

## 10. POIs (only three)
1. FVG (3-candle gap; C1 and C3 wicks don't overlap). 2. Swing high/low to be swept. 3. CISD level retest (only when neither 1 nor 2 exists between the reversal point and the current extreme; 50% of the CISD bodies should hold).
- Price must actually reach the POI. A reaction short of it isn't trusted.
- If an FVG and a low sit together, prefer price taking both first.
- Source: NqSbvqDKML0.
- **Kolin:** 15m PDA = FVG or a liquidity sweep. Matches 1 and 2.

## 11. IC-CISD and "let the wick form, trade the body"
- After the HTF bias, in C3: the LTF moves counter to bias into a POI (forming the wick), then a CISD back with bias INSIDE C3 = the wick is complete.
- Enter on the close or retest. Stop at the wick (or at the CISD bodies, see §13). Target 2R or HTF targets.
- An IC-CISD early in the candle is best. If it comes late, wait for the next HTF candle.
- "If you don't have the patience to let the wick form, you become the wick."
- Sources: Vo2n47RjjMo, RX8vtP3PLYk.

## 12. Entry timing: time and range
- Enter early in the HTF candle (first half as a mechanical proxy) and near its open.
- If more than ~3/4 of the candle's time is used, or the wick used most of the typical range → wait for the next HTF candle or cut the target.
- Positional entry: a protected swing formed just before the next HTF candle opens → enter around the open with the stop on that swing.
- Sources: qMQvqRn3oZU, BgVkJf0kMo4.
- **Kolin:** "entry too close to Midnight/6AM" no-trade. TTrades' version is time/range within the HTF candle. Testable as extra filters: `minutes_into_HTF_candle <= 0.5*period` and `|entry-HTF_open| <= k*ATR`.

## 13. Stops
- Default: on the protected swing (wick).
- Refined: on the CISD candle bodies, ONLY if that's beyond 50% of the "opposing run" (the counter-leg into the CISD). Otherwise keep the swing stop.
- Better R comes from refining the entry (a limit into the respected zone), not from squeezing the stop.
- Source: CerC0rE9Rp0.
- **Kolin:** the stop at the failure swing matches TTrades' default.

## 14. Targets, dealing range, exits
- Targets = the untaken highs/lows of C1 and the earlier HTF candles (equal highs/lows are best). Intraday: previous days' highs/lows. A level counts as taken if the correlated asset took it (SMT).
- Dealing range = from the C2 extreme to the HTF swing that created it. Long in discount, short in premium. Avoid entries past ~75%/25%.
- Nesting: an LTF C3 inside a HTF C3 → take a partial at 2R / the LTF target, run the rest to the HTF target.
- Time-based exit: an expansion candle closes near its extreme, so hold to the HTF candle close (e.g. 9:45 for the 15m, 10:00 for the 30m/1h, or the daily close on trend days).
- IRL ↔ ERL: from an FVG (internal) toward a swing (external) and back.
- Sources: A4NasIa371c, yb3Te7tiGRk, 9JfTGJd464Y, vMq1l8Zzzjw.
- **Kolin:** targets at unprotected opposing session liquidity or key opens, nearest between 2R and 3R. TTrades adds HTF-candle highs/lows, runners, and time exits. All are testable variants.

## 15. Relevant swings and failure swings
- Failure swings = stacked or near-equal highs/lows. They're targets, not reversal points.
- Relevant swing = the extreme of a cluster, or a swing with clear separation. Only look for reversals at relevant swings.
- Look-back = the current plus 2 prior HTF candles (on a 1h chart: 3 days).
- You want failure swings on the target side and none on the stop side.
- Source: HbOeD_JVens.
- **Kolin:** "HTF failure swing" tracking. Same vocabulary.

## 16. SMT and PSP
- SMT = a structure divergence between correlated markets (NQ vs ES/YM). Reversal SMT = C1 vs C2. Continuation SMT = C2 vs C3 (e.g., today's high vs PDH). Confluence only, AFTER a valid model.
- PSP = the same HTF candle closes a different colour on the correlated asset.
- Sources: -ocfPuD_oqE, ZAEgtvsD-qQ.
- **Kolin:** ES/NQ SMT as long confirmation. **TTrades ≠ Kolin:** used for both directions and adds continuation SMT and PSP.

## 17. IFVG
- An FVG that gets closed through (body) flips polarity. It's valid as a CISD substitute only when the HTF C2 swept C1 and has a small wick. Treat stacked FVGs as one and require a close through all of them.
- Source: FKTBkTzsmUA.

## 18. Phases of price
- Expansion → retracement → expansion = continuation. Expansion → consolidation → breakout (continuation) or manipulation (reversal). Expansion met with opposite expansion = reversal.
- A "retracement" that can't produce a close-through for a long time is a consolidation: wait for a range-edge sweep.
- After 3 expansion candles, expect a new phase. Don't trade the same direction blindly.
- Source: 8BWkRGhuj1k.

## 19. Failure to manipulate (breakouts)
- At a range edge the default is manipulation. If price sweeps the edge and can't form an opposing CISD (often with an aggressive close beyond it) → trade the breakout on a continuation (a new protected swing). It must agree with the HTF closure.
- Source: 8yt3jn8L6O4.

## 20. Daily bias and the daily profile
- Every day is a reversal (framed only off PDH/PDL) or a continuation (open, run toward the EQ side first, hold the prior-day EQ, then break PDH/PDL).
- An open-low first is bullish. An open-high first is bearish.
- Key question all day: "has the daily candle formed its wick?" (session TF table in §1).
- Invalidation day: an early break through the EQ against bias flips bias while price stays beyond it.
- Sources: -KKuZb5Z5aU, Mo9QMtotQyo.

## 21. Session profiles (ICT daily profile series, older but maps directly to Kolin)
| TTrades profile | What happens | Kolin profile |
|---|---|---|
| London reversal / NY continuation | London (2–5am) forms the daily wick at a HTF level with a CISD, NY continues after an 8:30/9:30 opposing run | Continuation |
| NY reversal | London moves against bias but never reaches a HTF PD array; NY (8:30/9:30/10:00) reaches it, CISD, reverses | Reversal |
| NY manipulation | London consolidates or misses a HTF level; NY sweeps the London range, CISD, distribution (power of 3) | Consolidation |
| Seek & destroy | London takes both Asia sides and can't displace, OR London already made most of the daily range; usually pre-news | Seek & Destroy (no trade) |
- **TTrades ≠ Kolin (engine):** (a) TTrades requires the reversal to happen at a HTF PD array, and Kolin's code doesn't yet (the "swept extreme inside PDA" item in RULES_SPEC). (b) TTrades adds a second S&D flag: "London already made most of the daily range". (c) Kolin's Consolidation rule blocks until a London side is taken after 5am. TTrades frames the NY sweep of the London range itself as the setup trigger.
- Sources: y6SnEdASVLY, xdzyejskSKE, IeXtmeKqjnQ, 4WCiIyCiBrQ.

## 22. Session trading notes
- London: daily bias → 4h C2/C3 closure (the 22:00 or 2am 4h candle) → 15m CISD → IC-CISD → enter. "Killzones don't matter, the HTF wick does." (tUbrCewFdCU)
- Asia: only when a daily expansion is expected. A positional entry at the daily open off a 1h protected swing, or a 4h/15m model. Set-and-forget. (BgVkJf0kMo4)
- **Kolin:** trades NY AM plus the 6 PM daily open through the Asia session (Asia unpaused Dec 13). TTrades' Asia "positional entry at the daily open" is close to Kolin's evening window.

## 23. ICT-era PD arrays (blocks, breakers, gaps)
- **Order block:** the last opposing candle (or series) before displacement. Its open and mean threshold (50% of the body) should hold. **Breaker:** a swing that failed (a high was swept, then a lower low formed), and price returns to that candle range. **Mitigation block:** same idea, but without the sweep. **Propulsion block:** a candle that traded into an OB and then launched price.
- **Unicorn:** breaker + FVG overlapping. Limit order at the breaker, fixed 2R, no BE. (zXtJSSkiNmo, 75S4vwD4P1U, bbWPoajy2MY)
- **IFVG:** an FVG that price closes through flips role. **CE** = 50% of an FVG. A PD array "holds" when no body closes beyond its 50%/CE.
- **BPR:** overlapping bullish + bearish FVGs. **OTE:** 0.62 / 0.705 / 0.79 retrace of the displacement leg.
- **Refining a large FVG** (fwUUkJ5q6tc, s9Poh_RaN2o, 6A3Thkqxllk): enter at the 0.5, at an OB open that lines up with it, or at a smaller LTF imbalance inside it. Too large and none of those: skip.
- **MSS:** a break of a short-term swing WITH displacement that leaves an FVG. Without displacement it's a pullback, not a reversal (FdRKBTz0Fps, PePk1V0Q4QQ).
- **Kolin:** his 15m PDA = FVG or sweep; entry A = displacement out of an FVG; entry B = failure swing acceptance. All the same family. **TTrades ≠ Kolin:** Unicorn uses no BE; Kolin uses Midnight BE.

## 24. Liquidity and structure (advanced)
- **STH/ITH/LTH:** an ITH is a short-term high with lower short-term highs on both sides (or a swing that forms at an FVG rebalance). An LTH is the same one level up. (umyCqr_0NsI)
- **Relative equal highs/lows** are targets; perfect double tops are not special.
- **Low- vs high-resistance liquidity:** a target with no HTF PD array in the way = low resistance (take it). A target behind HTF protection = high resistance (skip or reduce).
- **IRL→ERL:** price moves from an internal FVG to external swing liquidity and back. Fixed 2R target variant.
- **Kolin:** "HTF-protected target = no trade" is the same as high-resistance liquidity. The ITH/ITL definition fills his uncoded "HTF gap/ITH/ITL" BE fallback.

## 25. Time, sessions and news (ICT era)
- **Kill zones (indices, NY):** Asia 20:00–00:00, London 02:00–05:00, NY AM 08:30–11:00, NY PM 13:30–16:00.
- **Silver Bullet AM** (fully mechanical): range = the 09:00 1h candle; in 10:00–11:00, a sweep of that range, then a 1m MSS/FVG back toward the other side; BE at 3R. TTrades' manual test: 15 trades, avg ~5R, +44%.
- **Opens as PD references:** Midnight and 8:30 opens. Longs below them, shorts above them (OHLC/OLHC day templates).
- **News tiers:** HIGH = CPI, FOMC press conference, NFP. MEDIUM = GDP, PCE, PPI. Avoid choppy pre-FOMC hours. S&D days usually come before news.
- **Day-of-week:** skip Mondays; after 3 same-direction daily closes, don't expect a fourth expansion day.
- **TTrades ≠ Kolin:** kill zone starts at 8:30 (AM trades ~9:00) vs Kolin's 9:30. TTrades skips Mondays; Kolin trades them. Kolin has no 8:30 open in his key opens.

## 26. Bias models (ICT era)
- **Next-day model:** trade the day AFTER the HTF level is hit. Bias up if (low < PDL and close > PDL) or close > PDH. Down if (high > PDH and close < PDH) or close < PDL. (caaS6_Q7O78 and the MMXM trader interview)
- **Daily bias inputs** (tZMgGsTqqVM): which liquidity was taken, swing/equal highs and lows, MSS + imbalance, premium/discount, HH/HL structure. HTF bias and LTF direction can differ until the opposing liquidity is taken.
- **MMXM:** accumulation → manipulation → distribution. The old accumulation becomes the new distribution zone. Grade at 0.25/0.5/0.75 of the range.
- **AMD / PO3:** open, false move (manipulation), real move. Box setup = the Asia/London range as accumulation.
- **Relative strength:** the ES/NQ ratio chart. For longs, prefer the index that did NOT sweep the low (it holds higher = stronger).
- **SD projections:** anchored on the manipulation leg: 1, 0, -1, -2, -2.5, -4, -4.5. First target -2 to -2.5. If a body closes beyond -2.5, look for -4.
- **Kolin:** 1h bias + PD framework already does most of this. The next-day function is a codeable bias candidate.

## 27. Trade management and risk
- **Partials:** first partial at the nearest internal target, then trail the stop under structure (swing lows after each new FVG) instead of a fixed BE. Several sources argue against early BE (Unicorn, CPI review, inducement model).
- **Position size (0OjlQ91TZiU, sfpLRGn85cY):** risk 7–10% of the account's max drawdown per trade (about $100 on a 25k account with $1,500 DD). Daily loss stops at about 2 losses.
- **⚠ Risk flag for Kolin:** $250 on a 25k is about 17% of a $1,500 drawdown, so about 6 straight losses would fail the account. Check Alpha Futures' actual drawdown before deciding; flag only, not a change.
- **Execution:** always send a bracket (stop + target attached at entry). Check live feeds are real time, not delayed.

## 28. Pre-ICT strategies (2021–22, low weight)
- "Triple S" on stocks: previous week/day high/low, previous close and day open as levels; 5m reclaim/rejection; trade with SPX and the HTF trend; scale at the open, BE, trail under 5m bars (q2zXFr75JLw, -ei-71kFaPU).
- Early ICT diaries (ZFrnp9cHiw0, k7hbGT0vjrA, LR85yoIuWuA, s9Poh_RaN2o): 8:30 liquidity map, MSS + FVG, add only while in premium/discount of the swing. Mostly confirms later material.

---

## Candidate rules for the backtest (not applied, for Kolin to pick)
1. Entry B trigger alternative: a CISD at the open of the opposing-candle series (vs. the last swing high).
2. A HTF gate: require a 1h C2 or C3 closure at a 15m/1h POI before 5m entries (TTrades' 1h/5m model).
3. Time/range filter: entry in the first half of the 1h candle and within k×ATR of its open.
4. Body-stop refinement only when beyond 50% of the opposing run.
5. Exits: hold to the 1h candle close, or a partial at 2R plus a runner to the prior-day high/low.
6. Dealing-range filter: longs only in the discount of the swing dealing range.
7. Extra S&D flag: London range ≥ X% of ADR.
8. Silver Bullet AM as a separate mechanical strategy (09:00 1h range, 10–11 sweep, 1m MSS, BE at 3R).
9. Unicorn: limit at the breaker+FVG, fixed 2R, no BE. A/B against Kolin's Midnight BE.
10. News filter by tier (skip HIGH days or the pre-FOMC afternoon); Monday skip; skip day 4 after 3 same-direction daily closes.
11. Next-day bias function (§26) as an alternative or confirmation for the 1h bias.
12. ITH/ITL definition (§24) to code Kolin's HTF BE fallback.
13. S&D classifier: London takes both Asia high and low without displacement.
14. PD array hold test: no body close beyond the 50%/CE before entry.
15. Discount/premium vs the Midnight and 8:30 opens (8:30 is new for Kolin).
16. ES/NQ relative-strength filter: for longs, NQ should be the index that didn't sweep.
17. Low-resistance target selection; skip if the PDH/PDL draw was already hit before 9:30.
18. OTE / displacement-range discount entry filter; FVG 0.5 (CE) limit vs full-gap entry.
19. Structure-based trailing after the first partial vs fixed BE.
20. 1m refinement of the 5m entry for better RR.
21. Projection targets: -2 to -2.5 first, -4 if a body closes beyond -2.5.
22. Risk sizing at 7–10% of max drawdown (compare against $250 fixed).
