# Material settings record

Settings that have been **proven on this machine** by a test burn. This is the project's most
valuable record. Settings differ from one machine to the next, even between two of the same
model, so numbers from the internet are only a starting point for a test grid.

## How to use it

- **Proven** rows can be used directly.
- **Observed** rows come from one real burn, not yet repeated or bracketed by a test grid.
- **Starting point** rows are untested suggestions; run a test grid first (`tests/`).
- **Re-test** rows were proven before a hardware change (`MACHINE.md`, "Changes").
- A material is only listed once it is confirmed **safe to laser** (`SAFETY.md`).

Units: speed in **mm/min** (this machine's LightBurn setting, `MACHINE.md`), power in %,
interval in mm (or DPI for images).

## Cut and score

| Material | Thickness (mm) | Operation | Speed | Max power % | Min power % | Passes | Air assist | Kerf (mm) | Status | Date | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| | | | | | | | | | | | |

## Engrave (fill and line)

| Material | Operation | Speed | Max power % | Interval / DPI | Scan angle | Bi-directional | Status | Date | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Generic wood coaster (species not stated), no air assist | Fill | 2,200 | 45 | 0.1 mm | 0° | default | Observed | 2026-11-30 | Text: crisp, even, dark. |
| Generic wood coaster | Fill | 5,900 | 30 | 0.1 mm | 0° | default | Observed | 2026-11-30 | Light-medium tone, clean. |
| Generic wood coaster | Fill | 6,000 | 45 | 0.1 mm | 0° | default | Observed | 2026-11-30 | Medium-dark. |
| Generic wood coaster | Fill | 6,000 | 50 | 0.1 mm | 0° | default | Observed | 2026-11-30 | Medium-dark, slightly darker than 45%. |
| Generic wood coaster | Fill | 1,100 | 40 | 0.1 mm | 0° | default | **Too much** | 2026-11-30 | Charred, deep, smoke halo around it. Avoid. |
| Generic wood coaster | Line | 6,000 | 20 | — | — | — | **Too little** | 2026-11-30 | Broken, dotted line. |
| Olive powder-coated steel mug (final product), rotary | Fill, **4 passes** | **8,000** | **100** | 0.08 mm | — | yes | **Observed: best** | 2026-12-02 | Lightest: clean light steel grey, crisp edges. GRBL (dynamic power) device; mug weighted. |
| Olive powder-coated mug | Fill, 4 passes | 6,000 | 100 | 0.08 mm | — | yes | Observed | 2026-12-02 | Medium grey. |
| Olive powder-coated mug | Fill, 3 passes | 6,000 | 100 | 0.08 mm | — | yes | Observed | 2026-12-02 | Darkest of the three. |
| Lime powder-coated mug (Hydro Cell) | Fill | 2,500 | 50–100 | 0.08 mm | — | yes | Observed | 2026-12-02 | Dark bronze at every power; Bar Keepers Friend doesn't lighten it. 6,000 ×3 the most metallic. |

## Bleed (how far engraving spreads past its edges)

| Material | Settings | Bleed per edge | Thinnest line that marks | Date | Source |
| --- | --- | --- | --- | --- | --- |
| Coated aluminium bottle (rotary) | Fill 3,000 mm/min, 35–50%, 0.08 mm | ≈ 0.1 mm | 0.2 mm (faint) | 2026-12-02 | `tests/bleed-test/` |
| Olive powder-coated mug (rotary) | Fill 8,000 mm/min, 100%, 4 passes, 0.08 mm | **under 0.1 mm**; 0.2 mm gaps stay open | 0.2 mm (clear) | 2026-12-02 | `tests/bleed-test-mini/` |

## Image engrave

| Material | Dither mode | DPI | Speed | Max power % | Min power % | Image prep | Status | Date | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| | | | | | | | | | |

## Materials checked and ruled out

| Material | Why | Source |
| --- | --- | --- |
| PVC / vinyl | Chlorine gas | `SAFETY.md` |

## Rotary (roller)

Rotary jobs reuse the engrave settings above for the material, but speed is often reduced for
curved surfaces. Record the object, its diameter and the settings that worked.

| Object | Material / coating | Diameter (mm) | Operation | Speed | Max power % | Interval | Status | Date | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Cardboard tube | Brown cardboard | 54 | Line | 3,000 | 10 | — | **Too little** | 2026-12-01 | No mark at all (focus checked with the gauge). |
| Cardboard tube | Brown cardboard | 54 | Line | 3,000 | 25 | — | Observed | 2026-12-01 | Thin, clearly visible line. Enough for calibration marks. |
