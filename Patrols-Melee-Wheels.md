# Patrols Melee Wheels

| Field | Value |
|---|---|
| Module | Patrols |
| Framework | Crews |
| Status | Testing |
| F6 toggle | - |
| F7 tools | - |
| Source | Apocapatrol 2.14.4 (MeleeWheels.cs) |
| Since | 0.1.0 |

## What it does
Your melee swings hit the wheels still fitted to raider cars (the game's swing passes through their trigger collider).

## How to use
Swing at a fitted wheel.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| - | `(none)` | - | Stands down when the Guns module handles fitted-wheel melee (`[Guns] MeleeOnWheels`) or Apocaraider is installed. |

## Notes
Uses `Services.Guns.HandlesFittedWheelMelee` (replaces Gunplay's Harmony patch on Apocapatrol).
