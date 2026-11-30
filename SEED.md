# Seed document — Laser-Work

> **⚠ This is a Claude-drafted stand-in, not the project owner's own document.**
> The methodology (`.claude/skills/dev-workflow/design-methodology.md`, step 2) has the
> project owner write the seed. This draft captures only what was said when the repository
> was set up: that laser work should be its own effort, separate from the others, and public.
> Everything else is listed as an open question rather than guessed. **Edit it freely; it is
> meant to be overwritten.**

## Motivation

Laser work with LightBurn produces a lot of trial and error: which speed and power cut
3 mm plywood cleanly, what kerf a box joint needs, how a photo should be prepared for a
particular wood. Keeping designs, LightBurn files and proven settings in one place, with
Claude helping to draw, lay out and troubleshoot, should make each new piece faster and
more likely to come out right the first time.

## Goals

1. **A settings record that can be trusted.** Every material used gets a proven row in
   `MATERIALS.md`, from a test burn on this machine.
2. **LightBurn-ready files.** Designs arrive at true size, on the right layers, with text as
   paths, ready to open and run.
3. **Reusable designs.** Templates (boxes, coasters, signs, ornaments) that can be resized
   and re-personalised without starting over.
4. **Safe by default.** The safety rules in `SAFETY.md` are never traded for speed.

## Scope

**In scope:** vector design for cutting, scoring and engraving; image preparation for photo
engraving; LightBurn project files; material test grids; troubleshooting burn quality.

**Out of scope for now:** controlling the laser directly; selling or pricing (could become a
goal later; see below).

## Equipment

A Longer RAY5 10W diode laser and a Longer roller rotary for cylindrical objects (tumblers,
glasses, bottles). Details in `MACHINE.md` (D-4).

## Open questions for the project owner

- What is it mainly for: hobby and gifts, a small business, or both?
- Which materials will be used most?
- Are there particular projects already in mind?
- Should customer or commission work be tracked here at all, given the repository is public?
  (`private/` is gitignored for personalised files, but orders and pricing would need a
  private home.)
