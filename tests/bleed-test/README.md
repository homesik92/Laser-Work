# Bleed test

| | |
| --- | --- |
| Status | ◑ ready to test |
| Purpose | Measure how far engraving spreads past its edges ("bleed") on a given coating, so designs can be compensated by measured amounts |
| Size | 46.6 × 34.4 mm |

Three rows, one per power level (layers 02, 03, 04). Each row has four sets, left to right:

| Set | What it shows | Widths |
| --- | --- | --- |
| A, vertical bars | The thinnest line that marks, and how much lines grow | 0.2, 0.3, 0.5, 0.8, 1.0 mm, thinnest on the left |
| B, vertical gaps | The narrowest unengraved gap that stays open | same, narrowest on the left |
| C, horizontal bars | As A, in the other direction | thinnest at the top |
| D, horizontal gaps | As B, in the other direction | narrowest at the top |

The small square marks the start of each row. On a rotary, vertical (as drawn) runs along the
object once the design is rotated, so A/B and C/D test the two scan directions separately.

## Settings

All layers Fill, interval 0.08 mm, 1 pass.

| Object | Speed | Layer 02 | Layer 03 | Layer 04 | Status |
| --- | --- | --- | --- | --- | --- |
| Coated aluminium bottle | 3,000 mm/min | 35% | 40% | 50% | Starting point |
| Powder-coated tumbler | — | — | — | — | Run a removal ladder first; then use the lowest clean power and two steps above it |

## Reading the result

For each row: the narrowest gap in B and in D that is still clearly open, and whether the
0.2 mm bars in A and C marked at all. A phone photo taken straight on, close, with a ruler in
frame, is enough. Bleed per edge is roughly half the narrowest gap that closed.

## Test burns

| Date | Object | Row powers | Narrowest open gap (B / D) | Thinnest bar (A / C) | Notes |
| --- | --- | --- | --- | --- | --- |
| 2026-12-02 | Coated aluminium bottle, 3,000 mm/min, 0.08 mm interval, rotated top-left | Two of three rows found (35/40/50%; which two not yet confirmed) | 0.2 mm just open in one row, closed in the other; 0.3 mm and wider open in both directions | 0.2 mm marks, faintly, in both directions | **Bleed ≈ 0.1 mm per edge** on this coating; little difference between the two rows. Read from photos with a printed scrap beside the pattern for the camera to focus on. |
