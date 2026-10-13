# Patrols Save Data

| Field | Value |
|---|---|
| Module | Patrols |
| Framework | Persistence |
| Status | Testing |
| F6 toggle | - |
| F7 tools | - |
| Source | Apocapatrol 2.14.4 (Persistence.cs) |
| Since | 0.1.0 |

## What it does
Raider cars, their crews (who sits where, health, phase), factions, explode rolls, suspension, merchants' stock, the spawn clock and the whole world traffic state are saved with the game and restored after a load (cars matched by name, prefab and position; crews re-seated).

## How to use
Automatic.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| - | `(none)` | - | - |

## Notes
Format unchanged from Apocapatrol (schema 14, magic "APOC"): base64 inside the game's save under the ES3 key `Apocapatrol.Patrol` (written ~1 s after the save) and a sidecar `config\WildWasteland\Patrols\Saves\<SaveGameN.es3>.bin` (+ .bak). Loads prefer the copy inside the save; the sidecar fallback also reads the old `config\Apocapatrol\Saves\`. The save watcher is Core's SaveBus. Saves with motorcycles or War Rigs need this module (ES3 prefab ids).
