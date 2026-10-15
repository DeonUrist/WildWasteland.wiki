# Simple Convoy Bandits

| Field | Value |
|---|---|
| Module | NPC |
| Framework | Brain |
| Status | Testing |
| F6 toggle | - |
| F7 tools | NPC AI & navigation → Brain & combat |
| Source | NPCAI 1.9.15 (SimpleBandits.cs, Api.cs) |
| Since | 0.1.0 |

## What it does
Convoy raiders the Patrols module marks get cheap senses and a simple brain. From 0.1.23 RC20 they chase through baked navigation/feelers, think at the brain interval within its existing cap and target the player only after awareness or fought-memory. Calm crew stop leftover running and can follow travel orders back to their car or as foot travelers. The firing hold rule remains unchanged. Crew fought-memory defaults to 90 s; camp NPCs retain their ordinary sight-loss/search behavior. [Crew changes and tests](https://github.com/DeonUrist/WildWasteland/blob/v0.1.23/notes/feature-crew-foot-patrols.md).

## How to use
Automatic, through `Services.Npc.SetSimpleConvoyBandit*` (Patrols).

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| - | (none) | - | Driven by the Patrols module; its convoy settings decide who is marked. |
