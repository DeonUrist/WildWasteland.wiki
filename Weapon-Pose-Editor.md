# Weapon Pose Editor

| Field | Value |
|---|---|
| Module | PlayerBody |
| Framework | Animation |
| Status | Testing |
| F6 toggle | - |
| F7 tools | Player body & animation → Weapon pose editor (`[PlayerBody / Editors] WeaponAdjustment`) |
| Source | Apocaplayer 2.3.9 (GunPose.cs, AimLift.cs, Loco.cs, Body.cs) |
| Since | 0.1.0 |

## What it does
A live numpad editor for where each weapon sits in your character's right hand, per animation clip, and for the aim lift (hands raised and head tilted onto the stock) of the aim / fire clips. Edits are saved to `config\WildWasteland\PlayerBody\weapon-poses.txt` and `aim-lift.txt` and also used by NPC gunmen through the animation framework.

## How to use
1. F7 → Player body & animation → Weapon pose editor → turn it on. 2. Close the window, switch to third person, draw a weapon: the editor line shows at the bottom. 3. Numpad 8/2, 6/4, 7/1 move (or rotate after numpad 5); 9/3 pick a clip to preview; - delete, / copy, * paste. While aiming: Page Up/Down lift, Home/End head, Insert/Delete forward. 4. The F7 page shows the current weapon, clip and numbers and has buttons for the same actions plus SAVE and RESET (reload the files).

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F7 | `[PlayerBody / Editors] WeaponAdjustment` | false | Editor on. Its keys (numpad, Page Up/Down, Home/End, Insert/Delete) do nothing while off. |

## Notes
Every save also writes `BuiltinPoses.generated.cs` (the whole table as C#) to hard-code the poses in a later release.
