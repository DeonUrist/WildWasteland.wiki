# Boss Health

| Field | Value |
|---|---|
| Module | Guns |
| Framework | Bosses |
| Status | Testing |
| F6 toggle | `[Guns] BossHealth` |
| F7 tools | Weapons & HUD → Bosses & orbs |
| Source | Gunplay 1.3.0 (Bosses.cs) |
| Since | 0.1.0 |

## What it does
Sets the health of the human bosses (Duke Ironjaw 1500, Buzzgut 600) to `AdjustHumanBossHP` % of the game's own. It is a cap, not a multiplier, so saving and reloading never stacks it. Above 100 % only an unhurt boss is raised, once.

## How to use
Automatic. The F7 page lists the bosses being tracked with their health and cap.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[Guns] BossHealth` | true | Off = the game's own boss health. |
| F6 | `[Guns / Bosses] AdjustHumanBossHP` | 40 | % of the game's health (5-300). |

## Notes
Bosses are picked up when the game spawns them and by a scene scan a few seconds after loading (then every 60 s as a safety net). Independent of `[Guns] Projectiles`.
