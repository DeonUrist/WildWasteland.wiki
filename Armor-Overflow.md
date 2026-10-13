# Armor Overflow

| Field | Value |
|---|---|
| Module | Guns |
| Framework | Ammo |
| Status | Testing |
| F6 toggle | `[Guns] ArmorOverflow` |
| F7 tools | Weapons & HUD → Armor & overflow |
| Source | Gunplay 1.3.0 (ArmorOverflow.cs, ArmorOverflowTransfer.cs) |
| Since | 0.1.0 |

## What it does
Switching to body armor with a lower capacity used to delete the armor points above it. Now one armor plate drops for each full 50 points of excess; less than 50 produces nothing.

## How to use
Automatic.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[Guns] ArmorOverflow` | true | Off = the game deletes the excess. |

## Notes
Plates are save-registered items. A failed drop keeps the armor and retries every second.
