# NPC Dogs

| Field | Value |
|---|---|
| Module | NPC |
| Framework | Animals |
| Status | Testing |
| F6 toggle | `[NPC] DogBite`, `[NPC] DogAnimations`, `[NPC] DogsLieDown`, `[NPC] DogJumpAttack` |
| F7 tools | NPC AI & navigation → Animals |
| Source | NPCAI 1.9.15 (DogBite.cs, DogAnimations.cs) |
| Since | 0.1.0 |

## What it does
Hounds, Grimhound and nightwalkers stop in reach, snap round to face you and bite (no more circling). With the dog animation bundle they play real clips: idle, walk, run, lying down and resting (10-25 s), getting up, close bites and dodgeable running bites (damage only at the contact frame), and optionally a jumping bite. Without the bundle a procedural lunge shows each bite.

## How to use
Automatic (needs `[NPC] EnableNpcDetection`). Put `npcai_dogs.bundle` (and optionally `npcai_wildhound.bundle`) in `BepInEx\plugins\WildWasteland\NPC\Models\`.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[NPC] DogBite` | true | Dog fighting on/off. |
| F6 | `[NPC] DogAnimations` | true | Retargeted clips (needs the bundle). |
| F6 | `[NPC] DogsLieDown` | true | Idle dogs alternate standing and lying. |
| F6 | `[NPC] DogJumpAttack` | false | Optional jumping bite. |
| F7 | `[NPC / Behaviour] DogIdlePoseMinSeconds / DogIdlePoseMaxSeconds` | 10 / 25 | Stand / lie time, s. |
| F7 | `[NPC / Behaviour] DogLieFrontLift` | 0 | Extra chest lift while lying, m. |
| F7 | `[NPC / Dogs] Prefabs` | Wild Hound,Yard Hound,Grimhound,Nightwalker,Alpha_Nightwalker | Who counts as a dog. |

## Notes
Bosses do not lie down. The bundle is loaded once per game session.
