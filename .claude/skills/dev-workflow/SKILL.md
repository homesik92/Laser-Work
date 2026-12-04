---
name: dev-workflow
description: This project's working-session methodology — the plan → draft → review → merge → test burn → close loop and its approval gates. Invoke at the start of ANY session that will change designs, LightBurn files, settings records or docs, before proposing a plan or producing a file. Also covers the laser-safety rule (Claude never starts a burn), the material-settings record, PR/merge rules, decision-log conventions (append-only + topic index), and the session close-out checklist. For starting a larger project from an idea, read design-methodology.md in this skill.
---

# Working Session Workflow

Every substantive session follows one loop:

**plan → draft → review → merge → test burn → record → close**

The gates below are firm. When a gate and expedience conflict, the gate wins; when genuinely unsure whether something clears a gate, ask rather than guessing.

**Who "the session owner" is.** The person driving the current session — the human you are talking to. They approve the plan, decide design forks, run the laser, and judge the burned piece.

**This copy is the project's own.** It began as an adaptation of `PRAXIS-Practice`'s vendored methodology (itself from `splankna-ios` → `homesik92/splankna-rebuild` → `fthiess/checkers-demo`), with the software-release machinery stripped and laser-specific rules added. Change it here, in a PR, like any other project document.

## The safety rule — Claude never starts a burn

This project's standing hazard is **fire and eye injury**, not data loss.

- Claude prepares files, settings and instructions. **The session owner presses Start, standing at the machine, every time.** Claude does not send a job to the laser, frame-and-fire, or trigger a run by any route — LightBurn's UI through computer use, a network/UDP command, a macro, or a script — even when asked to "just run it", and even in an unattended session.
- Every material entry in `MATERIALS.md` records whether the material is **safe to laser**. A material whose safety is unknown is treated as unsafe until checked against a current source. PVC, vinyl and anything else containing chlorine is never cut or engraved (it releases chlorine gas that harms people and corrodes the machine); see `SAFETY.md`.
- Settings Claude proposes for an untested material are a **starting point for a test grid**, never production settings, and are labelled that way.

⚠ No checker can enforce this. It rests on being written here and honoured.

## Gate 1 — Plan first

Discuss the piece before producing files: what it is, the material and its thickness, finished size, which operations (cut / score / engrave / image), and how it will be held on the bed. Propose a plan, then **wait for an unambiguous "go."** Clarifying answers are not approval.

- **The session owner decides genuine design forks** (style, size, material). Offer options with a recommendation; record the decision in `DECISIONS.md` as "Session owner's call" — by role, never by name.
- **Prefer the simple path.** One clean vector beats a clever one that needs three passes of cleanup in LightBurn.

## Gate 2 — Draft on a branch

- All work happens on a branch and lands through a PR. Never commit directly to `main`.
- **Source of truth is the editable vector** (`.svg`, or `.lbrn2` once settings are attached), never a raster export of it.
- **Layer colours follow LightBurn's palette** so an imported SVG lands on predictable layers. The project's convention is in `CLAUDE.md`.
- **Dimensions are real-world millimetres.** Every SVG sets `width`/`height` in `mm` with a matching `viewBox`, so it imports at true size. State the finished size in the project README.
- **Kerf and fit.** Anything that slots, joins or press-fits records the kerf value it was drawn for. A joint drawn without a measured kerf is labelled *unverified fit*.
- **Fonts become paths** before a design is called done, so it burns the same on any computer.
- **Never assert LightBurn behaviour from memory.** LightBurn changes between versions; check the current LightBurn documentation, cite the page for anything non-obvious, or flag it plainly as *unverified — from training data*.
- **This repository is public (D-2).** No personal information in files, commit messages, PR titles or bodies — and no customer photos, addresses, order details or pricing. Gifts and commissions are described by role ("a customer", "a family member"), and a design personalised with a real name, date or photo goes in the gitignored `private/` folder — commit the template with placeholder text instead.
- Grep the staged diff for secrets before pushing (`git diff --staged | grep -iE "password|secret|api_key|token"`).
- **Documentation is part of the work.** The project README, `MATERIALS.md` and the decision log are updated in the same PR as the files they describe.
- Anything noticed but deliberately not done gets a **GitHub issue**, not a TODO. The PR description ends with a short **"Didn't touch (intentionally)"** list.

## Gate 3 — Review before it reaches the machine

Before a file is handed over for burning, check it — rendered, not just read:

- [ ] Renders correctly (open the SVG / preview PNG and look at it).
- [ ] True size, in mm; fits the material and the bed (`MACHINE.md`).
- [ ] Every shape is on the intended layer; no stray or duplicate overlapping paths (a doubled path cuts twice).
- [ ] Cut shapes are closed; inner cuts will run before outer cuts (LightBurn's "cut inner shapes first" or the layer order).
- [ ] Text converted to paths.
- [ ] Settings come from `MATERIALS.md` and the material is marked safe — or the job is labelled a test.

For anything with a fit (boxes, inlays, joinery), have a separate agent check the dimensions arithmetic independently of the one who drew it.

## Gate 4 — Merge

Interactive sessions merge on a clean review and the session owner's go. With no CI, nothing merges automatically, and an unattended session **never merges** — it stops at the PR.

## Gate 5 — The test burn closes the loop

A design is not done at merge. It is done when the session owner has burned it and judged the result. Treat what they report as top priority: too light, charred edges, didn't cut through, wrong fit, misaligned. Diagnose, adjust through the same branch → PR loop, iterate.

**Record what worked.** Every test burn that settles a setting adds or updates a row in `MATERIALS.md` (material, thickness, operation, speed, power, passes, interval/DPI, air assist, date, result). This record is the project's most valuable artifact: it is what makes the next piece right first time.

Some things are the session owner's alone: running the laser, focusing, changing lenses or optics, cleaning, the exhaust and air assist, firmware and controller settings, and LightBurn licence or device setup.

## Gate 6 — Close out

- [ ] Anything that went wrong this session, and its fix, added to `LANDMINES.md`.

- [ ] Issues for completed work closed with evidence (a photo description or the settings used); issues filed for everything deferred.
- [ ] `DECISIONS.md` appended and `DECISIONS-INDEX.md` updated.
- [ ] `MATERIALS.md` updated from any test burns.
- [ ] `ROADMAP.md` ticks updated; a `SESSION-LOG.md` row added.
- [ ] Merged branches deleted.
- [ ] State plainly what was verified (rendered, measured) versus what wasn't (not yet burned).

## Rationalizations and red flags

| Rationalization | Reality |
|---|---|
| "It's a small change — skip the plan." | Small still gets a two-line plan and a "go." |
| "They asked me to start the job, so it's fine." | Claude never starts a burn. Hand over the file and the settings; the session owner presses Start at the machine. |
| "These settings are probably right for this material." | Untested settings are a test-grid starting point, labelled as such. |
| "That plastic is probably acrylic." | Unknown plastic is treated as unsafe until identified. |
| "I know where that LightBurn menu is." | Versions move menus. Check the docs or flag it unverified. |
| "The fit looks right on screen." | Fit depends on kerf. Measured kerf, or labelled unverified. |
| "I'll record the settings later." | The record is made from the test burn, in the same session. |

Red flags: settings stated with no source and no "test" label; a design shipped with live text instead of paths; an SVG with no units; a joint with no kerf; a burned piece reported as "done" with no `MATERIALS.md` row.

## The decision log

`DECISIONS.md` lets later sessions honour earlier conclusions.

- **Append-only; supersession by pointer.** Never rewrite a past entry's decision text. A change of direction is a new entry naming what it amends or supersedes. IDs: `D-n` for decisions, `N-n` for implementation notes.
- **Every entry records the Why.**
- **Attribute by role, not by name.**
- **Keep the topic index** (`DECISIONS-INDEX.md`) current in the same PR. Read the index first; jump to the governing entries rather than reading the whole log.

## Parallel sessions

If another session may be using this checkout, work in a git worktree (`git worktree add .claude/worktrees/<slug> -b <branch>`) and remove it at close-out.

## Model & effort guidance

- Planning a new project or a complex build (boxes, multi-part assemblies): strongest available model, high effort.
- Simple engraving layouts and settings lookups: standard effort.
- Fit-critical geometry: verify the arithmetic with a second, independent agent.

## Starting something bigger?

For a multi-part build or a product line, read `design-methodology.md` in this skill: seed → plan → review before any file is drawn.
