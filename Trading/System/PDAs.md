---
type: system
area: trading
tags:
  - "system"
  - "pda"
aliases:
  - "PDA"
  - "Premium/Discount Arrays"
---

# PDAs (Premium/Discount Arrays)

PDAs he uses: FVG / imbalance / gap · Order block (OB) / CISD · Inverse FVG (IFVG) · EQ (50%) of a range.

- **Respecting** a PDA: price hits the level and moves out of it.
- **Disrespecting** a PDA: price moves right through it.

![[Concepts.png]]

| PDA | Respected | Invalidated |
|---|---|---|
| FVG / imbalance / gap | Wick into or through is fine if the close holds | A candle closes through it (becomes an IFVG) |
| Order block / CISD | Price can tap it several times | Price trades through it; a wick through the far end counts |
| EQ (50%) / OTE (0.62–0.79, 0.705 mid) | Price retraces there and moves out | Price moves back through the whole range without support |
| BPR | Overlap of an inverted FVG and the new opposing FVG | Treated like an FVG |

![[Respect vs disrespect.png]]

## CISD / OB
- **Bullish CISD:** close above the marked down-candle's open. **Bearish:** close below the marked up-candle's open.
- The OB runs from that open to the candle (or series) wick. Respect is judged by what the next candle(s) do.

![[CISD - OB.png]]
![[CISD - OB Invalidation.png]]

## IFVG
![[Bearish IFVG Retest.png]]

## Chart convention
White labeled lines (e.g. "30m + 15m ITL") mark the upper edge of a 30m FVG; after a strong move he expects a retrace to rebalance them.

> [!info] TTrades
> CISD = close through the open of the **series** of opposing candles into the level. See [[TTrades Concept Library#6. CISD (Change in State of Delivery)|CISD]], [[TTrades Concept Library#17. IFVG|IFVG]], [[TTrades Concept Library#23. ICT-era PD arrays (blocks, breakers, gaps)|PD arrays]].
