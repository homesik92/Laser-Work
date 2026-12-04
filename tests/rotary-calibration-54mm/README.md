# Rotary calibration: 54 mm cardboard tube

| | |
| --- | --- |
| Status | ◑ ready to test |
| Material | Cardboard tube, 54 mm diameter |
| Purpose | Check the roller's `$101` (56) and Rotary Setup (roller 18 mm, 56.52 mm per rotation) |
| Size | 50 × 50 mm square, plus a 169.6 mm line (one full wrap of a 54 mm tube) |

## Settings (starting point, not proven)

| Layer | Operation | Speed | Power % | Passes |
| --- | --- | --- | --- | --- |
| Blue | Line | 3,000 mm/min | 10 | 1 |

If the mark is too faint to see, raise power in steps of 5%. Cardboard catches fire easily: watch it.

## Set-up

1. Roller fitted, `$101=56`, Rotary Setup: Roller, Y axis, 56.52, 18 mm, **object diameter 54**.
2. Import the SVG. Place it so the square sits on the tube.
3. Focus on the top of the tube.
4. Laser window: **Start From: Current Position**; jog the head to where the job should start.
5. Frame first (no laser) and watch the tube turn.

## Reading the result

- **Square:** the side running round the tube should be 50 mm. Measure it with a paper strip.
  If it isn't, new `$101` = 50 × 56 ÷ measured length (Longer's method). Repeat until it is.
  The other side (along the tube) is the X axis and should be 50 mm regardless.
- **Wrap line:** its two end ticks should meet in one straight mark. A gap means the wrap is
  short; an overlap means it's long.

## Test burns

| Date | Result | Change for next time |
| --- | --- | --- |
| 2026-12-01 | 3,000/10: no mark. | Raise power. |
| 2026-12-01 | 3,000/25: square and wrap line marked clearly. Along the tube: 2" (50.8 mm, correct). Around the tube: 1 11/16" (42.9 mm, **86%**). Wrap-line ticks 1 15/16" (49 mm) apart, more than the square predicts (about 24 mm), so the tube may also be slipping or walking on the rollers. | `$101` 56 → **65.3** (50 × 56 ÷ 42.9); weight the tube; re-run. |
| 2026-12-01 | `$101`=65.3, tube weighted: square 2" along, 1 15/16" (49.2 mm) around; wrap overlapped by 1/8" (3.2 mm, 1.9% too far). No sign of slipping. | `$101` → **64.1** (65.3 × 169.6 ÷ 172.8). Confirm on the next cylinder. |
