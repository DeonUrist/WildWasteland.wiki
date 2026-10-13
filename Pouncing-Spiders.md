# Pouncing Spiders

| Field | Value |
|---|---|
| Module | NPC |
| Framework | Animals |
| Status | Testing |
| F6 toggle | `[NPC] Pounce` |
| F7 tools | NPC AI & navigation → Animals |
| Source | NPCAI 1.9.15 (Pounce.cs) |
| Since | 0.1.0 |

## What it does
Small spiders chasing you over open ground zigzag in from 8-11 m, leap at you from 5-6 m (aimed where you will be, body reared back), bite with their own damage, drop off and run away before trying again. A spider killed in the air tumbles on.

## How to use
Automatic (needs detection and pathfinding on).

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[NPC] Pounce` | true | On/off. |
| F7 | `[NPC / Pounce] Prefabs` | Spider_Small | Who pounces. |
| F7 | `[NPC / Pounce] ZigzagFromMin / ZigzagFromMax` | 8 / 11 | Zigzag start distance, m. |
| F7 | `[NPC / Pounce] LeapFromMin / LeapFromMax / LeapSpeed` | 5 / 6 / 10 | Leap distance and speed. |
| F7 | `[NPC / Pounce] ZigzagAngle / ZigzagSeconds / ZigzagSpeed` | 35 / 0.35 / 1.3 | Zigzag shape. |
| F7 | `[NPC / Pounce] RunOffMin / RunOffMax / CooldownMin / CooldownMax` | 1.5 / 2.5 / 4 / 7 | After a bite, s. |
| F7 | `[NPC / Pounce] Pitch` | 70 | Rear-back angle in the air, degrees. |
