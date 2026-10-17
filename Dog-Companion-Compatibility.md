# Dog Companion Compatibility

| Field | Value |
|---|---|
| Module | NPC |
| Framework | Animals |
| Status | Testing |
| F6 toggle | `[NPC] DogCompanionCompat` |
| F7 tools | NPC AI & navigation → Animals |
| Source | NPCAI 1.9.15 (DogCompanionCompat.cs, DogCompanionSeating.cs) |
| Since | 0.1.0 |

## What it does
With FlyingKlick's Dog Companion installed, your dog uses the same dog animations as the wild hounds: locomotion, close and running bites (damage at contact), sitting in vehicles at the right seat height, sneaking when you crouch; enemies the NPC module manages are not pulled away by the companion's distraction logic.

## How to use
Automatic when Dog Companion is installed and the dog bundle (with its sit clips) is present. Switch it off live in F6 to give the dog back to Dog Companion.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[NPC] DogCompanionCompat` | true | On/off (live). |

## Notes
If Dog Companion changes its internals, the bridge turns itself off with a warning and Dog Companion keeps its own behaviour.

RC29 (0.1.32, Testing): while WW owns the companion's custom animation, its skinned-mesh bounds update for the displayed pose in every camera mode. A head, leg or tail should remain visible when the rest of the dog is offscreen. Original renderer flags and bounds are restored during save/load and when the bridge releases the dog. This correction works independently of Performance mode and requires the existing dog animation bridge. Test standing, moving and seated poses, first/third person, and save/load; visual verification remains pending. The NPC Dogs Log switch adds `companion mesh bounds updating` when this correction activates.
