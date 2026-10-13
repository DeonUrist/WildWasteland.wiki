# Seat And Arm Poses

| Field | Value |
|---|---|
| Module | Patrols |
| Framework | Crews |
| Status | Testing |
| F6 toggle | - |
| F7 tools | Seat & turret poses → Driver & passenger poses, Raider arm & weapon poses, Turret rider pose |
| Source | Apocapatrol 2.14.4 (Pose.cs, Plugin.cs pose settings) |
| Since | 0.1.0 |

## What it does
One seated pose for every live occupant: hips at the seat anchor plus an offset, thigh / knee / arm angles, legs and arms closed in, motorcycle riders reaching for the grips. Each human type has its own arm and weapon pose for shooting from the seat. These were hidden behind `PoseConfiguration = true`; now they are always editable live in F7.

## How to use
F7 → Seat & turret poses. Changes apply live.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F7 | `[Patrols / Pose] OffsetX/Y/Z, Enabled, ThighAngle, KneeAngle, ArmAngle, ...Closer, BikeArmAngle, BikeArmSpread, ElbowAngle` | 0/-0.3/0, true, 85, 30, 65, 10, 55, 22, 25 | Shared seat pose. |
| F7 | `[Patrols / Pose.<Human>] LeftArm/LeftElbow/LeftHand/RightArm/RightElbow/RightHand x Vertical/Horizontal/Rotation, WeaponPosition/Rotation XYZ` | per human | Per-human arms and weapon. |

## Notes
Pose work is LOD-reduced by camera distance (every 4th frame beyond 120 m, 16th beyond 300 m).
