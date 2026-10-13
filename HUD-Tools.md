# HUD Tools

| Field | Value |
|---|---|
| Module | HUD |
| Framework | - |
| Status | Testing |
| F6 toggle | - |
| F7 tools | Weapons & HUD → HUD |
| Source | new in Wild Wasteland (settings were hidden in Gunplay HUD 1.2.2) |
| Since | 0.1.0 |

## What it does
The F7 page of the Combat HUD: shows whether the game's crosshair UI was found, whether the crosshair textures and the headshot sound are loaded, and where hits come from (Guns module, vanilla hits, or none). Two buttons fake a hit or a headshot in front of the camera so the marker, numbers and sound can be checked with the current settings. Below are all technical HUD settings.

## How to use
Press F7, open **Weapons & HUD → HUD**. TEST HIT / TEST HEADSHOT close the window and show the feedback in the game (the module must be running; the headshot sound needs the game unpaused).

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F7 | `[HUD / Hit feedback] *` | see [Damage Numbers](Damage-Numbers), [Hit Marker](Hit-Marker) | Sizes, lifetimes, merge window. |
| F7 | `[HUD / Crosshair] *` | see [Crosshair Styles](Crosshair-Styles) | Dot size, UI search interval. |
| F7 | `[HUD / Headshot sound] *` | see [Headshot Sound](Headshot-Sound) | Gain, minimum interval. |

## Notes
The tool settings live in `BepInEx\config\WildWasteland\tools.cfg` and are not shown in Apocasetter.
