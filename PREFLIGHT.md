# Pre-flight checklist

Run this before **every** job, from the values in this repository, not from what LightBurn shows
as saved (D-5). LightBurn has been seen to lose or swap settings between sessions: project and
library settings reopening with another file's values, and Rotary Setup found at its defaults.

The settings to check against live in `MATERIALS.md`, `MACHINE.md` and the project's own
`README.md`.

## Machine

- [ ] Laser connected; LightBurn's status says Ready.
- [ ] `$101` matches the set-up (type `$101` in the Console): **80** on the flat bed,
      **64.1** with the roller fitted. Home the laser after changing it.
- [ ] Focus set with the gauge on the surface being engraved (on a cylinder: the top of it).

## LightBurn

- [ ] **Rotary Setup** (flat bed: Enable Rotary **off**). With the roller: Roller · Enable Rotary
      **on** · Mirror Output to Rotary **on** · Y axis · 56.52 mm per rotation · 18 mm roller.
      Closed with **OK**, and the rotary indicator shows in the bottom-right corner.
- [ ] **Every layer** against the project README: mode (Line / Fill / Image), speed, power,
      passes, interval, and Output on or off.
- [ ] No unexpected layers or shapes (hidden layers still count towards framing).
- [ ] Design size and rotation as the project README says.
- [ ] **Start From** and **Job Origin** as the project README says (rotary: Current Position,
      centre).
- [ ] Frame, and watch the whole outline stay where it should.

## Object

- [ ] Sits level and steady; on the roller, square to the X axis and weighted if light.
- [ ] Surface clean and dry.

## Safety (SAFETY.md)

- [ ] Everyone in the room wearing 450 nm eyewear.
- [ ] Ventilation open; extinguisher in reach.
- [ ] Someone stays with the laser for the whole job.

## Tip

LightBurn can show a checklist before each job: Device Settings → Basic Settings →
**Enable Job Checklist** → Edit. Putting the LightBurn and safety items there makes the check
part of pressing Start.
