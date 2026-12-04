# Rotary orientation test: an "F"

| | |
| --- | --- |
| Status | ◑ ready to test |
| Purpose | Check that a rotary job comes out the right way round: not mirrored, not upside down |
| Size | 6 × 10 mm |

Symmetric test shapes (squares, lines) can't show mirroring. An "F" reads wrong if it is
flipped either way. Rotate it in LightBurn **exactly as the real design will be rotated**, burn
it somewhere that doesn't matter, then stand the object upright and read it.

- Reads correctly: the design will too.
- Mirrored (backwards): turn on **Mirror Output to Rotary** in Rotary Setup, or rotate the
  other way.
- Upside down: rotate the design 180°.

## Test burns

| Date | Object | Rotation used | Result |
| --- | --- | --- | --- |
| 2026-12-02 | Bottle, cap right | None; rotary mode was off | Sideways and backwards. Rotary Setup had reverted; mirror only works with rotary on. |
| 2026-12-02 | Bottle, cap right | Top toward the right of the screen; rotary on, mirror on | Reads the right way round, but upside down. **Rule: top toward the left.** Layer 02 had 2 passes by default; set 1. |
