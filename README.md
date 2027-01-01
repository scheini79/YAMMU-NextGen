# YAMMU NextGen

**English** · [Deutsch](README.de.md)

A four-spool, heated filament feeder and dry box for multi-material 3D printing. It is a modified version of [YAMMU](https://github.com/Zergie/YAMMU) by Zergie, with a stepper drive, an insulated enclosure and an off-the-shelf controller board.

> **Status: design only.** Everything here was designed and checked for collisions in CAD. Nothing has been built or tested yet. Speeds, forces and temperatures are calculated.

| Front | Rear | Without right panel and top pane |
|---|---|---|
| ![Front view with all panels](images/front_closed.png) | ![Rear view with all panels](images/rear.png) | ![Front view without the right side panel and the outer tophat pane](images/front.png) |

## What is different from YAMMU

All of these are shown in [Features in pictures](FEATURES.md).

- **Four spools** instead of eight. Frame: 280 × 500 mm.
- **Drive:** NEMA11 stepper with 24T/32T pulleys and a 108 mm GT2 belt instead of the brushless motor. Calculated loading speed is about 220 mm/s, see the [drive calculation](DRIVE.md).
- **Rewinder:** two springs per spool.
- **Enclosure:** double panes, double-pane tophat, multiwall polycarbonate floor (or [printed or double-pane](BOM.md#alternatives-floor-without-multiwall-sheet)), TPU door seal and magnetic door catches.
- **Climate:** circulation fan, intake and exhaust sliders, desiccant box, humidity sensor and an aluminium heat shield behind the heater.
- **PTFE exit:** ball joint in a fixed rear panel. The tube slides when the drawer opens.
- **Electronics:** BTT SKR Pico V1.0 on a DIN rail.

## Contents

| Folder | Content |
|---|---|
| [STL](STL) | New and modified printed parts |
| [CAD](CAD) | STEP files of the new and modified assemblies |
| [DXF](DXF) | All panes, floor sheet and heat shield, 1:1 |
| [BOM.md](BOM.md) | Profiles, panes, screws, purchased and printed parts |
| [DRIVE.md](DRIVE.md) | Motor, pulley, belt and speed calculation |

Unmodified parts come from the original YAMMU repository. The [BOM](BOM.md) lists where each part comes from.

## Before you print or buy

1. Print `door_seal_test_30mm_tpu` and `ball_joint_oring_x1` first. Both depend on your printer's tolerances.
2. Look into the end of your 4040 profiles and choose the [tophat mounting](#mounting-two-options). Measure the thickness of the drawer slides (12.7 mm) and the hole spacing of the magnet catches (39 mm, strike plate 34 mm).
3. Measure the heater core before you print the heater case.
4. Build and test one spool position before you print all four. The rewinder spring limits the unloading speed.

Use ABS or ASA for parts inside the heated chamber. The expected chamber temperature is 55–60 °C.

## Tophat

The tophat is the insulated, removable lid. It sits flush on the frame (280 × 500 mm, 20 mm high) on 1 mm foam tape and is held by magnets, so you can lift it off without tools.

- **Origin:** modified from the Annex Gasherbrum K3 design, via Pandora's Summit. It was resized for this frame, and the corners now match the square 4040 profiles. It has its own [license](#credits-and-licenses): non-commercial use only.
- **Frame:** four corners, a front and a rear centre part and four side parts, joined with eight printed connector pins.
- **Double pane:** the outer pane (3 mm acrylic) is held by 10 countersunk M3 screws. The inner pane (3 mm polycarbonate, it is in the hot air stream) lies loose on a ledge, 10 mm below it. Six TPU clamps hold it once the outer pane is screwed down. No glue is needed.
- **Exhaust:** a slider in the front centre part lets moist air out. Open it while heating, close it afterwards. The front centre part and the slider were changed together on 2027-01-01. Do not combine either of them with an older version of the other.

### Mounting: two options

Look into the end of your 4040 profiles to choose. Print only one option. Neither has been tested yet.

| | Magnet plugs (standard) | Slot magnets (alternative) |
|---|---|---|
| Use it if | the 4040 has a cross-shaped cavity with 12 mm wide arms | the 4040 looks different inside, or you want more holding points |
| Holding points | 4, in the corners | 6, one in each side part and one each in the front and rear centre part |
| On the frame | press-fit plug in the end of each 4040 | M3 T-nut and printed seat on the outer top slot of the 4020 (inner slot at the front) |
| Magnets 8×3 | 8 | 12 |
| Files | [`STL/tophat`](STL/tophat), `CAD/tophat.step` | side parts, centre parts and seat from [`STL/tophat/alternative_slot_magnets`](STL/tophat/alternative_slot_magnets), everything else from `STL/tophat`, `CAD/tophat_alternative_slot_magnets.step` |
| Parts list | main tables in the [BOM](BOM.md) | [differences in the BOM](BOM.md#alternative-tophat-magnets-in-the-profile-slots) |

- **Polarity, both options:** the countersunk sides of the magnets face each other. Half of them need the north pole on the countersunk side, the other half the south pole. Check this **before** you screw them in.
- **Tighten gently:** magnets are brittle.
- **Printing:** the tophat frame parts go underside down. The magnet pockets are designed to print without supports: their stepped ceilings are made for 0.2 mm layers, including the first layer. The exhaust slots have 45° roofs with 2 mm bridges and the slider slot has no overhanging lip, so the front centre part needs no supports either. The exhaust slider prints flat on its back. Not test-printed yet.
- **Lining up the slot magnets:** leave the M3×8 screws just loose enough to slide, put the tophat on, lift it off carefully and then tighten.

## Assembly notes

- Print the rear `connection_panel` upside down, with the top face and its ledge on the bed, and the `fan_mount` with the fan side on the bed. The files are already oriented and designed for printing without supports. Not test-printed yet. The connection panel and the intake slider were changed together on 2027-01-01. Do not combine either of them with an older version of the other.
- Push the intake and exhaust sliders into their slots **before** you mount the rear panel and join the tophat parts.
- Fill the silica cassette with loose beads of 2 mm or larger. To remove it, take off the rear panel, lift the cassette 30 mm by its ledge and pull it out. Pour the beads out before drying them in an oven; the cassette itself is not heat-proof.
- Drill the shaft bore in the `middle_support` parts to 8.2 mm.
- Countersink the holes of **all** strike plates (door and panels) to Ø6 × 90°. Otherwise the screw heads stand out and the magnets do not close.
- **Door:** tap M5 into the ends of the two horizontal 2020 profiles and drill two Ø5 access holes into each vertical one, 10 mm from each end. Put both panes with the spacer ring between them into the two identical frame halves, with 1 mm foam tape all around. Slide the pack between the profiles so that its tongues sit in the slots. Then add the second vertical profile and tighten the four M5×16 through the access holes.
- **Side and rear panels:** set all heat-set inserts first, including the two per strike plate, **before** the panes go in. Put the panes into the grooves of the frame parts, join the parts and screw them together with 8 × M3×6 per panel. Then mount the strike plates with M3×12 countersunk screws.
- **Skirt:** mount the DIN rail hangers before the skirt. Each M3×16 needs an M3 washer, otherwise the screw hits the bottom of the slot.
- **Rear skirt:** `rear_panel_power_inlet`, `power_inlet` and `rear_insert` are already oriented. The grille prints with its outer face on the bed, the inlet plate with its inner face on the bed. Check the preview in your slicer, they are not test-printed yet.
- Tie up the PTFE tubes by at least 6 mm, otherwise they touch the front frame profile when the drawer opens.
- Leave about 380 mm of spare PTFE tube outside the box.

## Mains connection 230 V

**Danger to life. Have this part wired and checked by a qualified electrician.** These notes do not replace an inspection.

- The rear skirt holds a plate for a snap-in C14 inlet with switch and fuse drawer (cutout 48 × 27.5 mm). Compare the cutout with your inlet before you print.
- L and N run through the switch and fuse (10 A slow-blow) to the power supply. The LRS-600 draws up to 7.5 A at 230 V, the inrush current is much higher.
- Set the voltage selector of the LRS-600 to your mains voltage (**230 V** in Europe) before you switch it on for the first time.
- PE goes to the earth terminal of the power supply **and** to the aluminium frame, the door profiles and the heat shield. Scrape off the anodising at the contact points.
- Use wire of at least 1 mm² and insulated push-on terminals. Secure the wires against pulling and keep them apart from the 24 V cables. Cover exposed mains terminals.

## Heater safety

- The fins of the PTC core are **live at 24 V** and can reach 260 °C. The board switches only the minus side, so they are live even when the heater is off.
- Insulate the core with mica or ceramic paper. The temperature sensor, thermal switch and heat shield must not touch the fins electrically.
- Put a 10 A fuse in the heater's plus line and a separate 5 A fuse in the plus line for the board and fans.
- Wire the thermal switch (160 °C) and the thermal fuse in series with the heater. ABS already softens at about 100 °C, so put a second thermal switch (90 °C, normally closed) outside on the heater case, also in series.
- Print the heater case in a heat-resistant material such as PC or PA-CF, not in ABS.
- The circulation fan must always run together with the heater.
- Do not leave the heater unattended until you have measured the temperatures at the inner rear pane and the inner tophat pane.

## Wiring (SKR Pico V1.0)

| Function | Connector | GPIO |
|---|---|---|
| NEMA11 | E | step 14, dir 13, enable 15, UART 9/8, address 3 |
| Heater | HE | 23 |
| Heater blower / circulation fan | FAN1 / FAN2 | 17 / 18 |
| free (for example for an electronics fan, not included in the CAD) | FAN3 | 20 |
| Heater sensor / chamber sensor | TH0 / THB | 27 / 26 |
| Latch servo 1 / 2 | SERVOS / RGB | 29 / 24 |
| Filament sensors | X-, Y-, Z-, E0-STOP | 4 / 3 / 25 / 16 |
| Humidity sensor (I²C) | IO0 / IO1, 3.3 V from the SWD header | 0 SDA, 1 SCL (`i2c0a`) |

Supply the humidity sensor with 3.3 V, not 5 V.

## Firmware starting values

For Klipper with [Happy Hare](https://github.com/moggieuk/Happy-Hare). These values are calculated and untested. The [drive calculation](DRIVE.md) shows where they come from.

```ini
# stepper
rotation_distance: 22.62
gear_ratio: 32:24
run_current: 0.6

# mmu_parameters.cfg
gear_max_velocity: 300
gear_max_accel: 400
gear_from_spool_speed: 150
gear_from_spool_accel: 200
gear_from_buffer_speed: 220
gear_from_buffer_accel: 300
gear_unload_speed: 220
gear_unload_accel: 100   # raise in steps of 25 up to about 200 while the rewinder keeps up
gear_homing_speed: 80
```

## Credits and licenses

This project is released under the [GNU GPL v3](LICENSE), except for the parts listed with another license.

> **Tophat: non-commercial use only.** The files in `STL/tophat` and `CAD/tophat*.step` are not under the GPL. They go back to a design by Annex Engineering and are shared under the [Annex license](LICENSES/ANNEX-EULA.md). You may not sell these parts without permission from Annex Engineering.

| Source | Used for | License |
|---|---|---|
| [YAMMU](https://github.com/Zergie/YAMMU) by Zergie | Base design | GPL v3 |
| [Stronger Compact Spool Auto-Rewinder](https://www.printables.com/model/784434-stronger-compact-spool-auto-rewinder) by rans_1668459 | `STL/rewinder`, `CAD/rewinder_*` (modified) | [GPL v2](LICENSES/GPL-2.0.txt), as stated by YAMMU |
| [Gasherbrum K3](https://github.com/Annex-Engineering/Gasherbrum-K3) by [Annex Engineering](https://github.com/Annex-Engineering), via [Pandora's Summit](https://github.com/ruiqimao/VoronStuff/tree/main/Pandoras_Summit) by ruiqimao | `STL/tophat`, `CAD/tophat*.step` (modified) | [Annex license](LICENSES/ANNEX-EULA.md), non-commercial |
| [DoomCube 2](https://github.com/FrankenVoron/DoomCube-2) by FrankenVoron | Skirt (modified), door handle | GPL v3 |
| [Tip-In Magnetic Panels](https://github.com/FrankenVoron/DoomCube-2/tree/main/Mods/KayosMaker/Tip_In_Magnetic_Panels) by KayosMaker, in the [thinner version](https://github.com/jmeier5261/Voron_Mods/tree/main/Thinner%20Tip%20In%20Doom%20Panels) by jmeier5261 | Side and rear panel frames (modified) | GPL v3 |
| [Bowden Guide with 360° Print-in-Place Joint](https://www.printables.com/model/301503) by Dennis Bauer | PTFE exit (modified) | GPL v3 |

All parts were modified between October 2026 and January 2027. YAMMU builds on Voron Trident, ERCF v2 and other community designs; see its [credits](https://github.com/Zergie/YAMMU#credits-and-related-projects).
