# Equipment On Body

| Field | Value |
|---|---|
| Module | PlayerBody |
| Framework | Body |
| Status | Testing |
| F6 toggle | `[PlayerBody] EquipmentOnBody` |
| F7 tools | Player body & animation → Body & model |
| Source | Apocaplayer 2.3.9 (Equipment.cs, EquipmentInventory.cs, Props.cs) |
| Since | 0.1.0 |

## What it does
The gear you carry is shown on the body: the backpack, up to two long guns on the back (beside the backpack, or crossed without one), two sidearms on the thighs, two blades on the hips, binoculars and the flashlight (with a small glow when it is on). The item in your hands is not drawn twice.

## How to use
Automatic. Reads the vanilla weapon slots, or Apocapocket / Apocainventory's extra slots when one of those mods is installed.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[PlayerBody] EquipmentOnBody` | true | Show the carried equipment on the body. |

## Notes
The slot reading is compiled once per session (no reflection per frame); long-gun placement is cached per weapon.
