# Binocular Exploration

| Field | Value |
|---|---|
| Module | CleanHUD |
| Framework | Map |
| Status | Testing |
| F6 toggle | - |
| F7 tools | Game → HUD → Fog of war / World traffic markers |
| Source | Wild Wasteland 0.1.26, issues 136/137 |
| Since | 0.1.26 |

## What it does

Binoculars remember 1–2x additional wheel magnification and hide the HP, weapon and slot panels. They extend fog reveal to twice normal range and identify unobstructed locations and patrol/traveler groups. A colored name appears below the binocular view for the subject nearest its center. Location names are capitalized without numeric IDs, such as Camp or Cave. The caption uses the screen canvas above the oversized native mask.

The scoped sniper extends only the fog cone to 1.5x normal range. It never identifies targets or shows name captions. With default settings, normal/scoped/binocular exploration reaches about 1/1.5/2 km, with the existing soft fog edge. Direction, magnification and optic changes update the cone while stationary.

## How to use

Raise binoculars with the game's rebound control, scroll to adjust magnification, and observe a physical group or POI. Locations retain saved discoveries; traffic retains identification for its current group lifetime, including virtual travel. Ambiguous traffic then shows its real map name/color. Fog and Off settings still apply. Observation also works when compass markers are off. Lowering binoculars hides the caption; reopening restores the remembered magnification.

## Settings

| Where | Setting | Default | Meaning |
|---|---|---|---|
| settings.cfg | `[CleanHUD / Map] BinocularZoom` | 1 | Remembered extra magnification, 1–2x. |
| settings.cfg | `[CleanHUD / Map] FogRevealRadius` | 500 | Base range; normal exploration reveals twice this value. |
| Game → HUD | World traffic markers | Ambiguous | Off / Ambiguous / On, independent of location markers/routes. |

## Verification

Check visible captions, remembered zoom, POI icons and map traffic names/colors; a scope must reveal fog without names or identification. Verbose logs include `Optic caption:` and `Binocular group identified:`. Gameplay verification remains with Denis.
