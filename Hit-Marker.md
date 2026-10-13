# Hit Marker

| Field | Value |
|---|---|
| Module | HUD |
| Framework | HitFeedback |
| Status | Testing |
| F6 toggle | `[HUD] HitMarker` |
| F7 tools | Weapons & HUD → HUD (TEST HIT / TEST HEADSHOT) |
| Source | Gunplay HUD 1.2.2 (Hud.cs, VanillaHits.cs) |
| Since | 0.1.0 |

## What it does
A diagonal cross flashes briefly at the screen centre when your bullet hits a creature: white for a body hit, red for a headshot. Hits on vehicle parts, corpses and scenery do not show it.

## How to use
Automatic. Needs `[HUD] HitFeedback` and `[HUD] HitMarker` on.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[HUD] HitFeedback` | true | Master switch for marker, numbers and headshot sound. |
| F6 | `[HUD] HitMarker` | true | Show the hit marker. |
| F7 | `[HUD / Hit feedback] HitMarkerSize` | 22 | Size, px. |
| F7 | `[HUD / Hit feedback] MarkerSeconds` | 0.18 | How long it shows, s. |
| F7 | `[HUD / Hit feedback] MergeSeconds` | 0.05 | Hits on the same target within this time count as one. |

## Notes
With the Guns module's projectiles on, Guns reports the hits; otherwise the HUD reads the game's own damage write (never both). Use the F7 test buttons to preview the marker with the current settings.
