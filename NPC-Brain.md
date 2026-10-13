# NPC Brain

| Field | Value |
|---|---|
| Module | NPC |
| Framework | Brain |
| Status | Testing |
| F6 toggle | `[NPC] EnableNpcPathfinding` |
| F7 tools | NPC AI & navigation → Brain & combat |
| Source | NPCAI 1.9.15 (Brain.cs) |
| Since | 0.1.0 |

## What it does
Instead of the game's random-walk chase, NPCs turn at a limited rate, steer with feelers around obstacles (side commitment, wall following, corner scouting, hops over lips), make way for friends, back off when stuck, and use the structure maps. Gunmen stop where they can shoot, hold with the gun up, kneel sometimes, advance now and then, sidestep when hit and run to cover below half health. Far NPCs (beyond MaxDistance from their target) move the game's way.

## How to use
Automatic.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F7 | `[NPC / Brain] ReactionTime` | 100 | % of every wait of the brain (50 = twice as quick). |
| F7 | `[NPC / Brain] TurnRate` | 210 | Body turn speed, degrees/s. |
| F7 | `[NPC / Brain] CrouchChance` | 50 | % a gunman kneels at a shooting position. |
| F7 | `[NPC / Brain] FeelerLength / MeleeFeelerLength / FeelerAngle / FeelerCount` | 3.5 / 2.5 / 60 / 7 | Obstacle feelers. |
| F7 | `[NPC / Brain] AdvanceChance / AdvanceMin / AdvanceMax` | 10 / 2 / 4 | Rush rolls while holding. |
| F7 | `[NPC / Brain] CoverBelow / CoverRange / CoverMin / CoverMax` | 50 / 25 / 20 / 40 | Cover when hurt. |
| F7 | `[NPC / Brain] MaxDistance` | 150 | Beyond this from the target: vanilla movement, m. |
| F6 | `[NPC / Pathfinding] ScaleWithActors` | false | Think less often with many engaged NPCs. |
| F7 | `[NPC / Movement] FullSpeedAngle / SlowestAngle / SlowestSpeed` | 30 / 120 / 0.1 | Slow down while turning. |
| F7 | `[NPC / Movement] BlockedRatio / BlockedSeconds / BlockedMemory` | 0.33 / 0.5 / 1.5 | Blocked detection. |

## Notes
Only one brain per body: do not run ApocalypterAI at the same time. Switching the module off hands every NPC back to the game at once.
