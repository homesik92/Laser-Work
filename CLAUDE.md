# Project instructions — Laser-Work

Laser engraving and cutting with **LightBurn**: designs, LightBurn project files, material
settings that have been proven on the machine, and the notes that make the next piece right
first time.

Read in this order:

1. **[SAFETY.md](SAFETY.md)**: the rules that are never traded for convenience.
2. **[MACHINE.md](MACHINE.md)**: what the laser is and what it can do. Until it is filled in,
   ask the session owner rather than assuming a laser type, wattage or bed size.
3. **[MATERIALS.md](MATERIALS.md)**: the settings record. Use proven rows; anything else is a test.
4. **[LANDMINES.md](LANDMINES.md)**: what has already gone wrong, and the fix. Add new ones the
   same day they are found.
5. **[PREFLIGHT.md](PREFLIGHT.md)**: the check before every job. LightBurn's saved settings
   are not trusted (D-5); hand the session owner the values to check against.
6. **[ROADMAP.md](ROADMAP.md)**: what's next. **[DECISIONS-INDEX.md](DECISIONS-INDEX.md)** to find
   the decisions that govern what you're about to touch.

The working methodology is vendored at `.claude/skills/dev-workflow/`. Invoke it before any
session that changes designs, LightBurn files, settings or docs.

## Claude never starts a burn (D-3)

Claude prepares files and settings. The session owner presses Start, at the machine, every time.
This holds for every route to the laser: LightBurn through computer use, network commands,
macros, scripts. It holds in unattended sessions and when asked directly.

## This repository is public (D-2)

- Attribute by role ("the session owner", "a customer"), never by name.
- No personal information, customer details, addresses, order prices or photos of people.
- Personalised designs (real names, dates, photos) go in `private/`, which is gitignored.
  Commit the template with placeholder text.
- No credentials, licence keys or LightBurn licence information anywhere.

## Copyright and trademarks

Only original artwork, artwork the session owner has the rights to, or clearly licensed work
(public domain, CC0, or a licence that allows this use, recorded in the project README).
No logos, characters or brand marks belonging to others, even for personal pieces, because this
repository is public. Record the source and licence of every third-party asset in
`assets/SOURCES.md`.

## Layout

| Folder | Holds |
| --- | --- |
| `projects/<slug>/` | One folder per piece or product: its `README.md` (material, size, settings, status), the source `.svg`, the `.lbrn2` file, and a preview `.png`. |
| `designs/` | Reusable artwork and templates not yet tied to a project. |
| `tests/` | Material test grids and their results (feeds `MATERIALS.md`). |
| `assets/` | Third-party fonts, clip art and images, each listed in `assets/SOURCES.md`. |
| `private/` | Gitignored. Personalised and customer work. |

Project folder names are lowercase-with-hyphens: `projects/coaster-set-walnut/`.

## File conventions

- **SVG is the editable source**; `.lbrn2` is the LightBurn project with settings attached.
  LightBurn's `.lbrn2` is XML, so it diffs in git. Commit both.
- **Units are millimetres.** Every SVG sets `width="…mm" height="…mm"` with a matching `viewBox`
  so it imports at true size.
- **Text is converted to paths** before a design is called done.
- **Layer colours** (an SVG stroke colour lands on the matching LightBurn layer):

  | Operation | Colour | LightBurn layer |
  | --- | --- | --- |
  | Cut | `#000000` black | 00 |
  | Score / line engrave | `#0000FF` blue | 01 |
  | Fill engrave | `#FF0000` red | 02 |
  | Image engrave | raster on its own layer | — |
  | Guides, not burned | `#00FF00` green, set to Output off | 03 |

  **Verified in LightBurn 2.2.01 (2026-12-01)** by importing test SVGs: `#0000FF` → 01,
  `#FF0000` → 02, `#00E000` → 03, `#D0D000` → 04, `#FF8000` → 05, `#00E0E0` → 06. Not yet checked:
  `#000000` → 00 and pure `#00FF00` (use `#00E000` for layer 03 until it is).
  An imported colour takes the settings that layer already has in the open project, so import
  into a new project (File → New).

- **Preview** every design as a PNG (`preview.png`) and look at it before calling it done.
- Strokes for cut/score lines are thin (0.1 mm); LightBurn burns the path, not the stroke width.

## Verification

There is no build or CI. A design passes when it has been rendered and looked at, measured
against `MACHINE.md` and the material, and checked against the Gate 3 list in the workflow skill.
It is **done** only after the session owner's test burn, and its settings are in `MATERIALS.md`.

## Git

Branch → PR → merge, never commit to `main`. Commit identity is the GitHub `noreply` address
(`CONTRIBUTING.md`). Commit messages describe the work by role and object, never by person.
