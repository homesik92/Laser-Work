# Material settings record

Settings that have been **proven on this machine** by a test burn. This is the project's most
valuable record. Settings differ from one machine to the next, even between two of the same
model, so numbers from the internet are only a starting point for a test grid.

## How to use it

- **Proven** rows can be used directly.
- **Starting point** rows are untested suggestions; run a test grid first (`tests/`).
- **Re-test** rows were proven before a hardware change (`MACHINE.md`, "Changes").
- A material is only listed once it is confirmed **safe to laser** (`SAFETY.md`).

Units: speed in mm/s (or mm/min, stated in the header if the controller uses it), power in %,
interval in mm (or DPI for images).

## Cut and score

| Material | Thickness (mm) | Operation | Speed | Max power % | Min power % | Passes | Air assist | Kerf (mm) | Status | Date | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| | | | | | | | | | | | |

## Engrave (fill and line)

| Material | Operation | Speed | Max power % | Interval / DPI | Scan angle | Bi-directional | Status | Date | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| | | | | | | | | | |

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
| | | | | | | | | | |
