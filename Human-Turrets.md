# Human Turrets

| Field | Value |
|---|---|
| Module | Patrols |
| Framework | Crews |
| Status | Testing |
| F6 toggle | `[Patrols] Human turrets` |
| F7 tools | Seat & turret poses → Turret spot editor, Turret rider pose; Patrols & vehicles → Combat tuning |
| Source | Apocapatrol 2.14.4 (Rider.cs, RiderAnchorGuard.cs, PlayerAnims.cs, Pose.cs) |
| Since | 0.1.0 |

## What it does
Up to 3 roof and 4 trailer turrets per template. A Warboy crouches on the roof and throws blast lances; when you drive close he may scream "Witness me!" and leap at your car (a wounded one always does) and blow up. A gunner shoots all around with its own gun. Riders sit or stand, jump off to fight on foot, and are animated by the player animation framework when the PlayerBody module runs.

## How to use
Automatic. Place turret spots with the Turret spot editor.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[Patrols] Human turrets` | true | Off = they just ride along. |
| F6 | `[Patrols / Combat] WitnessMeChance` | 10 | % chance an unhurt Warboy leaps. |
| F7 | `[Patrols / Combat tuning] RiderRange, RiderMaxThrowAngle, RiderJumpRange, RiderIntervalMin/Max, RiderLeapReachPercent, RiderBailRange, RiderLeapSpeed, RiderBlastDamage, RiderBlastRadius, RiderLanceSpeed` | 35, 20, 15, 5/9, 80, 6, 11, 60, 7, 30 | Lances and the leap. |
| F7 | `[Patrols / Turret pose] TurretThigh, TurretKnee, TurretHipHeight, RiderLanceOffset, RiderLanceRotation` | 80, 130, 0.4, 0,0,0, 0,0,0 | Crouch and lance prop. |

## Notes
Sound: `Patrols\Sounds\witness-me.wav` (silent leap when missing).

Gungirl and Shoota are explicit gunner choices. With the NPC module running, eligible Flexa/Sprokka gunners also use the female population chance. Their appearance survives jumping off and female death replacements. Configure population in WW Settings > Debug > NPC AI & navigation > NPC population; see [[Women-Of-Wasteland]].
