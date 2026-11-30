# Safety

These rules come before every other consideration in this project. They are general laser-safety
practice, not a substitute for the laser manufacturer's manual, which the session owner should
treat as the authority for their machine.

## Who runs the laser

- **Claude never starts a burn** (D-3). Claude prepares the file and the settings; the session
  owner starts the job, standing at the machine.
- **Never leave a running laser unattended.** Fires on laser cutters start quickly, usually from
  a flare-up on the material or from built-up debris.
- Keep a suitable **fire extinguisher** within reach, and know how to stop the machine quickly
  (emergency stop, power off).

## Eyes

- **This machine is an open-frame 450 nm diode laser (D-4): everyone in the room wears eyewear
  rated for 450 nm (look for OD 5+ at 445–455 nm) whenever the laser can fire.**
- Use the enclosure as designed, or **eyewear rated for the laser's specific wavelength**
  (CO₂ ≈ 10,600 nm, diode ≈ 445–455 nm, fibre ≈ 1,064 nm). Eyewear for one wavelength does
  not protect against another.
- Never defeat lid or door interlocks.

## Air

- **Ventilation or fume extraction runs for every job.** Laser smoke from wood, leather and
  acrylic is harmful to breathe.
- **Air assist** reduces flare-ups and charring when cutting. **This machine has none
  (`MACHINE.md`)**, so watch cuts closely, especially slow multi-pass cuts in wood, which are
  where flare-ups start.
- **This setup has no fume extraction**, only a space ventilated on two sides. Keep both sides
  open during and after a job, stay out of the smoke plume, and prefer materials with milder
  smoke (solid wood, card, leather) over heavy smokers (MDF, acrylic) until there is extraction.

## Materials

**Never laser** (dangerous fumes, fire, or machine damage):

| Material | Why |
| --- | --- |
| PVC, vinyl, pleather/faux leather, anything with chlorine | Releases chlorine gas; harmful to people, corrodes the machine. |
| Polycarbonate / Lexan | Burns and discolours rather than cuts; catches fire. |
| ABS | Melts; releases hydrogen cyanide fumes. |
| HDPE | Melts and catches fire. |
| Polystyrene foam | Catches fire easily. |
| Fibreglass, coated carbon fibre | Harmful fumes. |
| Unknown plastics | Treat as unsafe until identified. |

**Cannot be done on this machine** (a 450 nm diode): clear, translucent or blue acrylic (the
beam passes through), cutting metal, bare glass without a marking coating.

Generally safe with ventilation (check the specific product): untreated wood, plywood (glue
type matters), MDF (heavy smoke), cast and extruded acrylic, paper and card, cotton and felt,
genuine vegetable-tanned leather, cork. Glass, stone, slate, anodised aluminium and coated
metals are engrave-only and depend on the laser type.

⚠ This list is from general knowledge and should be checked against a current source (the
machine maker's materials guide or the LightBurn documentation) before a material is marked
safe in `MATERIALS.md`.

## When something goes wrong

A sustained flame (beyond the brief flash at the beam): stop the job, keep the lid closed to
starve it of air, and use the extinguisher if it does not go out. Do not restart the same job
until the cause (too slow, too much power, no air assist, debris) is understood.
