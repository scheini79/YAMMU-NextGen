# Bill of materials

[Deutsch](BOM.de.md) · [Back to README](README.md)

Counted in the CAD model. **(+)** = not modelled, added from the assembly. Check lengths on the real part before you buy. Left/right as seen from the front.

## Aluminium profiles

| Part | Qty | Length |
|---|---|---|
| 4040, vertical | 4 | 327 mm |
| 4020 | 4 | 420 mm |
| 4020 | 4 | 200 mm |
| 2020 (door) | 2 / 2 | 285 / 157 mm |

4040: 4 access holes of 7.3 mm diameter at each end, drilled right through, 10 mm from the edge, two per direction, one on each slot (blind joints as on the DoomCube, but with 2 screws per profile end; 32 holes in total). The jig `tools/drill_jig_4040_x1` places all four holes in one setup. 4020: tap M5 into both end bores at both ends. `blind_joint_plug_I` closes the holes from the outside.

## Panes and sheets

| Part | Qty | Size (mm) | Material |
|---|---|---|---|
| Sides, outer | 2 | 408.5 × 275.5 × 3 ([DXF](DXF/side_outer_x2_acrylic_3mm.dxf)) | Acrylic |
| Sides, inner | 2 | 408.5 × 275.5 × 3, 4 holes Ø4 for the strike plates, mirrored left/right: turn one over ([DXF](DXF/side_inner_x2_acrylic_3mm.dxf)) | Acrylic |
| Rear, outer | 1 | 213.5 × 188.5 × 3 ([DXF](DXF/rear_outer_x1_acrylic_3mm.dxf)) | Acrylic |
| Rear, inner | 1 | 213.5 × 188.5 × 3, 4 holes Ø4 for the strike plates ([DXF](DXF/rear_inner_x1_polycarbonate_3mm.dxf)) | **Polycarbonate** (next to the heater) |
| Door, inner + outer | 2 | 235 × 147 × 2 ([DXF](DXF/door_x2_acrylic_2mm.dxf)) | Acrylic |
| Tophat, outer | 1 | 462 × 242 × 3, 10 countersunk M3 holes ([DXF](DXF/tophat_outer_x1_acrylic_3mm.dxf)) | Acrylic |
| Tophat, inner | 1 | 436 × 216 × 3, cut-out in the front edge 41 wide × 28.4 deep, 54 from the left edge; for the slot magnets also a notch 13.2 wide × 4.1 deep, 101.4 from the left edge ([DXF standard](DXF/tophat_inner_x1_polycarbonate_3mm.dxf), [DXF slot magnets](DXF/tophat_inner_slot_magnets_x1_polycarbonate_3mm.dxf)) | **Polycarbonate** (in the hot air stream) |
| Floor | 1 | 416 × 196 × 16, cut-out in the rear edge 34.4 wide × 30.8 deep, 12.3 from the right edge ([DXF](DXF/floor_x1_multiwall_pc_16mm.dxf)) | Multiwall polycarbonate |
| Floor, double-pane alternative | 2 | 416 × 196 × 3, same cut-out as the floor sheet, replaces it ([DXF](DXF/floor_double_pane_x2_3mm.dxf)) | Top **polycarbonate**, bottom acrylic |
| Heat shield | 1 | 172 × 84 × 1 ([DXF](DXF/heat_shield_alu_1mm.dxf)) | Aluminium |

All DXF files are 1:1 in millimetres with closed contours, seen from the outside or from above. Layer `CUT` is the through cut, layer `COUNTERSINK` the outer diameter of the countersinks (90°, from above). Contours are the finished size without kerf. Inner corners may keep a radius of up to 1.5 mm.

## Screws, nuts and inserts

| Part | Qty | Used for |
|---|---|---|
| M5×30 button head + nut | 4 | Skirt corners |
| M5×16 button head | 36 | Frame 32, door 4 (blind joints) |
| M5×12 button head | 4 | Drawer extensions |
| M5×10 button head | 27 | Door handle 2, heater 2, door catches 4, fan 2, desiccant box 2, sensor 1, rear panel 2, panel catches 12 (+) |
| M5×8 low head + M5 T-nut | 8 | Door hinges |
| M5×10 countersunk | 6 | DIN rail hangers to frame |
| M5 T-nut | 35 | Door handle 2, door catches 4, fan 2, desiccant box 2, sensor 1; (+) drawer 4, heater 2, rear panel 2, panel catches 10, DIN rail hangers 6 |
| M5 heat-set insert | 2 | Rear panel, lower rear catch |
| M5 threaded rod 185 mm / nut | 4 / 8 | Drawer |
| M3×30 socket head + M3 washer (+) | 4 | Circulation fan |
| M4×16 button head | 2 | Drawer |
| M4×8 + nut (+) | 8 | Slides to supports |
| M4×6 socket head | 10 | Power supply 4, DIN rails 6 |
| M4 nut + M4 washer | 6 | DIN rails to hangers |
| M4 heat-set insert | 2 | Drawer |
| M3×20 countersunk | 3 | Heater, two of them hold the heat shield |
| M3×20 / ×16 / ×6 button head | 3 / 2 / 1 | Drive |
| M3×16 button head + M3 washer + M3 T-nut (+) | 16 | Skirt (without the washer the screw hits the bottom of the slot) |
| M3×12 socket head | 8 | Drive/drawer 6, ball joint 2 |
| M3×10 button head | 4 | SKR Pico |
| M3×8 socket head | 4 | Middle supports |
| M3×8 button head | 2 | Cable passage |
| M3×12 countersunk | 12 | Panel strike plates |
| M3×8 countersunk | 4 | Door strike plates |
| M3×6 countersunk | 19 | Tophat pane 10, tophat magnets 8, drive 1 |
| M3×6 button head | 28 | Panel frames 24 (+), mains inlet 4 |
| M3×8 self-tapping (+) | 16 | Magnet catches |
| M3 T-nut | 6 | Drawer 2, door strike plates 4 (+) |
| M3 heat-set insert | 70 | Panel frames 24 (+), tophat 18, panel strike plates 12, middle supports 4, circulation fan 4, mains inlet 4, ball joint 2, cable passage 2 |
| M2.5×6 | 4 | Motor |
| M2×20 / M2×8 | 1 / 3 | Splitter, latch |
| M2×8 self-tapping | 4 | Servos |
| Washer 3.2 / 2.2 | 1 / 1 | Drive |

## Purchased parts

| Part | Qty |
|---|---|
| NEMA11 stepper 11HS18-0674S | 1 |
| GT2 pulley 24T and 32T, 5 mm bore, for 6 mm belt | 1 each |
| GT2 belt, closed loop, 108 mm, 6 mm wide | 1 + spare |
| Drawer slide 35 × 400 mm, 12.7 mm thick | 1 pair |
| Bearing 608-2RS | 18 (16 rewinder, 2 drawer) |
| Bearing 623-2RS / MR85ZZ / 5×8×2 | 2 / 2 / 5 |
| Drive gear with idler gear | 4 sets |
| Latch servo | 2 |
| Rewinder spring 0.1 × 4.5 × ~1170 mm / separator disc 0.3 mm | 8 / 4 |
| Magnet 6×2 / magnet 8×3 with countersunk hole (M3), half with the north pole and half with the south pole on the countersunk side | 8 / 8 |
| Magnet catch 46×16×12 with strike plate | 8 |
| ECAS04 | 5 (4 drive, 1 splitter) |
| O-ring 4×1.5 (NBR or silicone) | 1 + spare |
| PTFE tube 4×2 | as needed |
| Door hinges (Misumi HHPSN5-SET) | 2 |
| Fan 60×60×25, 24 V, rated for at least 70 °C | 1 |
| BTT SKR Pico V1.0 | 1 |
| PTC heater core 24 V 100 W, 72 × 21 × 15 mm (type DQ-54B1, **fins are live**) | 1 |
| Blower 5015, 24 V | 1 |
| Thermal switch KSD9700 160 °C, normally closed, at least 10 A | 1 |
| Thermal fuse G4A00, at least 10 A, must trip above 160 °C | 1 |
| Fuse 10 A with holder for 24 V DC, in the heater's plus line (+) | 1 + spare |
| Thermal switch KSD9700 90 °C, normally closed, at least 10 A, outside on the heater case (+) | 1 |
| Fuse 5 A with holder for 24 V DC, in the plus line for board and fans (+) | 1 + spare |
| Temperature sensors (heater, chamber) | 2 |
| Mica / ceramic paper (heater insulation) | 1 set |
| Humidity sensor (board up to 22 × 16 mm) | 1 |
| Silica gel beads, 2 mm or larger, ~50 g | 1 |
| Power supply LRS-600-24 / slotted DIN rail 35 × 7.5, 188 mm long (saw it so that both ends are 10 mm before the first slot, slot pitch 25 mm) / Wago 221-415 | 1 / 3 / 2 |
| IEC C14 inlet with switch and fuse drawer, 10 A, snap-in, cutout 48 × 27.5 mm | 1 |
| Fuse 5×20, 10 A slow-blow (+) | 1 + spare |
| Mains cable C13, at least 3 × 1 mm² (+) | 1 |
| Internal wire L / N / PE at least 1 mm², insulated 6.3 mm push-on terminals, ring terminals for PE (+) | 1 set |
| Feet Misumi C-30-RK-3215 | 4 |
| Foam tape 3 mm (floor) / 1 mm (tophat ~1.6 m, door ~0.75 m, 5 mm wide) | ~1.3 m / ~2.4 m |

## Printed parts in this repository

The quantity is also in the file name. Check orientation and supports in your slicer.

| File | Qty | Part |
|---|---|---|
| [`tools/drill_jig_4040_x1`](STL/tools/drill_jig_4040_x1.stl) | 1 | Drill jig for the access holes in the 4040 |
| [`rewinder/cover_x4`](STL/rewinder/cover_x4.stl) | 4 | Rewinder cover, double spring |
| [`rewinder/interface_x4`](STL/rewinder/interface_x4.stl) | 4 | Spool interface, double spring |
| [`rewinder/shaft_x4`](STL/rewinder/shaft_x4.stl) | 4 | Shaft with extra circlip groove |
| [`rewinder/slipping_disc_x4`](STL/rewinder/slipping_disc_x4.stl) | 4 | Slipping disc, double spring |
| [`drive/motor_housing_a_x1`](STL/drive/motor_housing_a_x1.stl) | 1 | Motor housing for NEMA11 |
| [`drive/motor_housing_b_x1`](STL/drive/motor_housing_b_x1.stl) | 1 | Motor housing for NEMA11 |
| [`drawer/support_a_x1`](STL/drawer/support_a_x1.stl) | 1 | Drawer support, 0.4 mm narrower |
| [`drawer/support_b_x1`](STL/drawer/support_b_x1.stl) | 1 | Drawer support, 0.4 mm narrower |
| [`drawer/support_c_x1`](STL/drawer/support_c_x1.stl) | 1 | Drawer support, 0.4 mm narrower |
| [`drawer/support_d_x1`](STL/drawer/support_d_x1.stl) | 1 | Drawer support, 0.4 mm narrower |
| [`door/door_catch_shim_x2`](STL/door/door_catch_shim_x2.stl) | 2 | Door magnet catch holder |
| [`door/door_seal_left_tpu_x1`](STL/door/door_seal_left_tpu_x1.stl) | 1 | Door seal, 287 mm, TPU 95A |
| [`door/door_seal_right_tpu_x1`](STL/door/door_seal_right_tpu_x1.stl) | 1 | Door seal, 287 mm, TPU 95A |
| [`door/door_seal_top_bottom_tpu_x2`](STL/door/door_seal_top_bottom_tpu_x2.stl) | 2 | Door seal, 200 mm, TPU 95A |
| [`door/door_slot_plug_tpu_x4`](STL/door/door_slot_plug_tpu_x4.stl) | 4 | Slot plug for the door profiles, TPU 95A |
| [`door/door_seal_test_30mm_tpu`](STL/door/door_seal_test_30mm_tpu.stl) | test | Fit test, print this first |
| [`panels/catch_holder_top_x3`](STL/panels/catch_holder_top_x3.stl) | 3 | Panel catch holder, top |
| [`panels/catch_holder_bottom_x3`](STL/panels/catch_holder_bottom_x3.stl) | 3 | Panel catch holder, bottom |
| [`tophat/corner_front_left_x1`](STL/tophat/corner_front_left_x1.stl) | 1 | Tophat corner |
| [`tophat/corner_front_right_x1`](STL/tophat/corner_front_right_x1.stl) | 1 | Tophat corner |
| [`tophat/corner_rear_left_x1`](STL/tophat/corner_rear_left_x1.stl) | 1 | Tophat corner |
| [`tophat/corner_rear_right_x1`](STL/tophat/corner_rear_right_x1.stl) | 1 | Tophat corner |
| [`tophat/center_front_x1`](STL/tophat/center_front_x1.stl) | 1 | Front centre with exhaust |
| [`tophat/center_rear_x1`](STL/tophat/center_rear_x1.stl) | 1 | Rear centre |
| [`tophat/side_left_front_x1`](STL/tophat/side_left_front_x1.stl) | 1 | Long side |
| [`tophat/side_left_rear_x1`](STL/tophat/side_left_rear_x1.stl) | 1 | Long side |
| [`tophat/side_right_front_x1`](STL/tophat/side_right_front_x1.stl) | 1 | Long side |
| [`tophat/side_right_rear_x1`](STL/tophat/side_right_rear_x1.stl) | 1 | Long side |
| [`tophat/pane_clamp_tpu_x6`](STL/tophat/pane_clamp_tpu_x6.stl) | 6 | Clamp for the inner pane, TPU |
| [`tophat/exhaust_slider_x1`](STL/tophat/exhaust_slider_x1.stl) | 1 | Exhaust slider |
| [`rear/connection_panel_x1`](STL/rear/connection_panel_x1.stl) | 1 | Rear connection panel, 199.3 mm long |
| [`rear/intake_slider_x1`](STL/rear/intake_slider_x1.stl) | 1 | Intake slider |
| [`rear/ball_joint_oring_x1`](STL/rear/ball_joint_oring_x1.stl) | 1 | PTFE exit, tube slides (default) |
| [`rear/ball_joint_ecas_x1`](STL/rear/ball_joint_ecas_x1.stl) | optional | Alternative PTFE exit, tube fixed by an ECAS04 |
| [`base/cable_passage_frame_x1`](STL/base/cable_passage_frame_x1.stl) | 1 | Cable passage in the floor |
| [`base/cable_passage_wedge_x1`](STL/base/cable_passage_wedge_x1.stl) | 1 | Cable passage, wedge |
| [`base/din_hanger_rail_1_left_x1`](STL/base/din_hanger_rail_1_left_x1.stl) | 1 | DIN rail hanger |
| [`base/din_hanger_rail_1_right_x1`](STL/base/din_hanger_rail_1_right_x1.stl) | 1 | DIN rail hanger |
| [`base/din_hanger_rail_2_left_x1`](STL/base/din_hanger_rail_2_left_x1.stl) | 1 | DIN rail hanger |
| [`base/din_hanger_rail_2_right_x1`](STL/base/din_hanger_rail_2_right_x1.stl) | 1 | DIN rail hanger |
| [`skirt/spacer_side_a_x2`](STL/skirt/spacer_side_a_x2.stl) | 2 | Skirt spacer, 207.8 mm (front left, rear right) |
| [`skirt/spacer_side_b_x2`](STL/skirt/spacer_side_b_x2.stl) | 2 | Skirt spacer, 207.8 mm (rear left, front right) |
| [`skirt/spacer_front_rear_x2`](STL/skirt/spacer_front_rear_x2.stl) | 2 | Skirt spacer |
| [`climate/fan_mount_60mm_x1`](STL/climate/fan_mount_60mm_x1.stl) | 1 | Circulation fan mount, 4 M3 inserts on the side facing away from the fan |
| [`climate/desiccant_box_x1`](STL/climate/desiccant_box_x1.stl) | 1 | Desiccant box, ~100 ml |
| [`climate/silica_cassette_x1`](STL/climate/silica_cassette_x1.stl) | 1 | Cassette for loose silica beads, ~70 ml |
| [`climate/silica_cassette_cap_x1`](STL/climate/silica_cassette_cap_x1.stl) | 1 | Snap-in cap for the cassette |
| [`climate/humidity_sensor_mount_x1`](STL/climate/humidity_sensor_mount_x1.stl) | 1 | Humidity sensor mount |
| [`electronics/skr_pico_mount_x1`](STL/electronics/skr_pico_mount_x1.stl) | 1 | SKR Pico mount for the DIN rail |
| [`electronics/skr_pico_spacer_4mm_x4`](STL/electronics/skr_pico_spacer_4mm_x4.stl) | 4 | Spacer, 4 mm |
| [`door/door_frame_half_x2`](STL/door/door_frame_half_x2.stl) | 2 | Door frame half (front and rear are identical) |
| [`door/door_spacer_ring_x1`](STL/door/door_spacer_ring_x1.stl) | 1 | Spacer ring between the door panes |
| [`door/door_handle_x1`](STL/door/door_handle_x1.stl) | 1 | Door handle |
| [`panels/left/frame_bottom_middle_x1`](STL/panels/left/frame_bottom_middle_x1.stl) | 1 | Left panel frame |
| [`panels/left/frame_corner_bottom_a_x1`](STL/panels/left/frame_corner_bottom_a_x1.stl) | 1 | Left panel frame |
| [`panels/left/frame_corner_bottom_b_x1`](STL/panels/left/frame_corner_bottom_b_x1.stl) | 1 | Left panel frame |
| [`panels/left/frame_corner_top_a_x1`](STL/panels/left/frame_corner_top_a_x1.stl) | 1 | Left panel frame |
| [`panels/left/frame_corner_top_b_x1`](STL/panels/left/frame_corner_top_b_x1.stl) | 1 | Left panel frame |
| [`panels/left/frame_side_a_x1`](STL/panels/left/frame_side_a_x1.stl) | 1 | Left panel frame |
| [`panels/left/frame_side_b_x1`](STL/panels/left/frame_side_b_x1.stl) | 1 | Left panel frame |
| [`panels/left/frame_top_middle_x1`](STL/panels/left/frame_top_middle_x1.stl) | 1 | Left panel frame |
| [`panels/rear/frame_bottom_middle_x1`](STL/panels/rear/frame_bottom_middle_x1.stl) | 1 | Rear panel frame |
| [`panels/rear/frame_corner_bottom_a_x1`](STL/panels/rear/frame_corner_bottom_a_x1.stl) | 1 | Rear panel frame |
| [`panels/rear/frame_corner_bottom_b_x1`](STL/panels/rear/frame_corner_bottom_b_x1.stl) | 1 | Rear panel frame |
| [`panels/rear/frame_corner_top_a_x1`](STL/panels/rear/frame_corner_top_a_x1.stl) | 1 | Rear panel frame |
| [`panels/rear/frame_corner_top_b_x1`](STL/panels/rear/frame_corner_top_b_x1.stl) | 1 | Rear panel frame |
| [`panels/rear/frame_side_a_x1`](STL/panels/rear/frame_side_a_x1.stl) | 1 | Rear panel frame |
| [`panels/rear/frame_side_b_x1`](STL/panels/rear/frame_side_b_x1.stl) | 1 | Rear panel frame |
| [`panels/rear/frame_top_middle_x1`](STL/panels/rear/frame_top_middle_x1.stl) | 1 | Rear panel frame |
| [`panels/right/frame_bottom_middle_x1`](STL/panels/right/frame_bottom_middle_x1.stl) | 1 | Right panel frame |
| [`panels/right/frame_corner_bottom_a_x1`](STL/panels/right/frame_corner_bottom_a_x1.stl) | 1 | Right panel frame |
| [`panels/right/frame_corner_bottom_b_x1`](STL/panels/right/frame_corner_bottom_b_x1.stl) | 1 | Right panel frame |
| [`panels/right/frame_corner_top_a_x1`](STL/panels/right/frame_corner_top_a_x1.stl) | 1 | Right panel frame |
| [`panels/right/frame_corner_top_b_x1`](STL/panels/right/frame_corner_top_b_x1.stl) | 1 | Right panel frame |
| [`panels/right/frame_side_a_x1`](STL/panels/right/frame_side_a_x1.stl) | 1 | Right panel frame |
| [`panels/right/frame_side_b_x1`](STL/panels/right/frame_side_b_x1.stl) | 1 | Right panel frame |
| [`panels/right/frame_top_middle_x1`](STL/panels/right/frame_top_middle_x1.stl) | 1 | Right panel frame |
| [`drawer/lower_extension_a_x2`](STL/drawer/lower_extension_a_x2.stl) | 2 | Drawer extension, 2.5 mm taller than the original |
| [`drawer/lower_extension_b_x2`](STL/drawer/lower_extension_b_x2.stl) | 2 | Drawer extension, 2.5 mm taller than the original |
| [`base/din_hanger_rail_3_left_x1`](STL/base/din_hanger_rail_3_left_x1.stl) | 1 | DIN rail hanger |
| [`base/din_hanger_rail_3_right_x1`](STL/base/din_hanger_rail_3_right_x1.stl) | 1 | DIN rail hanger |
| [`tophat/magnet_plug_4040_x4`](STL/tophat/magnet_plug_4040_x4.stl) | 4 | Cross-shaped magnet plug, press fit in the 4040 cavity (arms 12 mm wide) |
| [`tophat/connector_a_x4`](STL/tophat/connector_a_x4.stl) | 4 | Connector pin, 5.8 mm |
| [`tophat/connector_b_x4`](STL/tophat/connector_b_x4.stl) | 4 | Connector pin, 6.0 mm |
| [`skirt/corner_body_x4`](STL/skirt/corner_body_x4.stl) | 4 | Skirt corner, body |
| [`skirt/corner_bottom_x4`](STL/skirt/corner_bottom_x4.stl) | 4 | Skirt corner, bottom |
| [`skirt/corner_top_plate_x4`](STL/skirt/corner_top_plate_x4.stl) | 4 | Skirt corner, top plate |
| [`skirt/front_panel_x1`](STL/skirt/front_panel_x1.stl) | 1 | Front skirt, panel, 203.2 mm long |
| [`skirt/rear_panel_power_inlet_x1`](STL/skirt/rear_panel_power_inlet_x1.stl) | 1 | Rear skirt, panel with opening for the mains inlet, 203.2 mm long |
| [`skirt/power_inlet_x1`](STL/skirt/power_inlet_x1.stl) | 1 | Mains inlet plate for the C14 socket, cutout 48 × 27.5 mm |
| [`skirt/front_rear_strip_x2`](STL/skirt/front_rear_strip_x2.stl) | 2 | Front/rear skirt, top strip, 202.7 mm long |
| [`skirt/front_insert_x1`](STL/skirt/front_insert_x1.stl) | 1 | Front skirt, insert |
| [`skirt/rear_insert_x2`](STL/skirt/rear_insert_x2.stl) | 2 | Rear skirt, insert left and right |
| [`skirt/side_panel_a_x2`](STL/skirt/side_panel_a_x2.stl) | 2 | Side skirt, end panel A |
| [`skirt/side_panel_b_x2`](STL/skirt/side_panel_b_x2.stl) | 2 | Side skirt, end panel B |
| [`skirt/side_panel_center_x2`](STL/skirt/side_panel_center_x2.stl) | 2 | Side skirt, centre panel |
| [`skirt/side_strip_a_x2`](STL/skirt/side_strip_a_x2.stl) | 2 | Side skirt, end strip A |
| [`skirt/side_strip_b_x2`](STL/skirt/side_strip_b_x2.stl) | 2 | Side skirt, end strip B |
| [`skirt/side_strip_center_x2`](STL/skirt/side_strip_center_x2.stl) | 2 | Side skirt, centre strip |
| [`skirt/side_insert_end_x4`](STL/skirt/side_insert_end_x4.stl) | 4 | Side skirt, end insert |
| [`skirt/side_insert_center_x2`](STL/skirt/side_insert_center_x2.stl) | 2 | Side skirt, centre insert |

### Alternative: tophat magnets in the profile slots

Replaces the four magnet plugs in the 4040 with six magnet points on the top slots of the 4020 profiles: one in each side part and one each in the front and rear centre part. They sit on the outer slot, only the front one sits on the inner slot. Useful if your 4040 has no cross-shaped cavity. The side and centre parts from this folder then replace those from `tophat/`. The corners are the same for both options. The inner pane needs an extra notch (see the panel table), and the front TPU clamp moves 18 mm to the right. CAD: `CAD/tophat_alternative_slot_magnets.step`.

| File | Qty | Part |
|---|---|---|
| [`tophat/alternative_slot_magnets/side_left_front_x1`](STL/tophat/alternative_slot_magnets/side_left_front_x1.stl) | 1 | Left side part, front |
| [`tophat/alternative_slot_magnets/side_left_rear_x1`](STL/tophat/alternative_slot_magnets/side_left_rear_x1.stl) | 1 | Left side part, rear |
| [`tophat/alternative_slot_magnets/side_right_front_x1`](STL/tophat/alternative_slot_magnets/side_right_front_x1.stl) | 1 | Right side part, front |
| [`tophat/alternative_slot_magnets/side_right_rear_x1`](STL/tophat/alternative_slot_magnets/side_right_rear_x1.stl) | 1 | Right side part, rear |
| [`tophat/alternative_slot_magnets/center_front_x1`](STL/tophat/alternative_slot_magnets/center_front_x1.stl) | 1 | Front centre with exhaust |
| [`tophat/alternative_slot_magnets/center_rear_x1`](STL/tophat/alternative_slot_magnets/center_rear_x1.stl) | 1 | Rear centre |
| [`tophat/alternative_slot_magnets/slot_magnet_seat_x6`](STL/tophat/alternative_slot_magnets/slot_magnet_seat_x6.stl) | 6 | Magnet seat for the profile slot |

Purchased parts that differ from the lists above: 12 instead of 8 magnets 8×3 with countersunk hole, 17 instead of 19 M3×6 countersunk, 68 instead of 70 M3 heat-set inserts, plus 6 × M3×8 countersunk and 6 × M3 T-nut.

### Alternatives: floor without multiwall sheet

Two replacements for the 16 mm multiwall sheet, useful if a small cut piece is too expensive. Both have the same outer size, so the foam tape and the cable passage stay the same. You need only one of the two. Neither has been printed or tested yet.

**Printed floor:** two halves, joined by a tongue and groove and held together by the foam tape. Print in ABS with 10 % infill and 0.8 mm solid layers at the top and bottom, about 280 g in total. No supports, but use a brim and a warm enclosure against warping. Print size up to 196 × 210.5 mm. CAD: `CAD/floor_alternative_printed.step`.

**Double pane:** two 3 mm sheets (see the panel table) with two spacer frames side by side between them. Nothing is glued: stack the parts flush and run the foam tape around all layers. CAD: `CAD/floor_alternative_double_pane.step`.

| File | Qty | Part |
|---|---|---|
| [`base/alternative_floor_printed/floor_front_x1`](STL/base/alternative_floor_printed/floor_front_x1.stl) | 1 | Printed floor, front half |
| [`base/alternative_floor_printed/floor_rear_x1`](STL/base/alternative_floor_printed/floor_rear_x1.stl) | 1 | Printed floor, rear half with the cable cut-out |
| [`base/alternative_floor_double_pane/spacer_frame_front_x1`](STL/base/alternative_floor_double_pane/spacer_frame_front_x1.stl) | 1 | Double pane, 10 mm spacer frame, front |
| [`base/alternative_floor_double_pane/spacer_frame_rear_x1`](STL/base/alternative_floor_double_pane/spacer_frame_rear_x1.stl) | 1 | Double pane, 10 mm spacer frame, rear |

## Printed parts from the original YAMMU

Print these from [Zergie/YAMMU/STLs](https://github.com/Zergie/YAMMU/tree/main/STLs). The quantities there are for eight spools; use these for four:

| Folder | Parts |
|---|---|
| `SpoolCarrier/Rewinder` | `[a]_nut` 4, `clutch` 4, `dial` 4, `bearing_holder` 4, `c-clip` 8 |
| `SpoolCarrier` | `middle_support_front_a/b`, `middle_support_back_a/b` 1 each, `drawer_front_support` 2 |
| `SpoolCarrier/SlideExtension` | `ball_bearing_holder`, `ball_bearing_spacer`, `[a]_ball_bearing_sleeve` 2 each |
| `SpoolCarrier/Ptfe_Splitter` | `ptfe_splitter`, `_arm`, `_spacer`, `_endcap` 1 each, `ptfe_sleeve` 4 |
| `Feeder` | `[a]_latch_a/b`, `[a]_latch_mirror_a/b` 2 each, `latch_lock` 2, `end_cap` 2, `feeder_gear_housing` 2, `motor_housing_c` 1 |
| `ElectronicsBay` | `psu_din_rail_mount_a/b` 1 each; from `Nut6`: `cable_frame_anchor` 4, `wago_mount` 1 |
| `Frame/Nut6` | `blind_joint_plug` 13, `blind_joint_plug_I` 32 |
| `Heater_200` | `heater_case_lower/upper` 1 each |

The volume and surface area of these files (YAMMU commit `bfe1ad6`) match the CAD model used here to within 0.3 %. `Nut6` is the version for profiles with a 6 mm slot.

Do **not** print `lower_a/b` from the original. The drawer sits 2.5 mm higher here, so use `drawer/lower_extension_a/b` from this repository. The same applies to all other parts listed above.
