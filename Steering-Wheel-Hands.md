# Steering Wheel Hands

| Field | Value |
|---|---|
| Module | PlayerBody |
| Framework | Vehicles |
| Status | Testing |
| F6 toggle | First Person Arms; Full Body; ReplaceDriver |
| F7 tools | Developer → Player body & animation → Steering-wheel hands |
| Source | Wild Wasteland WheelArms.cs and WheelGripEditor.cs |
| Since | 0.1.36 RC33 |

Hands fit the steering wheel's measured size and follow its actual rotation. Repeated hand-over-hand pulls cover multiple revolutions with deliberate regrips. Releasing steering eases the hands back to the sides and keeps them there while the wheel straightens. Ten calibrated wheel profiles are built in; existing local files override those defaults.

Each wheel has SIDE and TOP hand, shoulder, elbow and wrist adjustments. Its right-hand setup is mirrored onto the left, including the turning sequence; editing either side updates the pair. Arm lengths remain fixed, with a small minimum elbow bend. The reported left-turn onset jerk requires Denis's retest; no in-game acceptance is claimed.

## Live setup

Enable Debug and Developer mode, sit in the vehicle, then start the editor with the existing button under Developer → Player body & animation → Steering-wheel hands. From RC35, Numpad decimal only stops an active editor; it cannot open one.

| Numpad key | Action |
|---|---|
| 0 | Cycle left/right hand, shoulder and elbow |
| 5 | Switch hand movement/rotation |
| 9 | Select SIDE/TOP pose |
| 3 | Switch preview/live |
| 8 / 2 | Up/down or pitch |
| 6 / 4 | Right/left or yaw |
| 7 / 1 | Toward/away or roll |
| Shift | Fine adjustment |
| Enter | Save |
| / and * | Copy/paste the complete setup to another wheel |

Edits save on key release and when leaving the editor. Files live under `BepInEx/config/WildWasteland/PlayerBody/WheelGrips/`, keyed by wheel model prefab ID. RESET restores that model's embedded default. Profiles are per wheel model, rather than per car instance; copy/paste retains the destination identity and measured geometry.

Taking a tool keeps the left wheel hand available and hides the extra right first-person body arm. The third-person body stays complete. Entering a car centres the camera forward once and then allows normal looking.

Test both steering directions from centre in every wheel model, multiple revolutions, release/return, saved SIDE/TOP edits and tool visibility in both camera views. Global VerboseLog enables `Wheel arms:` diagnostics, including `motion mirrored right reference` at binding; leave it off for ordinary play.

## Motorcycle grips (0.1.38 RC35, Testing)

Hands follow moving handlebar grips with independent left/right hand, wrist, shoulder and elbow adjustments for STRAIGHT, LEFT TURN and RIGHT TURN. The shared `handlebars.txt` contains 96 values, including sitting XYZ and per-pose torso rotation/bend. Embedded defaults use Denis's final calibrated profile; local custom files override them, RESET restores them, and legacy 12/60/84-value profiles remain readable. Native car profiles retain their existing mirrored SIDE/TOP behavior.

On bikes, Num9 cycles straight/left/right, Num0 also includes sitting and torso controls, Num3 selects preview/live, and 7/1 moves forward/back or rolls. Other editor keys remain as above. Arm lengths remain fixed. Global VerboseLog adds `Handlebar arms:` samples.

Without a removable car steering wheel, available hands rest on the knees and local steering input is blocked while native smoothing/centering continues. Refitting the wheel restores normal controls and its saved hand poses. Test removal/refit, bike turns, independent saved poses, tools/weapons and bike-to-car transitions in both camera views. RC35 also includes the improved male/female player GLBs copied from installed WWMP. All runtime checks remain Testing.
