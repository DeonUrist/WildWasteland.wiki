# Headshot Sound

| Field | Value |
|---|---|
| Module | HUD |
| Framework | HitFeedback |
| Status | Testing |
| F6 toggle | `[HUD] HeadshotSound` |
| F7 tools | Weapons & HUD → HUD (TEST HEADSHOT) |
| Source | Gunplay HUD 1.2.2 (HeadshotAudio.cs, HeadshotSoundGate.cs) |
| Since | 0.1.0 |

## What it does
Plays a short sound when you hit a creature in the head. Near-simultaneous headshots (a shotgun blast) play one sound; at most two sounds overlap and a playing sound is never cut off. Silent while the game is paused. Works even with the hit marker and damage numbers off.

## How to use
Automatic. Needs `[HUD] HitFeedback` and `[HUD] HeadshotSound` on and the file `BepInEx\plugins\WildWasteland\HUD\Sounds\headshot.mp3`.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[HUD] HeadshotSound` | true | Play the sound. |
| F6 | `[HUD] HeadshotVolume` | 100 | Volume, %. |
| F7 | `[HUD / Headshot sound] Gain` | 1.3 | Loudness boost applied once when the MP3 is decoded (takes effect after the module is turned off and on). |
| F7 | `[HUD / Headshot sound] MinInterval` | 0.075 | Headshots closer together than this play one sound, s. |

## Notes
The MP3 is decoded once in the background on the first frame after start. If `HUD\Sounds\headshot.mp3` is missing, the old `plugins\GunplayHUD\Sounds\headshot.mp3` is used when present; otherwise a warning is logged and the visual feedback keeps working. The F7 HUD page shows whether the sound is loaded.
