# Patrol Editor

| Field | Value |
|---|---|
| Module | Patrols |
| Framework | Editor |
| Status | Testing |
| F6 toggle | - |
| F7 tools | Patrols & vehicles → Patrol editor |
| Source | Apocapatrol 2.14.4 (TemplateMenu.cs, TemplateMenu.Ledger.cs, EditorStore.cs, EditorData.cs, PickupCatalog.cs, ShellRecycle.cs) |
| Since | 0.1.0 |

## What it does
The ledger editor with tabs PATROLS, CONVOYS, MERCHANTS and LOOT: groups (name, minimum km, minimum bosses, chance, faction, roster, allowed cargo, uniform cargo, merchant types), the car and truck templates (driver, passenger, 3 + 4 turrets standing or crouched, loot / cargo, explode chance; favourite star, recycle bin), loot profiles with absolute item chances, cargo chance and bed texture, and RESET (backs up the shipped templates). It pauses the game.

## How to use
F7 → Patrols & vehicles → Patrol editor → Open (or the `[Keys] Patrol editor` hotkey). With AllowDebugSpawns: Spawn template, S per group and SPAWN (the last two need world traffic).

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[Keys] Patrol editor` | None | Old `ApocaPatrol Config Key` (F3 migrated). |
| F7 | `[Patrols / Debug] AllowDebugSpawns` | false | Spawn controls in the editor. |

## Notes
Saves `Patrols\PatrolsAndLoot.json` and the template files. Shares the one editor session with F7 (only one editor at a time).
