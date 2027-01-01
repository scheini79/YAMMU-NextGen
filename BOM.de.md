# Stückliste

[English](BOM.md) · [Zurück zur README](README.de.md)

Gezählt im CAD-Modell. **(+)** = nicht modelliert, aus dem Aufbau ergänzt. Längen vor dem Kauf am echten Teil prüfen. Links/rechts jeweils von vorn gesehen.

## Aluminiumprofile

| Teil | Anzahl | Länge |
|---|---|---|
| 4040, senkrecht | 4 | 327 mm |
| 4020 | 4 | 420 mm |
| 4020 | 4 | 200 mm |
| 2020 (Tür) | 2 / 2 | 285 / 157 mm |

4040: je Ende 4 Zugangsbohrungen Ø7,3 mm durch das ganze Profil, 10 mm von der Kante, zwei pro Richtung, eine auf jeder Nut (Blindverbindung wie beim DoomCube, aber mit 2 Schrauben je Profilende; 32 Bohrungen gesamt). Die Schablone `tools/drill_jig_4040_x1` setzt alle vier Bohrungen in einem Aufsetzen. 4020: an beiden Enden M5-Gewinde in beide Stirnbohrungen schneiden. `blind_joint_plug_I` verschließt die Bohrungen von außen.

## Scheiben und Platten

| Teil | Anzahl | Maß (mm) | Material |
|---|---|---|---|
| Seiten außen | 2 | 408,5 × 275,5 × 3 ([DXF](DXF/side_outer_x2_acrylic_3mm.dxf)) | Acryl |
| Seiten innen | 2 | 408,5 × 275,5 × 3, 4 Löcher Ø4 für die Schließbleche, links/rechts gespiegelt: eine umdrehen ([DXF](DXF/side_inner_x2_acrylic_3mm.dxf)) | Acryl |
| Rückwand außen | 1 | 213,5 × 188,5 × 3 ([DXF](DXF/rear_outer_x1_acrylic_3mm.dxf)) | Acryl |
| Rückwand innen | 1 | 213,5 × 188,5 × 3, 4 Löcher Ø4 für die Schließbleche ([DXF](DXF/rear_inner_x1_polycarbonate_3mm.dxf)) | **Polycarbonat** (neben der Heizung) |
| Tür, innen + außen | 2 | 235 × 147 × 2 ([DXF](DXF/door_x2_acrylic_2mm.dxf)) | Acryl |
| Tophat außen | 1 | 462 × 242 × 3, 10 Senklöcher M3 ([DXF](DXF/tophat_outer_x1_acrylic_3mm.dxf)) | Acryl |
| Tophat innen | 1 | 436 × 216 × 3, Ausschnitt an der Vorderkante 41 breit × 28,4 tief, 54 ab linker Kante; bei den Nutmagneten zusätzlich eine Kerbe 13,2 breit × 4,1 tief, 101,4 ab linker Kante ([DXF Standard](DXF/tophat_inner_x1_polycarbonate_3mm.dxf), [DXF Nutmagnete](DXF/tophat_inner_slot_magnets_x1_polycarbonate_3mm.dxf)) | **Polycarbonat** (im Heizluftstrahl) |
| Boden | 1 | 416 × 196 × 16, Ausschnitt an der Hinterkante 34,4 breit × 30,8 tief, 12,3 ab rechter Kante ([DXF](DXF/floor_x1_multiwall_pc_16mm.dxf)) | Polycarbonat-Stegplatte |
| Boden, Alternative Doppelscheibe | 2 | 416 × 196 × 3, gleicher Ausschnitt wie die Bodenplatte, ersetzt diese ([DXF](DXF/floor_double_pane_x2_3mm.dxf)) | Oben **Polycarbonat**, unten Acryl |
| Hitzeschild | 1 | 172 × 84 × 1 ([DXF](DXF/heat_shield_alu_1mm.dxf)) | Aluminium |

Alle DXF-Dateien sind 1:1 in Millimetern mit geschlossenen Konturen, von außen bzw. von oben gesehen. Layer `CUT` ist der Durchschnitt, Layer `COUNTERSINK` der Außendurchmesser der Senkungen (90°, von oben). Die Konturen sind Fertigmaße ohne Schnittbreite. Innenecken dürfen einen Radius bis 1,5 mm behalten.

## Schrauben, Muttern, Einsätze

| Teil | Anzahl | Wo |
|---|---|---|
| M5×30 Linsenkopf + Mutter | 4 | Skirt-Ecken |
| M5×16 Linsenkopf | 36 | Rahmen 32, Tür 4 (Blindverbindungen) |
| M5×12 Linsenkopf | 4 | Schubladenverlängerungen |
| M5×10 Linsenkopf | 27 | Türgriff 2, Heizung 2, Türschnapper 4, Lüfter 2, Trockenmittelfach 2, Sensor 1, Blende 2, Panel-Schnapper 12 (+) |
| M5×8 flach + M5-Nutenstein | 8 | Türscharniere |
| M5×10 Senkkopf | 6 | DIN-Schienen-Halter am Rahmen |
| M5-Nutenstein | 35 | Türgriff 2, Türschnapper 4, Lüfter 2, Trockenmittelfach 2, Sensor 1; (+) Schublade 4, Heizung 2, Blende 2, Panel-Schnapper 10, DIN-Schienen-Halter 6 |
| M5-Einsatz | 2 | Blende, Schnapper hinten unten |
| M5-Gewindestange 185 mm / Mutter | 4 / 8 | Schublade |
| M3×30 Zylinderkopf + Scheibe M3 (+) | 4 | Umluftlüfter |
| M4×16 Linsenkopf | 2 | Schublade |
| M4×8 + Mutter (+) | 8 | Schienen an Supports |
| M4×6 Zylinderkopf | 10 | Netzteil 4, DIN-Schienen 6 |
| M4-Mutter + Scheibe M4 | 6 | DIN-Schienen an den Haltern |
| M4-Einsatz | 2 | Schublade |
| M3×20 Senkkopf | 3 | Heizung, zwei davon halten das Hitzeschild |
| M3×20 / ×16 / ×6 Linsenkopf | 3 / 2 / 1 | Antrieb |
| M3×16 Linsenkopf + Scheibe M3 + M3-Nutenstein (+) | 16 | Skirt (ohne Scheibe stößt die Schraube am Nutgrund an) |
| M3×12 Zylinderkopf | 8 | Antrieb/Schublade 6, Kugelgelenk 2 |
| M3×10 Linsenkopf | 4 | SKR Pico |
| M3×8 Zylinderkopf | 4 | mittlere Supports |
| M3×8 Linsenkopf | 2 | Kabeldurchlass |
| M3×12 Senkkopf | 12 | Schließbleche der Panels |
| M3×8 Senkkopf | 4 | Schließbleche Tür |
| M3×6 Senkkopf | 19 | Tophat-Scheibe 10, Tophat-Magnete 8, Antrieb 1 |
| M3×6 Linsenkopf | 28 | Panelrahmen 24 (+), Netzeingang 4 |
| M3×8 selbstschneidend (+) | 16 | Magnetschnapper |
| M3-Nutenstein | 6 | Schublade 2, Schließbleche Tür 4 (+) |
| M3-Einsatz | 70 | Panelrahmen 24 (+), Tophat 18, Schließbleche der Panels 12, mittlere Supports 4, Umluftlüfter 4, Netzeingang 4, Kugelgelenk 2, Kabeldurchlass 2 |
| M2,5×6 | 4 | Motor |
| M2×20 / M2×8 | 1 / 3 | Splitter, Latch |
| M2×8 Blechschraube | 4 | Servos |
| Scheibe 3,2 / 2,2 | 1 / 1 | Antrieb |

## Kaufteile

| Teil | Anzahl |
|---|---|
| Schrittmotor NEMA11 11HS18-0674S | 1 |
| GT2-Pulley 24T und 32T, Bohrung 5 mm, für 6-mm-Riemen | je 1 |
| GT2-Riemen geschlossen, 108 mm, 6 mm breit | 1 + Reserve |
| Schubladenschiene 35 × 400 mm, 12,7 mm dick | 1 Paar |
| Kugellager 608-2RS | 18 (16 Rewinder, 2 Schublade) |
| Kugellager 623-2RS / MR85ZZ / 5×8×2 | 2 / 2 / 5 |
| Antriebsrad mit Gegenrad | 4 Sätze |
| Latch-Servo | 2 |
| Rewinder-Feder 0,1 × 4,5 × ~1170 mm / Trennscheibe 0,3 mm | 8 / 4 |
| Magnet 6×2 / Magnet 8×3 mit Senkloch (M3), die Hälfte mit Nordpol, die Hälfte mit Südpol auf der Senkseite | 8 / 8 |
| Magnetschnapper 46×16×12 mit Schließblech | 8 |
| ECAS04 | 5 (4 Antrieb, 1 Splitter) |
| O-Ring 4×1,5 (NBR oder Silikon) | 1 + Reserve |
| PTFE-Schlauch 4×2 | nach Einbau |
| Türscharniere (Misumi HHPSN5-SET) | 2 |
| Lüfter 60×60×25, 24 V, für mind. 70 °C | 1 |
| BTT SKR Pico V1.0 | 1 |
| PTC-Heizkern 24 V 100 W, 72 × 21 × 15 mm (Typ DQ-54B1, **Lamellen unter Spannung**) | 1 |
| Radiallüfter 5015, 24 V | 1 |
| Thermoschalter KSD9700 160 °C, Öffner, mind. 10 A | 1 |
| Thermosicherung G4A00, mind. 10 A, muss über 160 °C auslösen | 1 |
| Sicherung 10 A mit Halter für 24 V DC, in der Plusleitung der Heizung (+) | 1 + Reserve |
| Thermoschalter KSD9700 90 °C, Öffner, mind. 10 A, außen am Heizungsgehäuse (+) | 1 |
| Sicherung 5 A mit Halter für 24 V DC, in der Plusleitung für Board und Lüfter (+) | 1 + Reserve |
| Temperaturfühler (Heizung, Innenraum) | 2 |
| Glimmer / Keramikpapier (Isolierung der Heizung) | 1 Satz |
| Feuchtesensor (Platine bis 22 × 16 mm) | 1 |
| Silikagel-Kugeln, ab 2 mm, ~50 g | 1 |
| Netzteil LRS-600-24 / DIN-Schiene 35 × 7,5 gelocht, 188 mm lang (so sägen, dass beide Enden 10 mm vor dem ersten Langloch liegen, Lochteilung 25 mm) / Wago 221-415 | 1 / 3 / 2 |
| Kaltgerätebuchse C14 mit Schalter und Sicherungsfach, 10 A, einrastend, Ausschnitt 48 × 27,5 mm | 1 |
| Feinsicherung 5×20, 10 A träge (+) | 1 + Reserve |
| Netzkabel C13, mind. 3 × 1 mm² (+) | 1 |
| Innenleitung L / N / PE mind. 1 mm², isolierte Flachsteckhülsen 6,3 mm, Ringösen für PE (+) | 1 Satz |
| Füße Misumi C-30-RK-3215 | 4 |
| Schaumband 3 mm (Boden) / 1 mm (Tophat ~1,6 m, Tür ~0,75 m, 5 mm breit) | ~1,3 m / ~2,4 m |

## Druckteile in diesem Repository

Die Stückzahl steht auch im Dateinamen. Ausrichtung und Stützen im Slicer prüfen.

| Datei | Anzahl | Teil |
|---|---|---|
| [`tools/drill_jig_4040_x1`](STL/tools/drill_jig_4040_x1.stl) | 1 | Bohrschablone für die Zugangsbohrungen im 4040 |
| [`rewinder/cover_x4`](STL/rewinder/cover_x4.stl) | 4 | Rewinder-Deckel, Doppelfeder |
| [`rewinder/interface_x4`](STL/rewinder/interface_x4.stl) | 4 | Spulenaufnahme, Doppelfeder |
| [`rewinder/shaft_x4`](STL/rewinder/shaft_x4.stl) | 4 | Welle mit zusätzlicher Nut für den Sicherungsring |
| [`rewinder/slipping_disc_x4`](STL/rewinder/slipping_disc_x4.stl) | 4 | Rutschscheibe, Doppelfeder |
| [`drive/motor_housing_a_x1`](STL/drive/motor_housing_a_x1.stl) | 1 | Motorgehäuse für NEMA11 |
| [`drive/motor_housing_b_x1`](STL/drive/motor_housing_b_x1.stl) | 1 | Motorgehäuse für NEMA11 |
| [`drawer/support_a_x1`](STL/drawer/support_a_x1.stl) | 1 | Schubladenträger, 0,4 mm schmaler |
| [`drawer/support_b_x1`](STL/drawer/support_b_x1.stl) | 1 | Schubladenträger, 0,4 mm schmaler |
| [`drawer/support_c_x1`](STL/drawer/support_c_x1.stl) | 1 | Schubladenträger, 0,4 mm schmaler |
| [`drawer/support_d_x1`](STL/drawer/support_d_x1.stl) | 1 | Schubladenträger, 0,4 mm schmaler |
| [`door/door_catch_shim_x2`](STL/door/door_catch_shim_x2.stl) | 2 | Halter für Türschnapper |
| [`door/door_seal_left_tpu_x1`](STL/door/door_seal_left_tpu_x1.stl) | 1 | Türdichtung, 287 mm, TPU 95A |
| [`door/door_seal_right_tpu_x1`](STL/door/door_seal_right_tpu_x1.stl) | 1 | Türdichtung, 287 mm, TPU 95A |
| [`door/door_seal_top_bottom_tpu_x2`](STL/door/door_seal_top_bottom_tpu_x2.stl) | 2 | Türdichtung, 200 mm, TPU 95A |
| [`door/door_slot_plug_tpu_x4`](STL/door/door_slot_plug_tpu_x4.stl) | 4 | Nutstopfen für die Türprofile, TPU 95A |
| [`door/door_seal_test_30mm_tpu`](STL/door/door_seal_test_30mm_tpu.stl) | Test | Passprobe, zuerst drucken |
| [`panels/catch_holder_top_x3`](STL/panels/catch_holder_top_x3.stl) | 3 | Panel-Schnapperhalter oben |
| [`panels/catch_holder_bottom_x3`](STL/panels/catch_holder_bottom_x3.stl) | 3 | Panel-Schnapperhalter unten |
| [`tophat/corner_front_left_x1`](STL/tophat/corner_front_left_x1.stl) | 1 | Tophat-Ecke |
| [`tophat/corner_front_right_x1`](STL/tophat/corner_front_right_x1.stl) | 1 | Tophat-Ecke |
| [`tophat/corner_rear_left_x1`](STL/tophat/corner_rear_left_x1.stl) | 1 | Tophat-Ecke |
| [`tophat/corner_rear_right_x1`](STL/tophat/corner_rear_right_x1.stl) | 1 | Tophat-Ecke |
| [`tophat/center_front_x1`](STL/tophat/center_front_x1.stl) | 1 | Mitte vorn mit Abluft |
| [`tophat/center_rear_x1`](STL/tophat/center_rear_x1.stl) | 1 | Mitte hinten |
| [`tophat/side_left_front_x1`](STL/tophat/side_left_front_x1.stl) | 1 | Lange Seite |
| [`tophat/side_left_rear_x1`](STL/tophat/side_left_rear_x1.stl) | 1 | Lange Seite |
| [`tophat/side_right_front_x1`](STL/tophat/side_right_front_x1.stl) | 1 | Lange Seite |
| [`tophat/side_right_rear_x1`](STL/tophat/side_right_rear_x1.stl) | 1 | Lange Seite |
| [`tophat/pane_clamp_tpu_x6`](STL/tophat/pane_clamp_tpu_x6.stl) | 6 | Niederhalter für die innere Scheibe, TPU |
| [`tophat/exhaust_slider_x1`](STL/tophat/exhaust_slider_x1.stl) | 1 | Abluftschieber |
| [`rear/connection_panel_x1`](STL/rear/connection_panel_x1.stl) | 1 | Anschlussblende hinten, 199,3 mm lang |
| [`rear/intake_slider_x1`](STL/rear/intake_slider_x1.stl) | 1 | Zuluftschieber |
| [`rear/ball_joint_oring_x1`](STL/rear/ball_joint_oring_x1.stl) | 1 | PTFE-Ausgang, Schlauch gleitet (Standard) |
| [`rear/ball_joint_ecas_x1`](STL/rear/ball_joint_ecas_x1.stl) | optional | Alternativer PTFE-Ausgang, ECAS04 hält den Schlauch |
| [`base/cable_passage_frame_x1`](STL/base/cable_passage_frame_x1.stl) | 1 | Kabeldurchlass im Boden |
| [`base/cable_passage_wedge_x1`](STL/base/cable_passage_wedge_x1.stl) | 1 | Kabeldurchlass, Keil |
| [`base/din_hanger_rail_1_left_x1`](STL/base/din_hanger_rail_1_left_x1.stl) | 1 | Halter für DIN-Schiene |
| [`base/din_hanger_rail_1_right_x1`](STL/base/din_hanger_rail_1_right_x1.stl) | 1 | Halter für DIN-Schiene |
| [`base/din_hanger_rail_2_left_x1`](STL/base/din_hanger_rail_2_left_x1.stl) | 1 | Halter für DIN-Schiene |
| [`base/din_hanger_rail_2_right_x1`](STL/base/din_hanger_rail_2_right_x1.stl) | 1 | Halter für DIN-Schiene |
| [`skirt/spacer_side_a_x2`](STL/skirt/spacer_side_a_x2.stl) | 2 | Skirt-Abstandshalter, 207,8 mm (vorn links, hinten rechts) |
| [`skirt/spacer_side_b_x2`](STL/skirt/spacer_side_b_x2.stl) | 2 | Skirt-Abstandshalter, 207,8 mm (hinten links, vorn rechts) |
| [`skirt/spacer_front_rear_x2`](STL/skirt/spacer_front_rear_x2.stl) | 2 | Skirt-Abstandshalter |
| [`climate/fan_mount_60mm_x1`](STL/climate/fan_mount_60mm_x1.stl) | 1 | Halter für den Umluftlüfter, 4 M3-Einsätze auf der lüfterabgewandten Seite |
| [`climate/desiccant_box_x1`](STL/climate/desiccant_box_x1.stl) | 1 | Trockenmittelfach, ~100 ml |
| [`climate/silica_cassette_x1`](STL/climate/silica_cassette_x1.stl) | 1 | Kassette für lose Silika-Kugeln, ~70 ml |
| [`climate/silica_cassette_cap_x1`](STL/climate/silica_cassette_cap_x1.stl) | 1 | Einrastender Deckel für die Kassette |
| [`climate/humidity_sensor_mount_x1`](STL/climate/humidity_sensor_mount_x1.stl) | 1 | Halter für den Feuchtesensor |
| [`electronics/skr_pico_mount_x1`](STL/electronics/skr_pico_mount_x1.stl) | 1 | SKR-Pico-Halter für die DIN-Schiene |
| [`electronics/skr_pico_spacer_4mm_x4`](STL/electronics/skr_pico_spacer_4mm_x4.stl) | 4 | Distanzhülse, 4 mm |
| [`door/door_frame_half_x2`](STL/door/door_frame_half_x2.stl) | 2 | Türrahmen, Hälfte (vorn und hinten gleich) |
| [`door/door_spacer_ring_x1`](STL/door/door_spacer_ring_x1.stl) | 1 | Distanzring zwischen den Türscheiben |
| [`door/door_handle_x1`](STL/door/door_handle_x1.stl) | 1 | Türgriff |
| [`panels/left/frame_bottom_middle_x1`](STL/panels/left/frame_bottom_middle_x1.stl) | 1 | Rahmen linkes Panel |
| [`panels/left/frame_corner_bottom_a_x1`](STL/panels/left/frame_corner_bottom_a_x1.stl) | 1 | Rahmen linkes Panel |
| [`panels/left/frame_corner_bottom_b_x1`](STL/panels/left/frame_corner_bottom_b_x1.stl) | 1 | Rahmen linkes Panel |
| [`panels/left/frame_corner_top_a_x1`](STL/panels/left/frame_corner_top_a_x1.stl) | 1 | Rahmen linkes Panel |
| [`panels/left/frame_corner_top_b_x1`](STL/panels/left/frame_corner_top_b_x1.stl) | 1 | Rahmen linkes Panel |
| [`panels/left/frame_side_a_x1`](STL/panels/left/frame_side_a_x1.stl) | 1 | Rahmen linkes Panel |
| [`panels/left/frame_side_b_x1`](STL/panels/left/frame_side_b_x1.stl) | 1 | Rahmen linkes Panel |
| [`panels/left/frame_top_middle_x1`](STL/panels/left/frame_top_middle_x1.stl) | 1 | Rahmen linkes Panel |
| [`panels/rear/frame_bottom_middle_x1`](STL/panels/rear/frame_bottom_middle_x1.stl) | 1 | Rahmen Rückpanel |
| [`panels/rear/frame_corner_bottom_a_x1`](STL/panels/rear/frame_corner_bottom_a_x1.stl) | 1 | Rahmen Rückpanel |
| [`panels/rear/frame_corner_bottom_b_x1`](STL/panels/rear/frame_corner_bottom_b_x1.stl) | 1 | Rahmen Rückpanel |
| [`panels/rear/frame_corner_top_a_x1`](STL/panels/rear/frame_corner_top_a_x1.stl) | 1 | Rahmen Rückpanel |
| [`panels/rear/frame_corner_top_b_x1`](STL/panels/rear/frame_corner_top_b_x1.stl) | 1 | Rahmen Rückpanel |
| [`panels/rear/frame_side_a_x1`](STL/panels/rear/frame_side_a_x1.stl) | 1 | Rahmen Rückpanel |
| [`panels/rear/frame_side_b_x1`](STL/panels/rear/frame_side_b_x1.stl) | 1 | Rahmen Rückpanel |
| [`panels/rear/frame_top_middle_x1`](STL/panels/rear/frame_top_middle_x1.stl) | 1 | Rahmen Rückpanel |
| [`panels/right/frame_bottom_middle_x1`](STL/panels/right/frame_bottom_middle_x1.stl) | 1 | Rahmen rechtes Panel |
| [`panels/right/frame_corner_bottom_a_x1`](STL/panels/right/frame_corner_bottom_a_x1.stl) | 1 | Rahmen rechtes Panel |
| [`panels/right/frame_corner_bottom_b_x1`](STL/panels/right/frame_corner_bottom_b_x1.stl) | 1 | Rahmen rechtes Panel |
| [`panels/right/frame_corner_top_a_x1`](STL/panels/right/frame_corner_top_a_x1.stl) | 1 | Rahmen rechtes Panel |
| [`panels/right/frame_corner_top_b_x1`](STL/panels/right/frame_corner_top_b_x1.stl) | 1 | Rahmen rechtes Panel |
| [`panels/right/frame_side_a_x1`](STL/panels/right/frame_side_a_x1.stl) | 1 | Rahmen rechtes Panel |
| [`panels/right/frame_side_b_x1`](STL/panels/right/frame_side_b_x1.stl) | 1 | Rahmen rechtes Panel |
| [`panels/right/frame_top_middle_x1`](STL/panels/right/frame_top_middle_x1.stl) | 1 | Rahmen rechtes Panel |
| [`drawer/lower_extension_a_x2`](STL/drawer/lower_extension_a_x2.stl) | 2 | Schubladenverlängerung, 2,5 mm höher als das Original |
| [`drawer/lower_extension_b_x2`](STL/drawer/lower_extension_b_x2.stl) | 2 | Schubladenverlängerung, 2,5 mm höher als das Original |
| [`base/din_hanger_rail_3_left_x1`](STL/base/din_hanger_rail_3_left_x1.stl) | 1 | Halter für DIN-Schiene |
| [`base/din_hanger_rail_3_right_x1`](STL/base/din_hanger_rail_3_right_x1.stl) | 1 | Halter für DIN-Schiene |
| [`tophat/magnet_plug_4040_x4`](STL/tophat/magnet_plug_4040_x4.stl) | 4 | Kreuzförmiger Magnetstopfen, Presssitz im 4040-Hohlraum (Arme 12 mm breit) |
| [`tophat/connector_a_x4`](STL/tophat/connector_a_x4.stl) | 4 | Verbinder, 5,8 mm |
| [`tophat/connector_b_x4`](STL/tophat/connector_b_x4.stl) | 4 | Verbinder, 6,0 mm |
| [`skirt/corner_body_x4`](STL/skirt/corner_body_x4.stl) | 4 | Skirt-Ecke, Körper |
| [`skirt/corner_bottom_x4`](STL/skirt/corner_bottom_x4.stl) | 4 | Skirt-Ecke, Unterteil |
| [`skirt/corner_top_plate_x4`](STL/skirt/corner_top_plate_x4.stl) | 4 | Skirt-Ecke, Deckplatte |
| [`skirt/front_panel_x1`](STL/skirt/front_panel_x1.stl) | 1 | Skirt vorn, Gitter, 203,2 mm lang |
| [`skirt/rear_panel_power_inlet_x1`](STL/skirt/rear_panel_power_inlet_x1.stl) | 1 | Skirt hinten, Gitter mit Öffnung für den Netzeingang, 203,2 mm lang |
| [`skirt/power_inlet_x1`](STL/skirt/power_inlet_x1.stl) | 1 | Netzeingang für die C14-Buchse, Ausschnitt 48 × 27,5 mm |
| [`skirt/front_rear_strip_x2`](STL/skirt/front_rear_strip_x2.stl) | 2 | Skirt vorn/hinten, obere Leiste, 202,7 mm lang |
| [`skirt/front_insert_x1`](STL/skirt/front_insert_x1.stl) | 1 | Skirt vorn, Einleger |
| [`skirt/rear_insert_x2`](STL/skirt/rear_insert_x2.stl) | 2 | Skirt hinten, Einleger links und rechts |
| [`skirt/side_panel_a_x2`](STL/skirt/side_panel_a_x2.stl) | 2 | Skirt Seite, Gitter außen A |
| [`skirt/side_panel_b_x2`](STL/skirt/side_panel_b_x2.stl) | 2 | Skirt Seite, Gitter außen B |
| [`skirt/side_panel_center_x2`](STL/skirt/side_panel_center_x2.stl) | 2 | Skirt Seite, Gitter Mitte |
| [`skirt/side_strip_a_x2`](STL/skirt/side_strip_a_x2.stl) | 2 | Skirt Seite, Leiste außen A |
| [`skirt/side_strip_b_x2`](STL/skirt/side_strip_b_x2.stl) | 2 | Skirt Seite, Leiste außen B |
| [`skirt/side_strip_center_x2`](STL/skirt/side_strip_center_x2.stl) | 2 | Skirt Seite, Leiste Mitte |
| [`skirt/side_insert_end_x4`](STL/skirt/side_insert_end_x4.stl) | 4 | Skirt Seite, Einleger außen |
| [`skirt/side_insert_center_x2`](STL/skirt/side_insert_center_x2.stl) | 2 | Skirt Seite, Einleger Mitte |

### Alternative: Tophat-Magnete in den Profilnuten

Ersetzt die vier Magnetstopfen im 4040 durch sechs Magnetpunkte auf den oberen Nuten der 4020: je einer in jedem Seitenteil und je einer im Mittelteil vorn und hinten. Sie sitzen auf der äußeren Nut, nur der vordere auf der inneren. Sinnvoll, wenn dein 4040 innen keinen Kreuz-Hohlraum hat. Die Seiten- und Mittelteile aus diesem Ordner ersetzen dann die aus `tophat/`. Die Ecken sind für beide Varianten gleich. Die innere Scheibe braucht eine zusätzliche Kerbe (siehe Scheibentabelle), und der vordere TPU-Niederhalter rückt 18 mm nach rechts. CAD: `CAD/tophat_alternative_slot_magnets.step`.

| Datei | Anzahl | Teil |
|---|---|---|
| [`tophat/alternative_slot_magnets/side_left_front_x1`](STL/tophat/alternative_slot_magnets/side_left_front_x1.stl) | 1 | Seitenteil links vorn |
| [`tophat/alternative_slot_magnets/side_left_rear_x1`](STL/tophat/alternative_slot_magnets/side_left_rear_x1.stl) | 1 | Seitenteil links hinten |
| [`tophat/alternative_slot_magnets/side_right_front_x1`](STL/tophat/alternative_slot_magnets/side_right_front_x1.stl) | 1 | Seitenteil rechts vorn |
| [`tophat/alternative_slot_magnets/side_right_rear_x1`](STL/tophat/alternative_slot_magnets/side_right_rear_x1.stl) | 1 | Seitenteil rechts hinten |
| [`tophat/alternative_slot_magnets/center_front_x1`](STL/tophat/alternative_slot_magnets/center_front_x1.stl) | 1 | Mitte vorn mit Abluft |
| [`tophat/alternative_slot_magnets/center_rear_x1`](STL/tophat/alternative_slot_magnets/center_rear_x1.stl) | 1 | Mitte hinten |
| [`tophat/alternative_slot_magnets/slot_magnet_seat_x6`](STL/tophat/alternative_slot_magnets/slot_magnet_seat_x6.stl) | 6 | Magnetsitz für die Profilnut |

Abweichende Kaufteile gegenüber den Listen oben: Magnet 8×3 mit Senkloch 12 statt 8, M3×6 Senkkopf 17 statt 19, M3-Einsatz 68 statt 70, zusätzlich 6 × M3×8 Senkkopf und 6 × M3-Nutenstein.

### Alternativen: Boden ohne Stegplatte

Zwei Ersatzlösungen für die 16-mm-Stegplatte, sinnvoll, wenn ein kleiner Zuschnitt zu teuer ist. Beide haben die gleichen Außenmaße, Schaumband und Kabeldurchlass bleiben also gleich. Du brauchst nur eine davon. Beide sind noch nicht gedruckt oder erprobt.

**Gedruckter Boden:** zwei Hälften mit Nut und Feder, das Schaumband hält sie zusammen. In ABS drucken, 10 % Füllung, oben und unten je 0,8 mm geschlossene Schichten, zusammen etwa 280 g. Keine Stützen, aber Brim und warme Druckkammer gegen Verzug. Druckgröße bis 196 × 210,5 mm. CAD: `CAD/floor_alternative_printed.step`.

**Doppelscheibe:** zwei 3-mm-Scheiben (siehe Scheibentabelle), dazwischen zwei Distanzrahmen nebeneinander. Nichts wird geklebt: Teile bündig stapeln und das Schaumband um alle Lagen führen. CAD: `CAD/floor_alternative_double_pane.step`.

| Datei | Anzahl | Teil |
|---|---|---|
| [`base/alternative_floor_printed/floor_front_x1`](STL/base/alternative_floor_printed/floor_front_x1.stl) | 1 | Gedruckter Boden, vordere Hälfte |
| [`base/alternative_floor_printed/floor_rear_x1`](STL/base/alternative_floor_printed/floor_rear_x1.stl) | 1 | Gedruckter Boden, hintere Hälfte mit Kabelausschnitt |
| [`base/alternative_floor_double_pane/spacer_frame_front_x1`](STL/base/alternative_floor_double_pane/spacer_frame_front_x1.stl) | 1 | Doppelscheibe, Distanzrahmen 10 mm vorn |
| [`base/alternative_floor_double_pane/spacer_frame_rear_x1`](STL/base/alternative_floor_double_pane/spacer_frame_rear_x1.stl) | 1 | Doppelscheibe, Distanzrahmen 10 mm hinten |

## Druckteile aus dem originalen YAMMU

Diese Teile aus [Zergie/YAMMU/STLs](https://github.com/Zergie/YAMMU/tree/main/STLs) drucken. Die Stückzahlen dort gelten für acht Spulen, für vier brauchst du:

| Ordner | Teile |
|---|---|
| `SpoolCarrier/Rewinder` | `[a]_nut` 4, `clutch` 4, `dial` 4, `bearing_holder` 4, `c-clip` 8 |
| `SpoolCarrier` | `middle_support_front_a/b`, `middle_support_back_a/b` je 1, `drawer_front_support` 2 |
| `SpoolCarrier/SlideExtension` | `ball_bearing_holder`, `ball_bearing_spacer`, `[a]_ball_bearing_sleeve` je 2 |
| `SpoolCarrier/Ptfe_Splitter` | `ptfe_splitter`, `_arm`, `_spacer`, `_endcap` je 1, `ptfe_sleeve` 4 |
| `Feeder` | `[a]_latch_a/b`, `[a]_latch_mirror_a/b` je 2, `latch_lock` 2, `end_cap` 2, `feeder_gear_housing` 2, `motor_housing_c` 1 |
| `ElectronicsBay` | `psu_din_rail_mount_a/b` je 1; aus `Nut6`: `cable_frame_anchor` 4, `wago_mount` 1 |
| `Frame/Nut6` | `blind_joint_plug` 13, `blind_joint_plug_I` 32 |
| `Heater_200` | `heater_case_lower/upper` je 1 |

Volumen und Oberfläche dieser Dateien (YAMMU-Commit `bfe1ad6`) stimmen auf 0,3 % mit dem hier verwendeten CAD-Modell überein. `Nut6` ist die Version für Profile mit 6-mm-Nut.

`lower_a/b` **nicht** aus dem Original drucken. Die Schublade sitzt hier 2,5 mm höher, deshalb `drawer/lower_extension_a/b` aus diesem Repository verwenden. Dasselbe gilt für alle anderen oben aufgeführten Teile.
