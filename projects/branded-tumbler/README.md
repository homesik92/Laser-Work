# Branded tumbler (logo kept private)

| | |
| --- | --- |
| Status | ◐ drafting: practising on a coated aluminium bottle first |
| Object | Powder-coated tumbler (measurements to come) |
| Artwork | An organisation's logo, from its official vector artwork. **Not in this repository** (D-2): the working files live on the session owner's computer. |

## Preparing a logo with painted-over shapes for the laser

The official artwork builds its design by painting white shapes over coloured ones. A laser
ignores paint order, so the file is flattened to one tone first:

1. Open the original `.ai` as a PDF and export it to SVG with `pdftocairo -svg`, which also
   turns live text (the tagline) into outlines.
2. Walk the shapes in paint order: union every coloured shape, subtract every white one.
3. **Speck filter**: drop every engraved piece narrower than 0.2 mm everywhere (the thinnest
   line the laser marks cleanly). Below that, coating partly lifts and discolours (seen as a
   pink haze) instead of coming off. Re-run at every new size: shrinking a design makes more
   pieces fall under the limit.
4. **Remove slivers**: drop every polygon and hole under 0.01 mm² (below the laser's spot). The
   subtraction leaves zero-area pieces lying exactly on real outlines; LightBurn reports them as
   duplicate shapes, and in Fill mode a duplicate cancels the area it covers. Check that no two
   outlines lie within 0.05 mm of each other.
5. Scale to the finished width and write one even-odd filled path on a single layer.

Work from the original artwork, not from a PNG or a re-export, so the designer's geometry is
kept exactly.

## Practice mugs (smaller than the final tumblers)

| Mug | Use | Height | Straight section | Circumference | Diameter (from circumference) | Ends |
| --- | --- | --- | --- | --- | --- | --- |
| Green (replaces purple) | Coating tests (ladder, bleed) | 8 7/8" | ≈ 6.5" (165 mm) | **11 3/8" (288.9 mm)** | 92.0 mm (3.62"); tape across read 3.5" | Rounded: 1 1/2" top, 5/8" bottom |
| **Olive green (final mug)** | The product | 9 5/8" | 6 7/8" (174.6 mm) | **11 1/16" (281.0 mm)** | 89.4 mm (3.52"); tape across read 3 3/8" | — |
| Purple, powder-coated (withdrawn) | — | 9" | ≈ 7.5" (190 mm) | **11 7/8" (301.6 mm)** | 96.0 mm (3.78") | Rounded: 7/8" top, 11/16" bottom |
| Black | Prototype of the two-sided design | 8 3/8" | ≈ 6.5" (165 mm) | **9 15/16" (252.4 mm)** | 80.3 mm (3.16"); far side 126.2 mm round | Rounded: 1 3/4" top, 1/8" bottom |

## Final design direction (from the brand owner, 2026-12-02)

- **Side A:** the four-square symbol with its loop, without the wordmark.
- **Side B, opposite:** the wordmark, turned 90° (running up the cup) and larger.

Brand rules that apply: the four squares are never separated and never shown without the loop;
the wordmark only ever comes from the official artwork, never retyped.

Settled 2026-12-02 (session owner): **no tagline**; the wordmark reads **bottom to top**; the
mug has **no handle**, so the wordmark goes exactly opposite the symbol by a half-turn jog
(140.5 mm on the olive mug). Sizes: two options shown at scale (A: 2.25" symbol / 4.5"
wordmark; B: 2.5" / 5"), awaiting a choice.

## Final job: olive mug, option B

File (session owner's computer): `olive-final-symbol-wordmark-B.svg`, 55 objects. One upright,
unrolled layout: symbol 2.5" (63.5 mm) wide; wordmark only, bottom to top, 5" (127 mm) long;
centres exactly 140.5 mm apart (half of 281.0 mm), so one job puts them opposite each other.
Speck filter applied (17 specks); no bleed compensation.

| Setting | Value |
| --- | --- |
| Device | RAY5 GRBL (dynamic power) · Enabled Mode(s): Rotary |
| `$101` | 64.1 |
| Rotary Setup | Roller · Enable on · Mirror on · Y · 56.52 · 18 mm · object 89.4 mm · OK |
| Layer 02 | Fill · 8,000 mm/min · 100% · **4 passes** · interval 0.08 |
| Rotation | 90°, top toward the left (reads ≈ 127.0 × 189.6 mm after rotating) |
| Start From / Job Origin | Current Position / centre |
| Head | Over the middle of the 6 7/8" straight section (3 7/16" from either end) |
| Mug | Filled with water, lid tight, outside dry; the test squares facing up at the start, so the designs land a quarter-turn either side of them |

## Olive mug coating (the product)

**8,000 mm/min, 100%, 4 passes, 0.08 mm, Fill** gives a clean light steel grey (2026-12-02).
Faster with more passes comes out lighter: 6,000 ×4 medium grey, 6,000 ×3 darker. Weight the mug
for every multi-pass job. The machine's top speed is 10,000 mm/min, so there is a little room left
in the same direction.

Bleed on the olive coating is **under 0.1 mm per edge** (all gaps down to 0.2 mm stay open;
0.2 mm lines mark clearly), so the final files need **no bleed compensation**, only the speck
filter.

## Prototype draft (black mug), 2026-12-02

Files on the session owner's computer: `proto-black-symbol-57mm-v2.svg` (symbol, 2.25" wide,
40 objects; v2 drops 18 specks narrower than 0.2 mm from the loop's ragged fringe, 0.04% of
the engraved area; v1 retired) and `proto-black-wordmark-114mm.svg` (wordmark only, reads bottom to top, 4.5"
long, 12 objects). Drawn upright; rotate top-left as usual. No bleed compensation until the
purple mug's coating has been tested. Placement: burn one, then jog **126.2 mm** in Y (half the
circumference) and burn the other, so they land exactly opposite. Defaults to confirm: no
tagline, bottom-to-top, sizes.

## Rehearsal results

| Date | Object | Settings | Result |
| --- | --- | --- | --- |
| 2026-12-02 | Coated aluminium bottle, 63.5 mm wide logo | Fill 3,000 mm/min, 50%, 1 pass, 0.1 mm interval; rotary on, mirror on, top toward the left | Upright, the right way round, well placed. The gaps between the squares and the loop lines came out narrower than drawn, so the squares look heavy; the letters look thin and the tagline faint next to a printed cup. Likely bleed (engraving spreading past its edges) plus low silver-on-lime contrast. |

## Artwork versions (files on the session owner's computer)

| File | Change | Outlines |
| --- | --- | --- |
| `…-63.5mm-clean.svg` | Flattened from the original `.ai`, slivers removed | 85 |
| `…-63.5mm-comp1.svg` | **Withdrawn**: dropped the "l" and the "k" stem (pieces that started beside the squares were assigned to no group) | 73 |
| `…-63.5mm-comp1b.svg` | For ~0.1 mm bleed: squares inset 0.10 mm per edge (gaps back to ~1.0 mm); tagline outset 0.05 mm per edge (strokes ~0.25 → ~0.35 mm); wordmark unchanged | 73 |

Measured at 63.5 mm wide: gaps between the squares ≈ 1.0 mm; loop lines mostly over 0.6 mm;
wordmark strokes 0.7–0.86 mm; tagline strokes 0.20–0.26 mm (at the laser's limit, hence faint).

## Settings for the next rehearsal (bottle, comp1)

| What | Value |
| --- | --- |
| `$101` | 64.1 |
| Rotary Setup | Roller · Enable on · Mirror on · Y · 56.52 · 18 mm · object 73.3 mm; closed with OK |
| Layer 02 | Fill · 3,000 mm/min · **40%** · 1 pass · interval **0.08** mm |
| File | `…-63.5mm-comp1b.svg` (75 objects) |
| Placement | Rotated 90°, top toward the left · Start From Current Position · job origin centre |

| 2026-12-02 | Coated aluminium bottle, comp1b | Fill 3,000 mm/min, 40%, 1 pass, 0.08 mm | Gaps between the squares open and even; loop lines crisp at full width; wordmark clear. **Pink haze at the loop's ragged left tail**: specks below ~0.2 mm only partly lift the coating and discolour it. Led to the speck filter. |

## Plan

1. Orientation test (`tests/rotary-orientation-F/`) on the bottle.
2. The logo, 63.5 mm (2.5") wide, on the bottle's clear back, as a full rehearsal.
3. Powder-coat settings test on the tumbler's base.
4. The tumbler.
