# Landmines

Things that have already gone wrong once, or nearly did, with the cause and the fix. Read this
before a session that touches LightBurn, the rotary or a new design. Add to it the same day a new
one is found. The full story behind each is in `MACHINE.md`, `DECISIONS.md` or the test folder named.

## LightBurn

| Landmine | What happens | Do this |
| --- | --- | --- |
| **Saved settings don't stay saved** (D-5) | Projects and library entries reopen with another file's settings; Rotary Setup was found reset to defaults after a restart. | Check every job against the repo with `PREFLIGHT.md`. Never trust what LightBurn shows as saved. |
| **Imported colours take the open project's layer settings** | An imported blue shape landed on layer 01 at 1,100 mm/min, the leftover setting that charred a coaster; layer 02 arrives as "2mm cut" with **2 passes**, even in a new file. | File → New before importing, then set every layer by hand from the project README. |
| **A dialog closed with Cancel keeps nothing** | Rotary Setup looked right on screen but was never applied. | Close with **OK**, then look for the rotary indicator in the bottom-right corner. |
| **Menus moved in 2.x** | Old guides say Edit → Machine Settings. | **Laser Tools → Machine Settings** and **Laser Tools → Rotary Setup** (Cmd+Shift+R). On a Mac the menus are in the bar at the top of the screen. *Device Settings* is a different window. |
| **Console vs Terminal** | Typing `$101` in the Mac's Terminal app does nothing. | Use LightBurn's own **Window → Console**, with the laser connected. |
| **Duplicate-shape warning on Start** | In Fill mode a duplicate outline cancels the area it covers. | Cancel and fix the file (see Designs below). Don't press Continue. |
| **Start From: Absolute Coords on a rotary** | Places the job by canvas position, which means nothing on a turning object. | **Current Position**, job origin centre, head moved to the spot first. |

## Rotary (roller)

| Landmine | What happens | Do this |
| --- | --- | --- |
| **The manual's `$101` is wrong for this roller** | 56 (Longer's V1.0 manual) turned the roller only 86% as far as it should. | **64.1** with the roller; **80** on the flat bed. Change it in the Console, then home. |
| **Forgetting to switch `$101` back** | Flat jobs come out stretched or squashed along Y. | Part of `PREFLIGHT.md`: check `$101` matches the set-up every job. |
| **Light objects slip** | An empty cardboard tube and an empty bottle both fell behind the rollers. | Weight them: coins or rice inside, or fill a bottle to the top with water, capped tight and dried outside. |
| **A tape measure across a cylinder reads low** | On three mugs, measuring straight across came out 0.1–0.15" under the diameter worked out from the circumference. | Use the paper-strip circumference; use the tape across only as a sanity check. |
| **The size an object is sold as is wrong** | A bottle sold as 2.5" was 2.88"; its wrap line fell 1 1/8" short and looked like a calibration fault. | Measure the **circumference with a paper strip**, never the diameter across, never the label. |
| **Multi-pass and crosshatch on a roller misregister** | A second pass landed offset from the first, and a crosshatch square came out sheared: the object slipped while the roller swung it back and forth. | Weight the object for every multi-pass job; avoid crosshatch on the roller (it scans around the object, the worst case for slipping). |
| **Mirror Output to Rotary only works with rotary on** | With rotary off, the "mirror on" switch did nothing and the test came out backwards. | Enable Rotary **and** Mirror. |
| **Which way to rotate the design** | Unrotated it went on sideways; rotated top-right it went on upside down. | Cap (object's top) on the **right**, mirror on: rotate the design 90° with **its top toward the LEFT of the screen**. Prove it with the "F" test (`tests/rotary-orientation-F/`) on any new set-up. |
| **Phone cameras won't focus on a plain shiny cylinder** | Close photos of fine test patterns come out blurred. | Lay a scrap of printed paper next to the pattern for the camera to focus on. |
| **Symmetric test shapes hide mirroring** | Squares and lines looked fine while the set-up was mirrored. | Use an asymmetric shape (the "F") before any real design. |

## Laser and materials

| Landmine | What happens | Do this |
| --- | --- | --- |
| **Darker bands at the ends of scan lines** | On a power ladder, the low-power squares had darker bands along two opposite edges: the head slows to turn round there, and with the GRBL-M3 (constant power) device it keeps full power while slow. | Add overscan to the layer, or (if the firmware is GRBL 1.1f+ with `$32=1`) use LightBurn's GRBL device type, which scales power with speed (M4). |
| **Below the diode's threshold** | 10% at 3,000 mm/min left no mark at all on cardboard. | Start tests at 20–25% and work down. |
| **The focus gauge's 2" is not the beam gap** | Mistaken for a 2" laser-to-material gap. | The 2" gauge is measured from a reference above the module; the real gap is much shorter. Use the gauge as designed. |
| **Slow fills char wood** | 1,100 mm/min fill charred and smoke-stained a coaster. | Fills on wood around 6,000 mm/min; text slower. Masking tape stops smoke staining. |
| **No air assist** | Cut edges char; slow multi-pass cuts are where flare-ups start. | More fast passes rather than fewer slow ones; stay with the machine. |
| **Powder coat may not come off bright on a diode** | On a lime Hydro Cell mug, every power from 50 to 100% left a dark bronze square, and Bar Keepers Friend didn't lighten it. | Don't assume bright steel. Test the actual product: faster speeds with more passes and crosshatch give less heat per pass. |
| **Shading by power doesn't carry to powder coat** | Coating comes off or it doesn't; low power looks patchy. | One tone, or shading by pattern, tested on the real coating. |
| **A substitute coating is not the real one** | Anodized or painted aluminium strips far more easily than powder coat. | Test settings on the actual product's coating (a tumbler's base). |

## Designs

| Landmine | What happens | Do this |
| --- | --- | --- |
| **Logos built from painted-over white shapes** | A laser ignores paint order, so the white loop would vanish under the fill. | Flatten from the original `.ai`: subtract white shapes in paint order (`projects/branded-tumbler/`). |
| **Specks smaller than the laser can mark** | A logo's dry-brush fringe left a pink haze: specks under ~0.2 mm partly lift the coating instead of removing it. | Filter out engraved pieces narrower than 0.2 mm at the finished size; recheck whenever a design is scaled down. |
| **Slivers from the subtraction** | ~200 zero-area outlines lay on real ones; LightBurn flagged 59 duplicates. | Drop every polygon and hole under 0.01 mm²; check no outlines lie within 0.05 mm. |
| **Shapes on the same Fill layer cut holes in each other** | A cup outline inside a square on the same layer left unburned streaks. | Overlapping shapes that should both burn go on separate layers. |
| **Tracing debris on a disabled layer** | 29 specks sat on an output-off layer, invisible until the file was read. | Read the `.lbrn2` (it's XML) or show all layers before calling a file clean. |
| **Retyping a brand's wordmark** | Brand rules forbid it; the coaster file's wordmark was a different trace. | Use only the brand's own logo files; never retype or approximate. |
| **Splitting a logo into parts can drop pieces** | Sorting shapes into "squares" and "lettering" by position lost the tall "l" and "k" stem, which started beside the squares. | Assign every piece to exactly one group by construction, and assert the group counts add up to the total. Look at the preview letter by letter. |
| **A replaced file that wasn't replaced** | A corrected design written over the old one on the session owner's computer arrived as the old content with a new date. | Give every revision a new file name, and check its contents on the computer (e.g. count its outlines) before handing it over. |
| **A logo in a public repo** | The repository is public (D-2). | Logo files stay on the session owner's computer or in `private/`; the repo records only the method. |
