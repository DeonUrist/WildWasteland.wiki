# Pick Assist

| Field | Value |
|---|---|
| Module | PlayerBody |
| Framework | Body |
| Status | Testing |
| F6 toggle | `[PlayerBody] PickAssist` |
| F7 tools | Player body & animation → Camera |
| Source | Apocaplayer 2.3.9 (PickAssist.cs) |
| Since | 0.1.0 |

## What it does
In third person you aim with the picture from behind your shoulder, but the game picks along the eye ray from your head. When that ray finds nothing usable, an item, part or switch close to the crosshair on screen is picked anyway (if the camera can see it). In a car in third person, dashboard parts never capture clicks (the door trigger still works), and in first person with the body shown the pick is cast from the drawn eye.

## How to use
Automatic in third person.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[PlayerBody] PickAssist` | true | Screen-space pick assist on foot in third person. |
| F7 | `[PlayerBody / Camera] PickAssistRadius` | 0.06 | How close to the cursor (share of the screen height) a target must be. |

## Notes
The dashboard blocking in cars and the first-person driving re-cast are part of third person / BodyFirstPerson and stay on when PickAssist is off.
