# Character Body

| Field | Value |
|---|---|
| Module | PlayerBody |
| Framework | Body |
| Status | Testing |
| F6 toggle | `[PlayerBody] Character`, `BodyFirstPerson`, `FirstPersonArms`, `FirstPersonArmSkin` |
| F7 tools | Player body & animation → Body & model, First person |
| Source | Apocaplayer 2.3.9 (Body.cs, Model.cs, Gltf.cs, Arms.cs, InventoryModel.cs, Ragdoll.cs) |
| Since | 0.1.0 |

## What it does
Your character gets a real body built on the game's humanoid skeleton: Female, the game's man (Male) or Max. In first person you can see your legs, torso and shadow when you look down, the game's first-person arms wear your character's skin, and with nothing in hand the body's own arms can show. The TAB screen shows your character instead of the bearded man. When you die the body falls as a ragdoll and the camera watches it.

## How to use
Pick the character in F6. Turn on `BodyFirstPerson` to see the body in first person, `FirstPersonArms` for bare-hand arms. The F7 Body & model page can rebuild the body at once and shows its state.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[PlayerBody] Character` | Female | Female, Male or Max (body, arm skin, driver's seat, TAB picture). |
| F6 | `[PlayerBody] BodyFirstPerson` | false | Body, legs and shadow visible in first person. |
| F6 | `[PlayerBody] FirstPersonArms` | false | Body's own arms in first person with nothing in hand. |
| F6 | `[PlayerBody] FirstPersonArmSkin` | true | Game's first-person arms and kick leg retextured (Female / Max). |
| F7 | `[PlayerBody / First person] FirstPersonBodyX/Y/Z` | 0 | Body offset under the first-person camera, m. |
| F7 | `[PlayerBody / First person] FirstPersonBodyBack` | 0.08 | Head distance behind the camera, m. |
| F7 | `[PlayerBody / First person] FirstPersonWeaponBack / FirstPersonChestLean` | 0.08 / 20 | Body further back and chest leaned back with a weapon drawn. |
| F7 | `[PlayerBody / Model] Model / Texture / ArmsTexture` | Models/Player_female.* | Female model files (Male / Max files are fixed names). |

## Notes
Model files live in `plugins\WildWasteland\PlayerBody\Models`. The body is rebuilt automatically after a scene load or a character change; the TAB picture is restored when the module (or `ReplaceDriver`) is turned off.

RC32 (0.1.35) moves the render-only held-weapon copy onto the native layer excluded by the flashlight but included by the camera and sun. This removes that copy's flashlight shadow while keeping its sunlight shadow. Native world items and light settings stay unchanged; other lights retain their existing layer masks. Check weapon switching, both views, flashlight against a wall and the sun shadow. No new setting or save-format change; status remains Testing.

RC37 (0.1.40, Testing) gives the female first-person Player_leg a separate corrected trousers/boots texture copied from WWMP. The embedded atlas extracts only a missing Models/Player2_female_kick.png; custom kick textures and custom ArmsTexture paths are retained. Arm artwork, Male, third-person body, kick timing/damage and crawl positioning are unchanged. Check the first-person kick's trousers/boots, seams, weapon/tool arms and character/module switching. VerboseLog reports `Texture Player2_female_kick.png (2048x2048)` when loaded.
