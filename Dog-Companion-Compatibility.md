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
