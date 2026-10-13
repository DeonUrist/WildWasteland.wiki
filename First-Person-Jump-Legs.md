# First Person Jump Legs

| Field | Value |
|---|---|
| Module | PlayerBody |
| Framework | Camera |
| Status | Testing |
| F6 toggle | `[PlayerBody] FirstPersonJumpLegs` |
| F7 tools | Player body & animation → First person |
| Source | Apocaplayer 2.3.9 (FirstPersonJump.cs) |
| Since | 0.1.0 |

## What it does
With the body shown in first person, the jump animation lifted the thighs so far that a knee came into view. The forward thigh lift is limited so the knees stay below the hips, looking down still shows the legs.

## How to use
Automatic with `BodyFirstPerson` on.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[PlayerBody] FirstPersonJumpLegs` | true | Limit the thigh lift while jumping in first person. |
| F7 | `[PlayerBody / First person] FirstPersonJumpKneeCorrection` | 1 | Strength 0..1. |
