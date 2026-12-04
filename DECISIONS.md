# Decision log — Laser-Work

Append-only. See conventions in `.claude/skills/dev-workflow/SKILL.md` ("The decision log").
IDs: `D-n` for design decisions, `N-n` for implementation notes. Never rewrite a past entry's
decision text. A change of direction is a new entry that names what it amends or supersedes.

---

### D-1: A separate repository, scaffolded from PRAXIS-Practice's methodology

**Date:** 2026-11-30
**Decision:** Laser work is its own effort, in its own repository, separate from the session
owner's other projects. Its document set (README, CLAUDE.md, SEED, ROADMAP, DECISIONS and its
index, SESSION-LOG, CONTRIBUTING, LICENSE) and the vendored `.claude/skills/dev-workflow/` are
adapted from `PRAXIS-Practice`. The software-release machinery (CI, app stores, NAS deploys,
the ETS copyright rule) was dropped; a safety rule, a machine profile, a material-settings
record and SVG/LightBurn file conventions were added.
**Why:** The session owner asked for laser work as a separate effort "with all the appropriate
files", and the plan-first methodology is the one used across their other projects.
**Attribution:** Session owner's call.

### D-2: The repository is public

**Date:** 2026-11-30
**Decision:** The repository is public on GitHub, under the MIT licence. Because it is public:
attribution by role, never by name; no customer details, addresses, order prices or photos of
people; personalised designs live in the gitignored `private/` folder, with only a placeholder
template committed; no third-party logos or characters; every third-party asset's source and
licence is recorded in `assets/SOURCES.md`.
**Why:** The session owner said the laser project can be public. MIT matches the licence the
session owner's other public work used.
**Attribution:** Session owner's call (public). The licence choice is Claude's default and is
open to change.

### D-3: Claude never starts a burn

**Date:** 2026-11-30
**Decision:** Claude prepares designs, LightBurn files and settings, and may operate LightBurn's
interface for setup (importing, arranging, layer settings) when asked. It never starts, frames
with the laser firing, or otherwise triggers a job, by any route, in any session. The session
owner starts every job at the machine.
**Why:** An unattended or remotely started laser is a fire and eye-injury risk, and only the
person at the machine can see the bed, the focus and the material.
**Attribution:** Claude's recommendation, adopted at setup.

### D-4: The machine is a Longer RAY5 10W diode laser with a Y-axis roller rotary

**Date:** 2026-11-30
**Decision:** `MACHINE.md` describes a Longer RAY5 with the 10 W (optical) diode module, ≈450 nm,
400 × 400 mm working area, GRBL controller, set up in LightBurn as a GRBL device; plus Longer's
roller rotary, which takes over the Y-axis motor connection. Manufacturer figures are recorded as
*to confirm* until measured on the machine.
**Why:** The session owner listed the equipment. Its being a 450 nm diode on an open frame
settles three standing rules: eyewear must be rated for 450 nm; clear and blue acrylic cannot
be cut or engraved; and cutting depth per pass is limited, so thicker stock is multi-pass.
**Attribution:** Session owner's equipment; consequences derived from the laser type.

### D-5: The repository is the source of truth for settings; every job is checked before Start

**Date:** 2026-12-02
**Decision:** LightBurn's saved settings (projects, material library, Rotary Setup) are not
trusted. Before every job, the settings in LightBurn are checked against this repository
(`MATERIALS.md`, `MACHINE.md`, the project's README) using `PREFLIGHT.md`. Production runs do
this every time, not only the first time.
**Why:** The session owner has seen LightBurn reopen saved projects and library entries with
another file's settings, and on 2026-12-02 Rotary Setup was found at its defaults after a
restart, which left a rotary test mirrored.
**Attribution:** Session owner's call.

### D-6: Use LightBurn's "GRBL" device type (dynamic power), not "GRBL-M3"

**Date:** 2026-12-02
**Decision:** Set up a new LightBurn device of type **GRBL** for the RAY5 and use it instead of
the original **GRBL-M3 (1.1e or earlier)** device. Keep the old device in the list as a fallback
until the new one is proven. Rotary Setup and device settings are per device, so they are
re-entered on the new one and checked with `PREFLIGHT.md`.
**Why:** The controller reports GRBL 1.1 (2022 build) with laser mode on (`$32=1`), so it
supports dynamic power (M4): power drops automatically where the head slows. With GRBL-M3 the
laser stayed at full power while turning round at the end of each scan line, leaving darker
bands on a powder-coat ladder. LightBurn's own setup guide recommends the GRBL profile over
GRBL-M3.
**Attribution:** Claude's recommendation, from the controller's reported version and settings.
