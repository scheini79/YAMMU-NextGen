# Drive calculation

**English** · [Deutsch](DRIVE.de.md)

Motor, pulleys, belt, feed force and loading time for the NEMA11 drive.

> **Calculated, not measured.** The torque curve comes from the motor manufacturer. The 24 V values are extrapolated from it with a simplified motor model. Dimensions are taken from the CAD model.

## Input values

| Value | | Source |
|---|---|---|
| Motor | StepperOnline 11HS18-0674S, 1.8° | Data sheet |
| Holding torque | 10 N·cm | Data sheet |
| Rated current | 0.67 A per phase, taken as RMS | Data sheet |
| Resistance / inductance | 6.8 Ω / 4.9 mH | Data sheet |
| Supply voltage | 24 V | Design |
| Drive gear groove diameter `d` | 7.2 mm | CAD |
| Belt efficiency `η` | 0.95 | Assumption |

## Pulleys and belt

The motor drives the axle through a GT2 belt with 2 mm pitch.

| | Previous version | **NextGen** |
|---|---|---|
| Motor pulley / axle pulley | 16T / 32T | **24T / 32T** |
| Ratio `i` | 2 : 1 | **1.333 : 1** |
| Pitch diameters `d1` / `d2` | 10.19 / 20.37 mm | **15.28 / 20.37 mm** |
| Closed belt `L` | 100 mm (50 teeth) | **108 mm (54 teeth)** |
| Centre distance `C` | 25.49 mm | **25.87 mm** |
| Wrap angle on the motor pulley | 157° | **169°** |
| Teeth in mesh | 7 | **11** |

```text
pitch diameter   d1 = 24 · 2 / π = 15.28 mm
belt length      L  = 2C + π (d1 + d2) / 2 + (d2 − d1)² / (4C)
                    = 51.75 + 56.00 + 0.25 = 108.00 mm   for C = 25.875 mm
wrap angle       α  = 180° − 2 · asin((d2 − d1) / (2C)) = 168.7°
teeth in mesh    24 · 168.7 / 360 = 11.2
```

The centre distance in the CAD model is 25.87 mm. The motor slots allow ±1.5 mm for tensioning.

## Speed

```text
filament per axle turn   π · 7.2 = 22.62 mm   → rotation_distance
filament speed           v [mm/s] = n [rpm] · 22.62 / (60 · 1.333) = 0.2827 · n
resolution               22.62 / (1.333 · 3200) = 0.0053 mm per 1/16 microstep
```

At the same motor speed, the 24T pulley moves the filament 1.5 times as fast as the 16T pulley.

## Motor torque

Manufacturer's curve, measured with a DM320T driver at **15 V and 0.71 A peak**:

| Speed (rpm) | 75 | 150 | 225 | 300 | 375 | 450 | 525 | 600 | 675 |
|---|---|---|---|---|---|---|---|---|---|
| Torque (N·cm) | 8.1 | 9.6 | 9.5 | 9.5 | 8.6 | 8.1 | 6.9 | 6.0 | 5.7 |

At higher speed, the supply voltage can no longer push the full current through the winding, and the torque drops. The model estimates this speed for both conditions:

```text
V² = (I·R + Kt·ω)² + (50·ω·L·I)²     I = peak current, 50 pole pairs
Kt = 0.10 N·m / 0.95 A = 0.105 N·m/A

15 V, 0.71 A peak  →  559 rpm
24 V, 0.95 A peak  →  772 rpm        factor 1.38
```

The calculation below uses a factor of 1.37: the torque at speed `n` on 24 V is read from the curve at `n / 1.37`. The torque at low speed is **not** raised, although the rated current is higher than the test current.

## Feed force

```text
F = M · η · i / (d / 2)

24T/32T:  F [N] = 3.52 · M [N·cm]
16T/32T:  F [N] = 5.28 · M [N·cm]
```

| Filament speed | Motor, 24T | Torque | **Force, 24T** | Motor, 16T | Force, 16T |
|---|---|---|---|---|---|
| 50 mm/s | 177 rpm | 9.6 N·cm | **34 N** | 265 rpm | 50 N |
| 100 mm/s | 354 rpm | 9.5 N·cm | **33 N** | 531 rpm | 45 N |
| 150 mm/s | 531 rpm | 8.5 N·cm | **30 N** | 796 rpm | 33 N |
| 200 mm/s | 707 rpm | 7.0 N·cm | **25 N** | 1061 rpm | no data |
| 220 mm/s | 778 rpm | 6.4 N·cm | **22 N** | 1167 rpm | no data |
| 250 mm/s | 884 rpm | 5.8 N·cm | **20 N** | 1326 rpm | no data |

These are upper limits at which the motor starts to lose steps. Plan with about half of them, which leaves **11 N at 220 mm/s**. "No data" means that the speed is beyond the end of the scaled curve (925 rpm).

The 24T pulley costs a third of the force at low speed. In return, 220 mm/s stays within the range covered by the curve.

The real limit may be lower, because the drive gears can slip on the filament first. Their grip has not been calculated.

## Loading time

Example for a 743 mm Bowden tube, starting and ending at standstill:

```text
t = s / v + v / a
```

| | Speed `v` | Acceleration `a` | Time |
|---|---|---|---|
| Original brushless motor settings | 300 mm/s | 100 mm/s² | 5.5 s |
| 16T/32T | 150 mm/s | 100 mm/s² | 6.5 s |
| **24T/32T, loading** | 220 mm/s | 300 mm/s² | **4.1 s** |
| **24T/32T, unloading, start value** | 220 mm/s | 100 mm/s² | **5.6 s** |
| 24T/32T, unloading, target | 220 mm/s | 200 mm/s² | 4.5 s |

- **Loading:** Pulling a full 1 kg spool up to speed at 300 mm/s² takes only about 0.2 N, plus friction. The motor has enough reserve for that.
- **Unloading:** The rewinder spring has to accelerate the spool. Its force is unknown, so raise `gear_unload_accel` in small steps.

## Settings

```ini
rotation_distance: 22.62
gear_ratio: 32:24
run_current: 0.6
```

- `run_current: 0.6` is slightly below the rated 0.67 A to keep the motor cooler. Low-speed torque can drop by up to about 10 %.
- Use spreadCycle for fast loading. The curve was not measured in StealthChop mode, which loses torque at high speed.
- Calibrate `rotation_distance` on the real machine. The effective groove diameter depends on how deep the teeth bite into the filament.
- To find the real limit, raise the speed until the motor loses steps, then stay about 30 % below that value.
