# Berechnung des Antriebs

[English](DRIVE.md) · **Deutsch**

Motor, Riemenscheiben, Riemen, Vorschubkraft und Ladezeit für den NEMA11-Antrieb.

> **Gerechnet, nicht gemessen.** Die Drehmomentkurve stammt vom Motorhersteller. Die Werte für 24 V sind daraus mit einem vereinfachten Motormodell hochgerechnet. Die Maße stammen aus dem CAD-Modell.

## Ausgangswerte

| Größe | | Quelle |
|---|---|---|
| Motor | StepperOnline 11HS18-0674S, 1,8° | Datenblatt |
| Haltemoment | 10 N·cm | Datenblatt |
| Nennstrom | 0,67 A je Phase, als Effektivwert angenommen | Datenblatt |
| Widerstand / Induktivität | 6,8 Ω / 4,9 mH | Datenblatt |
| Versorgungsspannung | 24 V | Vorgabe |
| Rillendurchmesser des Antriebsrads `d` | 7,2 mm | CAD |
| Wirkungsgrad des Riemens `η` | 0,95 | Annahme |

## Riemenscheiben und Riemen

Der Motor treibt die Achse über einen GT2-Riemen mit 2 mm Teilung an.

| | Vorherige Version | **NextGen** |
|---|---|---|
| Riemenscheibe Motor / Achse | 16T / 32T | **24T / 32T** |
| Übersetzung `i` | 2 : 1 | **1,333 : 1** |
| Teilkreise `d1` / `d2` | 10,19 / 20,37 mm | **15,28 / 20,37 mm** |
| Geschlossener Riemen `L` | 100 mm (50 Zähne) | **108 mm (54 Zähne)** |
| Achsabstand `C` | 25,49 mm | **25,87 mm** |
| Umschlingung an der Motorscheibe | 157° | **169°** |
| Zähne im Eingriff | 7 | **11** |

```text
Teilkreis        d1 = 24 · 2 / π = 15,28 mm
Riemenlänge      L  = 2C + π (d1 + d2) / 2 + (d2 − d1)² / (4C)
                    = 51,75 + 56,00 + 0,25 = 108,00 mm   für C = 25,875 mm
Umschlingung     α  = 180° − 2 · asin((d2 − d1) / (2C)) = 168,7°
Zähne im Eingriff   24 · 168,7 / 360 = 11,2
```

Im CAD-Modell beträgt der Achsabstand 25,87 mm. Die Langlöcher am Motor erlauben ±1,5 mm zum Spannen.

## Geschwindigkeit

```text
Filament je Achsumdrehung   π · 7,2 = 22,62 mm   → rotation_distance
Filamentgeschwindigkeit     v [mm/s] = n [U/min] · 22,62 / (60 · 1,333) = 0,2827 · n
Auflösung                   22,62 / (1,333 · 3200) = 0,0053 mm je 1/16-Mikroschritt
```

Bei gleicher Motordrehzahl fördert die 24T-Scheibe das Filament 1,5-mal so schnell wie die 16T-Scheibe.

## Drehmoment des Motors

Kurve des Herstellers, gemessen mit einem DM320T-Treiber bei **15 V und 0,71 A Spitze**:

| Drehzahl (U/min) | 75 | 150 | 225 | 300 | 375 | 450 | 525 | 600 | 675 |
|---|---|---|---|---|---|---|---|---|---|
| Drehmoment (N·cm) | 8,1 | 9,6 | 9,5 | 9,5 | 8,6 | 8,1 | 6,9 | 6,0 | 5,7 |

Bei höherer Drehzahl reicht die Spannung nicht mehr aus, um den vollen Strom durch die Wicklung zu treiben, und das Drehmoment fällt ab. Das Modell schätzt diese Drehzahl für beide Fälle:

```text
V² = (I·R + Kt·ω)² + (50·ω·L·I)²     I = Spitzenstrom, 50 Polpaare
Kt = 0,10 N·m / 0,95 A = 0,105 N·m/A

15 V, 0,71 A Spitze  →  559 U/min
24 V, 0,95 A Spitze  →  772 U/min    Faktor 1,38
```

Die folgende Rechnung verwendet den Faktor 1,37: Das Drehmoment bei Drehzahl `n` und 24 V wird in der Kurve bei `n / 1,37` abgelesen. Das Drehmoment bei niedriger Drehzahl ist **nicht** höher angesetzt, obwohl der Nennstrom über dem Prüfstrom liegt.

## Vorschubkraft

```text
F = M · η · i / (d / 2)

24T/32T:  F [N] = 3,52 · M [N·cm]
16T/32T:  F [N] = 5,28 · M [N·cm]
```

| Filamentgeschwindigkeit | Motor, 24T | Drehmoment | **Kraft, 24T** | Motor, 16T | Kraft, 16T |
|---|---|---|---|---|---|
| 50 mm/s | 177 U/min | 9,6 N·cm | **34 N** | 265 U/min | 50 N |
| 100 mm/s | 354 U/min | 9,5 N·cm | **33 N** | 531 U/min | 45 N |
| 150 mm/s | 531 U/min | 8,5 N·cm | **30 N** | 796 U/min | 33 N |
| 200 mm/s | 707 U/min | 7,0 N·cm | **25 N** | 1061 U/min | keine Daten |
| 220 mm/s | 778 U/min | 6,4 N·cm | **22 N** | 1167 U/min | keine Daten |
| 250 mm/s | 884 U/min | 5,8 N·cm | **20 N** | 1326 U/min | keine Daten |

Das sind Höchstwerte, ab denen der Motor Schritte verliert. Plane mit etwa der Hälfte, dann bleiben **11 N bei 220 mm/s**. „Keine Daten“ heißt, dass die Drehzahl hinter dem Ende der umgerechneten Kurve liegt (925 U/min).

Die 24T-Scheibe kostet bei niedriger Geschwindigkeit ein Drittel der Kraft. Dafür bleiben 220 mm/s in dem Bereich, den die Kurve abdeckt.

Die tatsächliche Grenze kann niedriger liegen, weil die Antriebsräder vorher auf dem Filament durchrutschen können. Ihr Halt ist nicht berechnet.

## Ladezeit

Beispiel für einen 743 mm langen Bowden-Schlauch, vom Stillstand bis zum Stillstand:

```text
t = s / v + v / a
```

| | Geschwindigkeit `v` | Beschleunigung `a` | Zeit |
|---|---|---|---|
| Werte des originalen Brushless-Motors | 300 mm/s | 100 mm/s² | 5,5 s |
| 16T/32T | 150 mm/s | 100 mm/s² | 6,5 s |
| **24T/32T, Laden** | 220 mm/s | 300 mm/s² | **4,1 s** |
| **24T/32T, Entladen, Startwert** | 220 mm/s | 100 mm/s² | **5,6 s** |
| 24T/32T, Entladen, Ziel | 220 mm/s | 200 mm/s² | 4,5 s |

- **Laden:** Um eine volle 1-kg-Spule mit 300 mm/s² zu beschleunigen, genügen etwa 0,2 N plus Reibung. Dafür hat der Motor genug Reserve.
- **Entladen:** Hier muss die Feder des Rewinders die Spule beschleunigen. Ihre Kraft ist nicht bekannt, deshalb `gear_unload_accel` in kleinen Schritten erhöhen.

## Einstellungen

```ini
rotation_distance: 22.62
gear_ratio: 32:24
run_current: 0.6
```

- `run_current: 0.6` liegt etwas unter dem Nennstrom von 0,67 A, damit der Motor kühler bleibt. Das Drehmoment bei niedriger Drehzahl kann dadurch um bis zu etwa 10 % sinken.
- Für schnelles Laden spreadCycle verwenden. Die Kurve wurde nicht im StealthChop-Modus gemessen, und dieser verliert bei hoher Drehzahl Drehmoment.
- `rotation_distance` am echten Gerät kalibrieren. Der wirksame Rillendurchmesser hängt davon ab, wie tief die Zähne ins Filament greifen.
- Für die tatsächliche Grenze die Geschwindigkeit erhöhen, bis der Motor Schritte verliert, und dann etwa 30 % darunter bleiben.
