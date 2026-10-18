# NPC Senses

| Field | Value |
|---|---|
| Module | NPC |
| Framework | Detection |
| Status | Testing |
| F6 toggle | `[NPC] EnableNpcDetection` |
| F7 tools | NPC AI & navigation → Detection |
| Source | NPCAI 1.9.15 (Senses.cs, VanillaEvents.cs, WeaponRanges.cs) |
| Since | 0.1.0 |

## What it does
NPCs see with a field of view from the head, by daylight or in the dark (your flashlight makes you visible at full range, god mode hides you), and hear gunshots, explosions (grenades, blast lances, blast creatures, exploding raider cars), shouts, your engine and horn and items you throw. What they lose from sight or only hear becomes a "ghost": a remembered spot they walk to and search for 30 s before giving up. Humans guess where you went, hounds and other trackers follow your real position, a few NPCs come to check a gunshot (the nearest four plus everyone close), friends are told by shouts, and a search that finds nothing is called off for the friends too. Bailed-out raider crews keep what their crew knew. What NPCs know is saved with your game.

## How to use
Automatic. The game's own detection sensors are switched off while this is on and come back when it is off.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[NPC] EnableNpcDetection` | true | Senses on/off. |
| F6 | `[NPC / Detection] SightCone` | 100 | Field of view of humans and zombies, degrees. |
| F6 | `[NPC / Detection] SightRange` | 100 | Sight in daylight, m. |
| F6 | `[NPC / Detection] DarkSightRange` | 5 | Sight in full darkness, m. |
| F7 | `[NPC / Detection] SightConeInsects / Beasts / Brutes / Bosses / Burrowers` | 210 / 190 / 210 / 300 / 360 | Field of view per creature group (groups by prefab name parts: ConeInsects ...). |
| F7 | `[NPC / Senses] NightHours` | 20=100, 21=75, 22=35, 23=0, 4=35, 5=75, 6=100 | Light by game hour (% of daylight). |
| F7 | `[NPC / Senses] NoticeSeconds / NoticeFar` | 0.2 / 2 | Time in view before reacting, near / at the edge of sight. |
| F7 | `[NPC / Senses] LoseSeconds` | 1.5 | Out of view this long = lost: goes to the last seen spot. |
| F7 | `[NPC / Senses] Guesses / GuessRadius` | 3 / 8 | Pursuit guesses after losing you. |
| F7 | `[NPC / Senses] SearchSeconds / GhostTimeout` | 30 / 60 | Search time at a spot; give up a walk without news after this. |
| F7 | `[NPC / Senses] GunshotResponders / GunshotNearRange` | 4 / 25 | Who goes to check a gunshot. |
| F7 | `[NPC / Senses] ShotRange* / NpcShotRanges` | 80-150 m | How far shots are heard per weapon class / NPC type. |
| F7 | `[NPC / Senses] BlastRange / ExplosionRange / ThrowRange` | 150 / 150 / 10 | Explosions, exploding raider cars, thrown items. |
| F7 | `[NPC / Senses] Engine*` | 50-150 m by HP | Your engine and horn. |
| F7 | `[NPC / Senses] TauntMin / TauntMax / TauntRange` | 12 / 25 / 15 | Human combat shouts: only on sight; tell friends. |
| F7 | `[NPC / Senses] BailOutAware / BailOutAwareRange` | true / 150 | With Patrols: bailed-out crews keep their knowledge. |
| F7 | `[NPC / Senses] LookInterval` | 0.15 | How often each NPC looks, s. |

## Notes
Since 0.1.37 RC34, active dismounted foot travellers also investigate gunshots, engines, horns and shouts through the normal hearing and search paths. Hearing alone does not reveal a new shooter's live position. Range, storm, faction and gunshot responder limits still apply. This correction remains Testing; enable NPC VerboseLog to confirm `investigates Engine at ghost #...`, `investigates Gunshot at ghost #...` or `investigates Shout at ghost #...`.

Hits and gunshots come from the Guns module when its projectiles are on, otherwise from the game's own shots and hits (never both). Saved knowledge: `config\WildWasteland\NPC\Saves\<slot>.senses.txt` (NPC Overhaul's old files are still read).
