# Selection Dot

| Field | Value |
|---|---|
| Module | HUD |
| Framework | Crosshair |
| Status | Testing |
| F6 toggle | `[HUD] SelectionDot` |
| F7 tools | Weapons & HUD → HUD |
| Source | Gunplay HUD 1.2.2 (CrosshairController.cs) |
| Since | 0.1.0 |

## What it does
Shows or hides the small dot the game draws at the screen centre when you have no weapon in hand (used to aim at items and doors). Independent of the weapon crosshair style.

## How to use
Turn `[HUD] SelectionDot` off to hide the dot; on to show it again. Applies at once.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[HUD] SelectionDot` | true | Show the unarmed selection dot. |

## Notes
The dot is hidden by scaling it to zero; the game keeps controlling when it is active. Its original size is restored on scene load and when the module is turned off. Old `TurnOffCrosshair = true` is migrated to `SelectionDot = false`.
