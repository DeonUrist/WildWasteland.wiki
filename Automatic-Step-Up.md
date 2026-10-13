# Automatic Step Up

| Field | Value |
|---|---|
| Module | PlayerBody |
| Framework | Climbing |
| Status | Testing |
| F6 toggle | `[PlayerBody / Climbing] AutomaticStepUp` |
| F7 tools | Player body & animation → Climbing |
| Source | Apocaplayer 2.3.9 (AutoStepUp.cs) |
| Since | 0.1.0 |

## What it does
Walking into a low solid obstacle (curb, step, crate edge) up to 35 cm high steps you onto it instead of stopping you, if the top is walkable and the whole body fits. Off while jumping, prone or driving.

## How to use
Automatic while moving on foot.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[PlayerBody / Climbing] AutomaticStepUp` | true | Step onto obstacles up to 35 cm. |

## Notes
The F7 Climbing page shows the last step-up rejection code (1 no landing, 2 height, 3-5 blocked).
