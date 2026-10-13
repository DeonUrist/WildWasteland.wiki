# Ranged Combat

| Field | Value |
|---|---|
| Module | Patrols |
| Framework | Crews |
| Status | Testing |
| F6 toggle | `[Patrols] Ranged combat` |
| F7 tools | Patrols & vehicles → Combat tuning |
| Source | Apocapatrol 2.14.4 (Passenger.cs) |
| Since | 0.1.0 |

## What it does
Ranged humans (Boltjaw, Flexa, Lugnut, Scrud, Sprokka) in a car use their vanilla targeting and ranged attack: the passenger whenever a target is in the fire arc, the driver in bursts. The upper body turns toward the target; melee weapons are hidden while seated.

## How to use
Automatic.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[Patrols] Ranged combat` | true | Off = everybody just rides along. |
| F6 | `[Patrols / Combat] ShootDistance` | 40 | Only targets closer than this, m. |
| F7 | `[Patrols / Combat tuning] FireArcHalfAngle, MaxAimPitch, AimTurnSpeed, FireBurstSeconds, FireIntervalMin/Max` | 100, 35, 180, 3, 8/20 | Arcs and bursts. |
