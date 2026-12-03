# Machine profile

What the laser is and what it can do. Every design and every setting depends on this page.
Fields marked _to confirm_ are from the manufacturer's listings, not yet checked on this machine;
ask the session owner rather than assuming them. Recorded as D-4.

## Laser: Longer RAY5 10W

| Field | Value |
| --- | --- |
| Make and model | Longer RAY5, 10W laser module |
| Laser type | **Diode**, blue, ≈450 nm |
| Optical power | **10 W** (the "60W" in the listing is the module's electrical input, not the beam power) |
| Frame | Open frame, no enclosure: eyewear rated for 450 nm is required (`SAFETY.md`) |
| Controller | Built-in 32-bit board (MKS DLC) running **GRBL 1.1**, build 2022-01 (`$I`, 2026-12-02); laser mode on (`$32=1`) |
| Connections | USB, Wi-Fi, TF (microSD) card for offline jobs; 3.5" touch screen |
| LightBurn device type | Was **GRBL-M3 (1.1e or earlier)**: constant power, which over-burns wherever the head slows. **Moving to a new "GRBL" device** (dynamic power, M4), which suits this firmware (D-6). Connected over USB serial from a Mac. |
| LightBurn version | **2.2.01**, Pro trial; trial ends about **2026-12-18** (licence choice: ROADMAP 0.7) |
| Working area | **400 × 400 mm** |
| Origin | **Rear-right** (top-right in LightBurn's Device Settings, 2026-12-01) |
| Focus | Fixed-focus module, set by height with the supplied focus gauge: the gauge is a **2" column measured from a reference point above the laser**, where it fits into the module, so the beam's own gap to the material is much shorter. Used the same way on the bed and on the rotary (session owner, 2026-12-01). |
| Spot size | 0.06 × 0.06 mm (manufacturer's figure) |
| Maximum speed | 10,000 mm/min (≈167 mm/s) |
| Air assist | **None** (2026-11-30). Expect more charring on cut edges and more flare-ups; cutting settings in `MATERIALS.md` are for no air assist until this changes |
| Fume extraction | **None**; the space is ventilated on two sides (open air, not ducted) |
| Built-in protection | Flame detection (stops the job and alarms), movement/tilt detection |
| Camera | _to fill in_ |
| Speed units in LightBurn | **mm/min** (seen in LightBurn, 2026-11-30); `MATERIALS.md` speeds are mm/min |

What a 10 W diode does well: engraving wood, leather, card, slate, anodised aluminium, coated
metals and painted surfaces; cutting thin wood and plywood (a few mm per pass; thicker takes
multiple passes) and dark or opaque acrylic.
What it cannot do: **clear or blue/transparent acrylic** (450 nm light passes straight through),
bare metal cutting, or bare glass without a coating or marking spray.

## Rotary: Longer roller rotary (Y-axis)

| Field | Value |
| --- | --- |
| Type | Roller rotary, replaces the Y axis |
| Hook-up | Unplug the Y-axis motor cable from the laser and plug it into the rotary |
| Where things are in LightBurn 2.x | **Laser Tools → Machine Settings** (the controller's `$` values; needs the laser connected) and **Laser Tools → Rotary Setup** (Cmd+Shift+R, or the rotary icon). On a Mac, Laser Tools is in the menu bar at the top of the screen. *Device Settings* is a different window. `$101` can also be read and set in the Console: `$101` then `$101=56`. |
| LightBurn | Laser Tools → Rotary Setup: type **Roller**, rotary axis **Y**, roller diameter, object diameter, enable rotary |
| Installed | Not yet (2026-12-01); first calibration on cardboard tubes |
| Cable | Y-motor extension cable with **two white plugs** (the black-terminal cable is for other brands' wiring) |
| Placement | Rollers parallel to the X axis, level, stable, nothing under the rollers |
| GRBL `$101` (Y steps/mm) | **64.1 with this roller fitted** (calibrated 2026-12-01 on a weighted 54 mm tube: 65.3 gave a 1/8" overrun on a full wrap). The V1.0 manual's 56.00 turned the roller only 86% as far, so this newer roller differs from that manual. **Flat-bed value: 80.000** (read from the controller 2026-12-01). **Restore it when the roller comes off.** |
| Mirror Output to Rotary | **On.** The roller turns opposite to the bed's Y, so without it rotary jobs come out mirrored (found with the "F" test, 2026-12-02). |
| Orientation | With the object's top (cap) to the **right** as you face the laser and Mirror Output to Rotary on: rotate the design 90° so **its top points to the LEFT of the screen**. Found with the "F" test, 2026-12-02. |
| Check before every rotary job | Rotary Setup was found at its defaults (Chuck, rotary off, 360 mm per rotation) on 2026-12-02, before any LightBurn update; cause unknown. The calibration runs were probably made with rotary off. That is harmless here, because with a roller of 18 mm and 56.52 mm per rotation LightBurn's scale factor is 56.52 ÷ (π × 18) = 0.9995, so `$101`=64.1 holds either way. Mirror Output to Rotary only works with rotary on. Re-check Roller, Enable Rotary, Y axis, 56.52, 18 mm and Mirror before each rotary job; consider Device Settings → Basic Settings → *Save/Load Rotary Settings with Project Files*. |
| Roller diameter | **18 mm** (manual's value; measure to confirm) |
| mm per rotation | **56.52** (manual's value: π × 18) |
| Measuring objects | **Measure the circumference with a paper strip** wrapped round the object, not the diameter across it, and never trust the size it is sold as: a bottle sold as 2.5" measured 2 13/16". Heavy or water-filled objects don't slip; light ones need weight inside. |
| Calibration | Engrave a 50 × 50 mm square, measure the around-the-tube side; new `$101` = 50 × current value ÷ measured length; repeat until accurate (manual's method). Also check a line all the way round meets itself. |
| Maximum object diameter / length | _to fill in_ |
| Frame raised (2026-12-02) | The laser frame now stands on added height so a 3.6" mug fits under the head. No setting changes. **Flat-bed work now needs the material raised to match, or the frame lowered again**, then refocusing. |
| Roller spacing | Adjustable; widened for mugs (2026-12-02). Spacing doesn't change `$101` or Rotary Setup: on a roller, the object's surface moves as far as the roller's surface whatever the spacing. It does change how high the object sits, so refocus every time. |
| Notes | GRBL's Y max-travel limit can stop a long rotary job with an error; LightBurn's docs cover this. |

Sources: Longer's RAY5 10W product page; the LONGER RAY5 Rotary Roller User Manual V1.0 (manualslib.com/manual/3046665); LightBurn's GCode rotary
documentation. Rotary steps-per-rotation values from other owners are a starting point only.

## Notes

_Quirks, calibration notes and maintenance (lens cleaning, module hours, belt tension)._

## Changes

Hardware changes (a new module, air assist, an enclosure, the Y-axis extension) are recorded in
`DECISIONS.md`, because they can make earlier `MATERIALS.md` rows unreliable. Mark affected rows
as needing a re-test.
