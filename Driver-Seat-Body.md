# Driver Seat Body

| Field | Value |
|---|---|
| Module | PlayerBody |
| Framework | Vehicles |
| Status | Testing |
| F6 toggle | `[PlayerBody] ReplaceDriver` |
| F7 tools | Player body & animation → Car seat poses |
| Source | Apocaplayer 2.3.9 (CarSeat.cs, Body.cs, InventoryModel.cs) |
| Since | 0.1.0 |

## What it does
In every car the game's seated man is replaced by your character, posed from the game's own driving pose. You can aim and shoot guns and throw grenades / lances from the seat, turn the body off the seat to look back, and in first person with the body shown the view is drawn a little in front of the eye. The TAB screen picture shows your character too.

## How to use
Automatic when you sit in a car.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[PlayerBody] ReplaceDriver` | true | Your character in the driver's seat and on the TAB screen. |
| F7 | `[PlayerBody / Car seat] SeatDrop` | 0.05 | Body this much lower than the game's driver, m. |
| F7 | `[PlayerBody / Car seat] FirstPersonDrivingX/Y/Z` | 0 | First-person driving offset (added to -0.03, 0.02, 0.02), m. |
| F7 | `[PlayerBody / Car seat] CarCameraForward` | 0.12 | First-person view drawn this far in front of the eye with the body shown, m. |

## Notes
Passengers are not posed by this module. Turning it off shows the game's driver again at once.

From 0.1.36 RC33, [Steering Wheel Hands](Steering-Wheel-Hands) fits each wheel and adds mirrored SIDE/TOP hand, shoulder and elbow setup with a live numpad editor. Hands regrip during repeated turns and relax to the sides on return. Taking a tool hides the extra right first-person body arm while keeping the full third-person body. Entering a car centres the view forward once. These changes remain Testing.
