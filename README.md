# Laser-Work

Laser engraving and cutting projects made with [LightBurn](https://lightburnsoftware.com/):
the designs, the LightBurn project files, and a record of the material settings that have
been proven on the machine.

## What's here

| Path | What it is |
| --- | --- |
| [SAFETY.md](SAFETY.md) | Laser safety rules and the materials that must never be lasered. |
| [MACHINE.md](MACHINE.md) | The laser's specifications and quirks. |
| [LANDMINES.md](LANDMINES.md) | Mistakes already made once, with the fix. |
| [PREFLIGHT.md](PREFLIGHT.md) | The check before every job. |
| [MATERIALS.md](MATERIALS.md) | Proven speed, power and pass settings by material and thickness. |
| [ROADMAP.md](ROADMAP.md) | What's planned and where each piece stands. |
| `projects/` | One folder per piece: source SVG, LightBurn `.lbrn2` file, preview, notes. |
| `designs/` | Reusable artwork and templates. |
| `tests/` | Material test grids and their results. |
| `assets/` | Third-party fonts and art, with sources and licences. |

## Opening a project in LightBurn

1. Open the project's `.lbrn2` file (File → Open), or import its `.svg` (File → Import) to
   lay it out yourself.
2. Check the layer settings against [MATERIALS.md](MATERIALS.md) for your material and thickness.
3. Focus, frame the job, and start it yourself, standing at the machine (see [SAFETY.md](SAFETY.md)).

Settings in this repository were proven on one particular machine ([MACHINE.md](MACHINE.md)).
On any other machine, treat them as a starting point and run a test grid first.

## Status

**Setting up.** See [ROADMAP.md](ROADMAP.md).

## License

[MIT](LICENSE). Third-party assets keep their own licences, listed in `assets/SOURCES.md`.

LightBurn is a trademark of LightBurn Software, LLC. This project is not affiliated with it.
