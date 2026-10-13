# Ram Damage

| Field | Value |
|---|---|
| Module | Patrols |
| Framework | Crews |
| Status | Testing |
| F6 toggle | `[Patrols] Ram damage`, `[Patrols] Ram damage in car` |
| F7 tools | Patrols & vehicles → Combat tuning |
| Source | Apocapatrol 2.14.4 (Ram.cs) |
| Since | 0.1.0 |

## What it does
An AI car that hits you hurts you (the game's own bumper damage only works on creatures): full damage at `RamFullSpeedKmh` relative speed, half at half speed, nothing below; per-body damage (Junker 50, trucks 70 ...). A damaging hit also shoves you.

## How to use
Automatic.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[Patrols] Ram damage` | true | On foot. |
| F6 | `[Patrols] Ram damage in car` | false | Also while you sit in your car. |
| F7 | `[Patrols / Combat tuning] RamDamageMultiplier, RamDamageByBody, RamFullSpeedKmh, RamPushStrength, RamInCarFactor` | 1, Junker=50 Rust*=70 Scrapwagon=70 PigPen=50, 30, 1, 1 | Damage model. |
