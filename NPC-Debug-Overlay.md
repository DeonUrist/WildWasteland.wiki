# NPC Debug Overlay

| Field | Value |
|---|---|
| Module | NPC |
| Framework | Debug |
| Status | Testing |
| F6 toggle | - |
| F7 tools | NPC AI & navigation → AI overview / Debug (`[NPC / Debug] ShowNavigation`) |
| Source | NPCAI 1.9.15 (DebugOverlay.cs, Senses/Idle/Nav DrawDebug) |
| Since | 0.1.0 |

## What it does
Draws in the world: ghosts (coloured by what made them, with holders and age), each NPC's state (COMBAT, HIDING, -> ghost, flanks, SEARCH), idle homes, patrol and search points, structure names with their bake state, and the last map waypoint of moving NPCs.

## How to use
Tick the toggle on the F7 AI overview or Debug page.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F7 | `[NPC / Debug] ShowNavigation` | false | The overlay. |
| F7 | `[NPC / Debug] NavDump` | false | BMP map pictures in config\WildWasteland\NPC\NavDump. |
| F7 | `[NPC / Debug] VerboseLog` | false | Detailed NPC log lines. |

## Notes
The overlay costs nothing while it is off (its draw job is disabled).
