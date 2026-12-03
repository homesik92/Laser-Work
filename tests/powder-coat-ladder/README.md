# Powder-coat removal ladder

| | |
| --- | --- |
| Status | ◑ ready to test |
| Purpose | Find the lowest power that removes powder coat cleanly to bare steel |
| Size | 61.5 × 10 mm: five 8 mm squares in a row, plus a small start marker |
| Placement | **Not rotated**: the row runs along the object, so the roller barely turns (safe with a handle) |

## Settings (starting points, not proven)

All Fill, 2,500 mm/min, interval 0.08 mm, 1 pass. The start marker is on layer 02.

| Layer | Square | Power |
| --- | --- | --- |
| 02 red | 1 (next to the marker) | 50% |
| 03 green | 2 | 65% |
| 04 yellow | 3 | 80% |
| 05 orange | 4 | 90% |
| 06 cyan | 5 | 100% |

## Reading the result

For each square: is the colour **fully** gone (bright, even steel), or is there a haze or
speckle of coating left? Wipe it with a damp cloth first: loose residue can look like
unremoved coating. The lowest clean square is the setting to build on; if none is clean, the
next test is slower speed or two passes.

## Test burns

| Date | Object | Result | Next |
| --- | --- | --- | --- |
| 2026-12-02 | Lime Hydro Cell mug, 92.0 mm | All five squares sharp-edged but **dark grey/black, not bright steel**. 50% and 65% show darker bands at two opposite edges; 80–100% look the same. | Wipe/clean test (soot or not?); check `$I`/`$32` and overscan; then a second-pass or slower test if it stays dark. |
| 2026-12-02 | Same mug, beside the first; new **GRBL (dynamic power)** device | No visible end-of-line bands on the low squares. 90–100% show a bronze, metallic sheen; a bright ledge along square edges suggests the coating is removed down to metal. Still dark overall. | Cleaning test, then a second pass if needed. |
| 2026-12-02 | Same mug | **Scrubbed the 90% square with Bar Keepers Friend: no change**, still dark bronze like 100%. Not soot: the steel is heat-tinted, or a dark layer under the colour coat remains. | Same file re-used with new settings: faster, more passes, crosshatch (below). And one square on the black mug. |

### Run 3 result (2026-12-02)

- **6,000 mm/min, 100%, 3 passes (layer 05): the most metallic, reflective square so far**: lighter, silvery-bronze, catching the light like metal.
- 2,500 ×2, 4,000 ×2, 6,000 ×2: still dark.
- **Registration errors**: the crosshatch square (06) has a sheared extra slab hanging off one side, and the 2-pass square (02) has an extra sliver. The mug moved between passes; crosshatch makes the roller swing back and forth for every line, which is where it slips most.

### Run 3 settings (same file, new layer settings)

| Layer | Speed | Power | Passes | Other |
| --- | --- | --- | --- | --- |
| 02 | 2,500 | 100% | 2 | |
| 03 | 4,000 | 100% | 2 | |
| 04 | 6,000 | 100% | 2 | |
| 05 | 6,000 | 100% | 3 | |
| 06 | 2,500 | 100% | 1 | Crosshatch on |
