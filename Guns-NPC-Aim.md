# Guns NPC Aim

| Field | Value |
|---|---|
| Module | Guns |
| Framework | Tracers |
| Status | Testing |
| F6 toggle | `[Guns] NpcAim` |
| F7 tools | Weapons & HUD → NPC aim |
| Source | Gunplay 1.3.0 (Tracers.cs: BeforeRayHit lead, TrackPlayer, PlayerHit capsule) |
| Since | 0.1.0 |

## What it does
NPC gunmen aim at the centre of your body instead of your head (the game's aim jitter used to send many shots over your head) and lead a moving target: they aim where you will be when the bullet arrives. Each NPC rolls a personal skill, and their estimate of your speed has a random error, so changing direction still beats them. The aim spread grows with distance (taken from the NPC module when it runs, otherwise +10 % per 5 m beyond 5 m).

## How to use
Automatic.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[Guns] NpcAim` | true | Off = the game's own aim point and no lead. |
| F7 | `[Guns / NPC aim] NpcAimAtBody` | true | Aim at the body centre. |
| F7 | `[Guns / NPC aim] LeadTargets` | true | Lead moving targets. |
| F7 | `[Guns / NPC aim] LeadAccuracy` | 0.75 | Share of the ideal lead (each NPC: half of this to all of it). |
| F7 | `[Guns / NPC aim] LeadError` | 30 | +/- % error on your speed, per shot. |
| F7 | `[Guns / NPC aim] MaxLeadTime` | 1.5 | Longest flight time led for, s. |

## Notes
Needs `[Guns] Projectiles`. Your speed is sampled every frame (smoothed over 0.1 s) only while lead is on.
