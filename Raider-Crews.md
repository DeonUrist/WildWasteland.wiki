# Raider Crews

| Field | Value |
|---|---|
| Module | Patrols |
| Framework | Crews |
| Status | Testing |
| F6 toggle | `[Patrols] Raiders overheat`, `[Patrols] Simple convoy bandits AI` |
| F7 tools | Patrols & vehicles → Driving AI tuning |
| Source | Apocapatrol 2.14.4 (Crew.cs, Passenger.cs, Pose.cs, Patrol.cs BailOut, CrewFactions.cs, SimpleBanditBridge.cs, SeatedLosGuard.cs) |
| Since | 0.1.0 |

## What it does
Every raider car has a live crew: the driver sits in the seat (vanilla health, AI muted while seated), a passenger, and turrets. When the driver dies a passenger climbs over and drives on, or gets out and fights on foot (`BailChance`); a dead driver's foot may stay on the gas (`StuckPedalChance`). When the driving AI gives up on a stuck car the crew bails (`StuckBailChance`). Bailed raiders are fresh, fully vanilla enemies (saved by the game). Crews belong to factions (Scrapyard / Coyotes, hostility from the game's FactionRelation). Raider engines do not overheat unless you want them to. Headlights come on at dusk.

## How to use
Automatic.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[Patrols] Raiders overheat` | false | Raider engines overheat like yours. |
| F6 | `[Patrols] Simple convoy bandits AI` | true | NPC module: no crew AI while seated; dismounted bandits fight persistently. |
| F7 | `[Patrols / Driving] StuckPedalChance / StuckPedalTakeoverSeconds` | 5 / 4 | Dead driver's stuck pedal. |
| F7 | `[Patrols / Driving] BailChance / StuckBailChance` | 25 / 100 | Who gets out. |

## Notes
Raises `Services.CrewBailedOut(car, pax, npc)` after every bail-out. A seated crew member's line-of-sight sensors without a target are short-circuited (Core LOS hook).
