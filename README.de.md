# YAMMU NextGen

[English](README.md) · **Deutsch**

Ein beheizter Filament-Feeder mit Trockenbox für vier Spulen, gedacht für den Mehrmaterialdruck. Es ist eine geänderte Version von [YAMMU](https://github.com/Zergie/YAMMU) von Zergie, mit Schrittmotorantrieb, isoliertem Gehäuse und einem Controllerboard von der Stange.

> **Stand: nur Konstruktion.** Alles hier wurde im CAD konstruiert und auf Kollisionen geprüft. Gebaut oder getestet ist noch nichts. Geschwindigkeiten, Kräfte und Temperaturen sind gerechnet.

| Vorn | Hinten | Ohne rechtes Panel und obere Scheibe |
|---|---|---|
| ![Ansicht von vorn mit allen Panels](images/front_closed.png) | ![Ansicht von hinten mit allen Panels](images/rear.png) | ![Ansicht von vorn ohne rechtes Seitenpanel und äußere Tophat-Scheibe](images/front.png) |

## Unterschiede zu YAMMU

Alle Änderungen zeigt die Seite [Die Änderungen in Bildern](FEATURES.de.md).

- **Vier Spulen** statt acht. Rahmen: 280 × 500 mm.
- **Antrieb:** NEMA11-Schrittmotor mit 24T/32T-Pulleys und 108-mm-GT2-Riemen statt des bürstenlosen Motors. Die gerechnete Ladegeschwindigkeit liegt bei etwa 220 mm/s, siehe [Berechnung des Antriebs](DRIVE.de.md).
- **Rewinder:** zwei Federn pro Spule.
- **Gehäuse:** Doppelscheiben, Tophat mit Doppelscheibe, Boden aus Polycarbonat-Stegplatte (oder [gedruckt bzw. als Doppelscheibe](BOM.de.md#alternativen-boden-ohne-stegplatte)), Türdichtung aus TPU und Magnetschnapper an der Tür.
- **Klima:** Umluftlüfter, Schieber für Zu- und Abluft, Trockenmittelfach, Feuchtesensor und ein Hitzeschild aus Aluminium hinter der Heizung.
- **PTFE-Ausgang:** Kugelgelenk in einer festen Blende hinten. Der Schlauch gleitet beim Öffnen der Schublade mit.
- **Elektronik:** BTT SKR Pico V1.0 auf einer DIN-Schiene.

## Inhalt

| Ordner | Inhalt |
|---|---|
| [STL](STL) | Neue und geänderte Druckteile |
| [CAD](CAD) | STEP-Dateien der neuen und geänderten Baugruppen |
| [DXF](DXF) | Alle Scheiben, Bodenplatte und Hitzeschild, 1:1 |
| [BOM.de.md](BOM.de.md) | Profile, Scheiben, Schrauben, Kauf- und Druckteile |
| [DRIVE.de.md](DRIVE.de.md) | Berechnung von Motor, Riemenscheiben, Riemen und Geschwindigkeit |

Unveränderte Teile kommen aus dem originalen YAMMU-Repository. In der [Stückliste](BOM.de.md) steht, woher jedes Teil kommt.

## Vor dem Drucken und Kaufen

1. Drucke zuerst `door_seal_test_30mm_tpu` und `ball_joint_oring_x1`. Bei beiden hängt die Passung von deinem Drucker ab.
2. Schau ins Ende deiner 4040-Profile und wähle die [Befestigung des Tophats](#befestigung-zwei-varianten). Miss die Dicke der Schubladenschienen (12,7 mm) und die Lochabstände der Magnetschnapper (39 mm, Schließblech 34 mm).
3. Miss den Heizkern, bevor du das Heizungsgehäuse druckst.
4. Baue und teste zuerst einen Spulenplatz, bevor du alles viermal druckst. Die Rewinder-Feder begrenzt das Entladetempo.

Nimm für Teile im beheizten Innenraum ABS oder ASA. Erwartet werden dort 55–60 °C.

## Tophat

Der Tophat ist der isolierte, abnehmbare Deckel. Er sitzt bündig auf dem Rahmen (280 × 500 mm, 20 mm hoch), liegt auf 1 mm Schaumband und wird von Magneten gehalten. Du kannst ihn also ohne Werkzeug abheben.

- **Herkunft:** geändert nach dem Gasherbrum K3 von Annex, über Pandora's Summit. Er ist an die Maße dieses Rahmens angepasst, und die Ecken passen zu den kantigen 4040-Profilen. Für ihn gilt eine eigene [Lizenz](#quellen-und-lizenzen): nur nicht-kommerzielle Nutzung.
- **Rahmen:** vier Ecken, je ein Mittelteil vorn und hinten und vier Seitenteile, verbunden mit acht gedruckten Verbinderstiften.
- **Doppelscheibe:** Die äußere Scheibe (3 mm Acryl) halten 10 M3-Senkkopfschrauben. Die innere Scheibe (3 mm Polycarbonat, sie liegt im Heißluftstrom) liegt 10 mm darunter lose auf einer Kante. Sechs TPU-Niederhalter klemmen sie, sobald die äußere Scheibe verschraubt ist. Geklebt wird nichts.
- **Abluft:** Ein Schieber im vorderen Mittelteil lässt feuchte Luft hinaus. Beim Heizen öffnen, danach schließen. Mittelteil vorn und Schieber wurden am 01.01.2027 gemeinsam geändert, ältere Versionen passen nicht dazu.

### Befestigung: zwei Varianten

Schau zur Auswahl ins Ende deiner 4040-Profile. Drucke nur eine Variante. Erprobt ist noch keine.

| | Magnetstopfen (Standard) | Nutmagnete (Alternative) |
|---|---|---|
| Passt, wenn | das 4040 innen ein Kreuz mit 12 mm breiten Armen hat | das 4040 innen anders aussieht oder du mehr Haltepunkte willst |
| Haltepunkte | 4, in den Ecken | 6, je einer pro Seitenteil und pro Mittelteil vorn und hinten |
| Am Rahmen | eingepresster Stopfen im Ende jedes 4040 | M3-Nutenstein und gedruckter Sitz auf der äußeren oberen Nut der 4020 (vorn auf der inneren) |
| Magnete 8×3 | 8 | 12 |
| Dateien | [`STL/tophat`](STL/tophat), `CAD/tophat.step` | Seitenteile, Mittelteile und Sitz aus [`STL/tophat/alternative_slot_magnets`](STL/tophat/alternative_slot_magnets), alles andere aus `STL/tophat`, `CAD/tophat_alternative_slot_magnets.step` |
| Stückliste | Haupttabellen der [Stückliste](BOM.de.md) | [Abweichungen in der Stückliste](BOM.de.md#alternative-tophat-magnete-in-den-profilnuten) |

- **Polung, beide Varianten:** Die Senkseiten der Magnete zeigen zueinander. Die Hälfte braucht den Nordpol auf der Senkseite, die andere Hälfte den Südpol. Prüfe das **vor** dem Einschrauben.
- **Nur leicht anziehen:** Magnete sind spröde.
- **Drucken:** Die Rahmenteile des Tophats liegen mit der Unterseite auf dem Bett. Die Magnettaschen sind für den Druck ohne Stützen ausgelegt: Ihre gestuften Decken sind für 0,2 mm Schichthöhe gemacht, auch in der ersten Schicht. Die Luftschlitze haben 45°-Dächer mit 2 mm breiten Brücken, und die Schiebernut hat keine überhängende Lippe. Auch das vordere Mittelteil ist damit für den Druck ohne Stützen ausgelegt. Der Abluftschieber wird flach auf dem Rücken gedruckt. Noch nicht probegedruckt.
- **Nutmagnete ausrichten:** Zieh die M3×8 nur so weit an, dass sie sich noch schieben lassen. Setz den Tophat auf, heb ihn vorsichtig ab und zieh dann fest.

## Hinweise zum Zusammenbau

- Drucke die hintere Anschlussblende (`connection_panel`) kopfüber, mit der Oberseite und dem Absatz auf dem Bett, und den Lüfterhalter (`fan_mount`) mit der Lüfterseite aufs Bett. Die Dateien liegen schon richtig und sind für den Druck ohne Stützen ausgelegt. Noch nicht probegedruckt. Anschlussblende und Zuluftschieber wurden am 01.01.2027 gemeinsam geändert, ältere Versionen passen nicht dazu.
- Schiebe die Schieber für Zu- und Abluft in ihre Nuten, **bevor** du die Blende montierst und die Tophat-Teile fügst.
- Die Silika-Kassette mit losen Kugeln ab 2 mm füllen. Zum Entnehmen das Rückpanel abnehmen, die Kassette an der Griffleiste 30 mm anheben und nach hinten herausziehen. Die Kugeln zum Trocknen im Ofen ausschütten, die Kassette selbst ist nicht ofenfest.
- Bohre die Wellenbohrung in den `middle_support`-Teilen auf 8,2 mm auf.
- Senke die Löcher **aller** Schließbleche (Tür und Panels) auf Ø6 × 90° an, sonst stehen die Schraubenköpfe vor und die Magnete schließen nicht.
- **Tür:** Schneide M5-Gewinde in die Enden der beiden waagerechten 2020-Profile und bohre je zwei Zugangslöcher Ø5 in die senkrechten, 10 mm von jedem Ende. Setz die beiden Scheiben mit dem Distanzring dazwischen in die zwei gleichen Rahmenhälften ein, mit 1 mm Schaumband ringsum. Schieb das Paket zwischen die Profile, die Federn sitzen in den Nuten. Setz dann das zweite senkrechte Profil auf und zieh die vier M5×16 durch die Zugangslöcher fest.
- **Seiten- und Rückpanels:** Setz zuerst alle Einschmelzhülsen, auch die zwei je Schließblech, **bevor** die Scheiben hineinkommen. Leg die Scheiben in die Nuten der Rahmenteile, füg die Teile zusammen und verschraub sie mit 8 × M3×6 je Panel. Schraub danach die Schließbleche mit M3×12 Senkkopf an.
- **Skirt:** Montier die DIN-Schienen-Halter vor dem Skirt. Unter jede M3×16 gehört eine M3-Scheibe, sonst stößt die Schraube am Nutgrund an.
- **Skirt hinten:** `rear_panel_power_inlet`, `power_inlet` und `rear_insert` liegen druckfertig. Die Gitterfläche liegt außen auf dem Bett, der Netzeingang mit der Innenseite. Prüf die Vorschau im Slicer, noch nicht probegedruckt.
- Binde die PTFE-Schläuche mindestens 6 mm höher, sonst streifen sie beim Öffnen der Schublade am vorderen Rahmenprofil.
- Lass außen etwa 380 mm Schlauchreserve.

## Netzanschluss 230 V

**Lebensgefahr. Lass diesen Teil von einer Elektrofachkraft anschließen und prüfen.** Die Angaben hier ersetzen keine Prüfung.

- Im hinteren Skirt sitzt eine Platte für eine einrastende C14-Kaltgerätebuchse mit Schalter und Sicherungsfach (Ausschnitt 48 × 27,5 mm). Vergleich den Ausschnitt vor dem Druck mit deiner Buchse.
- L und N laufen über Schalter und Sicherung (10 A träge) zum Netzteil. Das LRS-600 nimmt bei 230 V bis zu 7,5 A auf, der Einschaltstrom ist deutlich höher.
- Stell den Spannungswähler am LRS-600 auf **230 V**, bevor du es zum ersten Mal einschaltest.
- PE geht an die Erdungsklemme des Netzteils **und** an den Aluminiumrahmen, die Türprofile und das Hitzeschild. Kratz die Eloxalschicht an den Anschlussstellen weg.
- Nimm mindestens 1 mm² Leitung und isolierte Flachsteckhülsen. Fixier die Leitungen gegen Zug und halte sie von den 24-V-Kabeln getrennt. Deck offene Netzklemmen ab.

## Sicherheit der Heizung

- Die Lamellen des PTC-Kerns stehen unter **24 V Spannung** und können 260 °C erreichen. Das Board schaltet nur die Minusseite, die Lamellen führen also auch bei ausgeschalteter Heizung Spannung.
- Isoliere den Kern mit Glimmer oder Keramikpapier. Temperaturfühler, Thermoschalter und Hitzeschild dürfen die Lamellen nicht elektrisch berühren.
- Setze eine 10-A-Sicherung in die Plusleitung der Heizung und eine eigene 5-A-Sicherung in die Plusleitung für Board und Lüfter.
- Thermoschalter (160 °C) und Thermosicherung liegen in Reihe mit der Heizung. ABS wird schon bei etwa 100 °C weich. Setze deshalb einen zweiten Thermoschalter (90 °C, Öffner) außen auf das Heizungsgehäuse, ebenfalls in Reihe.
- Drucke das Heizungsgehäuse aus hitzefestem Material wie PC oder PA-CF, nicht aus ABS.
- Der Umluftlüfter muss immer zusammen mit der Heizung laufen.
- Lass die Heizung nicht unbeaufsichtigt, bis du die Temperaturen an der inneren Rückscheibe und der inneren Tophat-Scheibe gemessen hast.

## Anschlüsse (SKR Pico V1.0)

| Funktion | Anschluss | GPIO |
|---|---|---|
| NEMA11 | E | step 14, dir 13, enable 15, UART 9/8, Adresse 3 |
| Heizung | HE | 23 |
| Heizungslüfter / Umluftlüfter | FAN1 / FAN2 | 17 / 18 |
| frei (z. B. für einen Elektroniklüfter, im CAD nicht vorgesehen) | FAN3 | 20 |
| Fühler Heizung / Innenraum | TH0 / THB | 27 / 26 |
| Latch-Servo 1 / 2 | SERVOS / RGB | 29 / 24 |
| Filamentsensoren | X-, Y-, Z-, E0-STOP | 4 / 3 / 25 / 16 |
| Feuchtesensor (I²C) | IO0 / IO1, 3,3 V vom SWD-Stecker | 0 SDA, 1 SCL (`i2c0a`) |

Versorge den Feuchtesensor mit 3,3 V, nicht mit 5 V.

## Startwerte für die Firmware

Für Klipper mit [Happy Hare](https://github.com/moggieuk/Happy-Hare). Die Werte sind gerechnet und nicht getestet. Woher sie kommen, steht in der [Berechnung des Antriebs](DRIVE.de.md).

```ini
# Stepper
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
gear_unload_accel: 100   # in 25er-Schritten bis etwa 200 erhöhen, solange der Rewinder mitkommt
gear_homing_speed: 80
```

## Quellen und Lizenzen

Das Projekt steht unter der [GNU GPL v3](LICENSE), ausgenommen Teile, für die unten eine andere Lizenz genannt ist.

> **Tophat: nur nicht-kommerzielle Nutzung.** Die Dateien in `STL/tophat` und `CAD/tophat*.step` stehen nicht unter der GPL. Sie gehen auf eine Konstruktion von Annex Engineering zurück und werden unter der [Annex-Lizenz](LICENSES/ANNEX-EULA.md) weitergegeben. Ohne Erlaubnis von Annex Engineering dürfen diese Teile nicht verkauft werden.

| Quelle | Verwendet für | Lizenz |
|---|---|---|
| [YAMMU](https://github.com/Zergie/YAMMU) von Zergie | Grundkonstruktion | GPL v3 |
| [Stronger Compact Spool Auto-Rewinder](https://www.printables.com/model/784434-stronger-compact-spool-auto-rewinder) von rans_1668459 | `STL/rewinder`, `CAD/rewinder_*` (geändert) | [GPL v2](LICENSES/GPL-2.0.txt), laut Angabe bei YAMMU |
| [Gasherbrum K3](https://github.com/Annex-Engineering/Gasherbrum-K3) von [Annex Engineering](https://github.com/Annex-Engineering), über [Pandora's Summit](https://github.com/ruiqimao/VoronStuff/tree/main/Pandoras_Summit) von ruiqimao | `STL/tophat`, `CAD/tophat*.step` (geändert) | [Annex-Lizenz](LICENSES/ANNEX-EULA.md), nicht-kommerziell |
| [DoomCube 2](https://github.com/FrankenVoron/DoomCube-2) von FrankenVoron | Skirt (geändert), Türgriff | GPL v3 |
| [Tip-In Magnetic Panels](https://github.com/FrankenVoron/DoomCube-2/tree/main/Mods/KayosMaker/Tip_In_Magnetic_Panels) von KayosMaker, in der [schmaleren Version](https://github.com/jmeier5261/Voron_Mods/tree/main/Thinner%20Tip%20In%20Doom%20Panels) von jmeier5261 | Rahmen der Seiten- und Rückpanels (geändert) | GPL v3 |
| [Bowden Guide with 360° Print-in-Place Joint](https://www.printables.com/model/301503) von Dennis Bauer | PTFE-Ausgang (geändert) | GPL v3 |

Alle Teile wurden zwischen Oktober 2026 und Januar 2027 geändert. YAMMU baut auf Voron Trident, ERCF v2 und weiteren Community-Projekten auf, siehe die [Quellenangaben dort](https://github.com/Zergie/YAMMU#credits-and-related-projects).
