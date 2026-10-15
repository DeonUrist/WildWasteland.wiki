# Ironsight Zoom

| Field | Value |
|---|---|
| Module | Guns |
| Framework | Camera |
| Status | Testing |
| F6 toggle | `[Guns] IronsightWheelZoom` |
| F7 tools | - |
| Source | Wild Wasteland 0.1.3 (Ironsights.cs) |
| Since | 0.1.3 |

## What it does
In first person, scroll while aiming down sights to zoom smoothly up to 3x beyond the weapon's normal view from 0.1.26 RC23. This also applies to scopes. Leaving sights resets the zoom; third person keeps its own zoom controls. Transparent effects use the zoomed projection too. Scoped sniper rifles extend the map fog cone to 1.5x normal exploration range, without identifying targets or showing names; see [[Binocular-Exploration]].

## How to use
Aim down sights, then scroll up to zoom in or down to zoom out.

RC19 (Testing): the active weapon's own sights must be fully raised. Empty hands, melee weapons and lowered sights cannot activate extra zoom; lowering or holstering the weapon resets it immediately.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[Guns] IronsightWheelZoom` | true | Enables mouse-wheel zoom while aiming in first person. |
