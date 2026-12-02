# Roadmap — Laser-Work

**Status legend:** ☐ not started · ◐ in progress · ☑ done and test-burned

Deferred work and ideas are tracked as **GitHub issues**, not in this file.

## Phase 0: Set up

| # | Task | Status |
| --- | --- | --- |
| 0.1 | Repository scaffold: docs, safety rules, workflow (D-1) | ☑ |
| 0.2 | Project owner corrects `SEED.md` | ☐ |
| 0.3 | Fill in `MACHINE.md`: model and rotary recorded (D-4); focus distance, origin, air assist, extraction, speed units still to confirm; LightBurn 2.2.01 recorded; no air assist or extraction | ◐ |
| 0.7 | Buy a LightBurn licence before the trial ends (~2026-12-18). **Core** covers GRBL machines like the RAY5; Pro adds DSP and galvo controllers the RAY5 doesn't use. Session owner's purchase | ☐ |
| 0.6 | Calibrate the rotary: roller diameter, steps per rotation, a test wrap that meets itself. `$101` 64.1: within 2% on a weighted cardboard tube and on a water-filled bottle | ☑ |
| 0.4 | Confirm the layer colour convention against the current LightBurn docs and the installed version; record it as a decision. Layers 01–06 verified by import (CLAUDE.md); 00 and guide green still to check | ◐ |
| 0.5 | Turn on branch protection for `main` (session owner, in GitHub settings) | ☐ |

## Phase 1: Material library

| # | Task | Status |
| --- | --- | --- |
| 1.1 | Pick the first three materials to prove | ☐ |
| 1.2 | Test grid (speed × power) for each, cut and engrave; record results in `MATERIALS.md` | ☐ |
| 1.3 | Measure kerf for each cut material | ☐ |
| 1.4 | Focus and scan-offset checks, if the machine needs them | ☐ |

## Phase 2: First projects

| # | Project | Material | Status |
| --- | --- | --- | --- |
| 2.1 | Branded tumbler (`projects/branded-tumbler/`): rehearsal on a bottle, then the tumbler | Powder-coated steel | ◐ |

## Phase 3: Templates

Reusable, parameterised designs (box generator, coaster set, sign blanks) once the first
projects show which shapes recur.
