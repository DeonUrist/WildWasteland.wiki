# Damage Numbers

| Field | Value |
|---|---|
| Module | HUD |
| Framework | HitFeedback |
| Status | Testing |
| F6 toggle | `[HUD] FloatingDamage` |
| F7 tools | Weapons & HUD → HUD (TEST HIT / TEST HEADSHOT) |
| Source | Gunplay HUD 1.2.2 (Hud.cs, VanillaHits.cs) |
| Since | 0.1.0 |

## What it does
Shows the damage your hits do, either as numbers floating up from the hit point or as a short list in the top-right corner with the target's name. White = damage, red with "!" = headshot, light blue "x%" = condition taken off a vehicle part. Shotgun pellets that hit the same target in the same moment add up to one number.

## How to use
Set `[HUD] FloatingDamage`: 0 = off, 1 = list top right, 2 = floating numbers. Needs `[HUD] HitFeedback` on.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[HUD] FloatingDamage` | 2 | 0 nothing, 1 list top right, 2 floating numbers. |
| F6 | `[HUD] HitFeedback` | true | Master switch for marker, numbers and headshot sound. |
| F7 | `[HUD / Hit feedback] DamageFontSize` | 14 | List font size, px (floating numbers +4). |
| F7 | `[HUD / Hit feedback] NumberSeconds` | 1.2 | Lifetime of a floating number, s. |
| F7 | `[HUD / Hit feedback] ListSeconds` | 4 | Lifetime of a list line, s. |
| F7 | `[HUD / Hit feedback] ListLines` | 8 | Maximum list lines. |
| F7 | `[HUD / Hit feedback] MergeSeconds` | 0.05 | Same-target merge window, s. |

## Notes
Without the Guns module (or with its projectiles off) the damage is measured from the target's Health/Condition after the game applied it, falling back to the weapon's nominal damage when the game applies it a frame later. Numbers stay on their hit point across floating-origin shifts.
