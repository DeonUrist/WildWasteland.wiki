# Spider Nests And Webs

| Field | Value |
|---|---|
| Module | NPC |
| Framework | Hazards |
| Status | Testing |
| F6 toggle | `[NPC] SpiderNests` |
| F7 tools | NPC AI & navigation → Hazards (nests, webs, storms) |
| Source | NPCAI 1.9.15 (Nests.cs, Webs.cs) |
| Since | 0.1.0 |

## What it does
Caves, wrecks, camps and buildings with spiders become nests: procedural orb webs across openings, sheet webs on the ground, big spiders sitting in the webs head down. Touch any web and the whole nest comes at you, faster for a while. Webs are lit by daylight, sky and your flashlight. The layout of each nest is remembered, so it looks the same on every visit.

## How to use
Automatic (needs `[NPC] EnableNpcDetection`). Test webs: `[Keys] NPC test web` (Shift + key removes them) or the buttons on the F7 Hazards page.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[NPC] SpiderNests` | true | On/off (off removes every nest web). |
| F6 | `[Keys] NPC test web` | None | Test web where you look. |
| F7 | `[NPC / Nests] Prefabs / Sitters` | Spider_Small,Spider_Big / Spider_Big | Who makes a nest / sits in webs. |
| F7 | `[NPC / Nests] BuildRange / FreeRange / PlaceRadius / MaxRadius` | 520 / 750 / 80 / 35 | Distances, m. |
| F7 | `[NPC / Nests] MinHangingWebs / MaxHangingWebs / MinGroundWebs / MaxGroundWebs` | 3 / 7 / 4 / 7 | Webs per nest. |
| F7 | `[NPC / Nests] SpotsTried / FrameBudgetMs` | 70 / 1 | Build effort per nest / per frame. |
| F7 | `[NPC / Nests] AlarmSpeed / AlarmSeconds / AlarmCooldown / SitterReach` | 1.5 / 20 / 5 / 1 | The alarm. |
| F7 | `[NPC / Webs] TestMax / TestLifetime` | 24 / 900 | Test webs. |

## Notes
Webs are never saved; they are rebuilt from `config\WildWasteland\NPC\nest-layouts.txt`.
