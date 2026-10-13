# NPC Aim And Reloads

| Field | Value |
|---|---|
| Module | NPC |
| Framework | Brain |
| Status | Testing |
| F6 toggle | `[NPC] NpcAim` |
| F7 tools | NPC AI & navigation → Brain & combat |
| Source | NPCAI 1.9.15 (Aim.cs, ReloadSounds.cs, VanillaEvents.cs) |
| Since | 0.1.0 |

## What it does
Gunmen pace their bursts: they hold fire beyond their gun's reach and keep closing in, take longer to aim at a distance, fire only once they face you, and never fire at a remembered spot. Magazines: after a magazine they reload (standing or in cover) with the player's own reload sounds; revolvers, shotguns and bolt guns load one round at a time. Without the Guns module's projectiles the vanilla burst ray reaches the gun's effective range.

## How to use
Automatic.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[NPC] NpcAim` | true | On/off. |
| F7 | `[NPC / NpcAim] AimTimeScale` | 50 | % of the game's pause between bursts. |
| F7 | `[NPC / NpcAim] FacingTolerance` | 8 | Fire only within this many degrees of facing. |
| F7 | `[NPC / NpcAim] EngagePercent` | 85 | Open fire within this % of the gun's reach. |
| F7 | `[NPC / NpcAim] Magazines / MagazineTable` | true / per weapon | Magazine sizes; unlisted guns never reload. |
| F7 | `[NPC / NpcAim] ReloadSeconds / SingleShotReload / RoundSeconds` | 2.5 / 1 / 0.6 | Reload timing. |
| F7 | `[NPC / NpcAim] ReloadVolume / ReloadSoundRange` | 1 / 35 | Reload sounds. |

## Notes
Weapon kinds and ranges come from the Guns module when it runs (fallback table otherwise). The Guns module also uses `Services.Npc.SpreadFactor` for aim jitter.
