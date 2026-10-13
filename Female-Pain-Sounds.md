# Female Pain Sounds

| Field | Value |
|---|---|
| Module | PlayerBody |
| Framework | Body |
| Status | Testing |
| F6 toggle | `[PlayerBody] FemalePainSounds` |
| F7 tools | - |
| Source | Apocaplayer 2.3.9 (FemalePain.cs) |
| Since | 0.1.0 |

## What it does
With the Female character, the player's hurt sounds (on foot and in a car) use a female voice instead of the game's male one.

## How to use
Automatic with `Character = Female`.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[PlayerBody] FemalePainSounds` | true | Female hurt voice for the Female character. |

## Notes
Needs `plugins\WildWasteland\PlayerBody\Sounds\Female\human_hurt.wav` and `human_hurt_2.wav` (16-bit PCM); missing files keep the game's sound and log a warning.
