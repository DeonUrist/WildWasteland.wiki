# Gunmen Animations

| Field | Value |
|---|---|
| Module | NPC |
| Framework | Brain |
| Status | Testing |
| F6 toggle | `[NPC] EnableNpcPathfinding` |
| F7 tools | NPC AI & navigation → Brain & combat (`[NPC / Brain] ApocaplayerClips`) |
| Source | NPCAI 1.9.15 (ApBody.cs, Brain.cs) |
| Since | 0.1.0 |

## What it does
Human gunmen are animated with the player's own clip set: 8-way walk / run / sprint, crouch, aim and fire, reloads (whole clip or one round at a time), pump / bolt after a burst, turns in place, jumps for hops, the gun in the right hand at the player's poses, strafing round small detours while facing you. Kneeling shrinks the hitbox.

## How to use
Automatic when the Player body module runs (it provides the animation framework). Without it the game's own clips are used.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F7 | `[NPC / Brain] ApocaplayerClips` | true | Use the player animation framework for gunmen (false = game clips; quick A/B). |
| F7 | `[NPC / Brain] StrafeAngle` | 50 | Strafe instead of turning for detours within this angle. |
| F7 | `[NPC / Brain] AimPose` | true | Gun stays up between bursts (game clips). |

## Notes
Only one owner per body: a character another feature already animates is left alone.
