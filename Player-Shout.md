# Player Shout

| Field | Value |
|---|---|
| Module | NPC |
| Framework | Detection |
| Status | Testing |
| F6 toggle | `[Keys] NPC shout` (+ `NPC shout modifier`) |
| F7 tools | NPC AI & navigation → Detection |
| Source | NPCAI 1.9.15 (Senses.cs) |
| Since | 0.1.0 |

## What it does
Alt+Q: you yell like a raider (a Flexa voice) and every NPC hostile to you within 25 m comes to check where you are. While the modifier is held, the game's own buttons on Q (kick, ShiftDown) do nothing.

## How to use
Hold the modifier (either Alt when it is an Alt key) and press the shout key. Alt+Q also signals a merchant to stop (Patrols): one press does both, on purpose.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[Keys] NPC shout` | Q | None = off. |
| F6 | `[Keys] NPC shout modifier` | LeftAlt | None = the key alone. |
| F7 | `[NPC / Senses] PlayerShoutRange` | 25 | How far the shout carries, m. |
| F7 | `[NPC / Senses] ShoutCooldown` | 1.5 | Shortest time between two shouts, s. |
| F7 | `[NPC / Senses] ShoutVolume` | 1 | Volume. |
| F7 | `[NPC / Senses] ShoutBlocksButtons` | Kick,ShiftDown | Game buttons ignored while the modifier is held. |

## Notes
Needs `[NPC] EnableNpcDetection`. No shout while the game is paused or the Apocasetter window is open.
