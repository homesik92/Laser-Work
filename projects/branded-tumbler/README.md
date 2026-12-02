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
3. **Remove slivers**: drop every polygon and hole under 0.01 mm² (below the laser's spot). The
   subtraction leaves zero-area pieces lying exactly on real outlines; LightBurn reports them as
   duplicate shapes, and in Fill mode a duplicate cancels the area it covers. Check that no two
   outlines lie within 0.05 mm of each other.
4. Scale to the finished width and write one even-odd filled path on a single layer.

Work from the original artwork, not from a PNG or a re-export, so the designer's geometry is
kept exactly.

## Plan

1. Orientation test (`tests/rotary-orientation-F/`) on the bottle.
2. The logo, 63.5 mm (2.5") wide, on the bottle's clear back, as a full rehearsal.
3. Powder-coat settings test on the tumbler's base.
4. The tumbler.
