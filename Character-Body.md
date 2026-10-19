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
Choose Male, Merchant, Bodyguard, Sprokka, Organic Mechanic, Female, Gungirl or Shoota, with matching settings and TAB portraits. Legacy aliases remain readable. In first person you can see your legs, torso and shadow when you look down, the game's first-person arms can wear your character's skin, and with nothing in hand the body's own arms can show. When you die the body falls as a ragdoll and the camera watches it. Native character assets remain available even with NPC simulation off.

## How to use
Choose a portrait in F3 PLAYER. Turn on `BodyFirstPerson` to see the body in first person, `FirstPersonArms` for bare-hand arms. Advanced Body & model tools can rebuild the body at once and show its state. Existing settings and custom model/texture files retain precedence over missing-file defaults.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F3 PLAYER | `[PlayerBody] Character` | Male | Eight appearances with body, arm skin, seat fit and matching TAB picture. |
| F6 | `[PlayerBody] BodyFirstPerson` | false | Body, legs and shadow visible in first person. |
| F6 | `[PlayerBody] FirstPersonArms` | false | Body's own arms in first person with nothing in hand. |
| F6 | `[PlayerBody] FirstPersonArmSkin` | true | Game's first-person arms and kick leg retextured (Female / Max). |
| F7 | `[PlayerBody / First person] FirstPersonBodyX/Y/Z` | 0 | Body offset under the first-person camera, m. |
| F7 | `[PlayerBody / First person] FirstPersonBodyBack` | 0.08 | Head distance behind the camera, m. |
| F7 | `[PlayerBody / First person] FirstPersonWeaponBack / FirstPersonChestLean` | 0.08 / 20 | Body further back and chest leaned back with a weapon drawn. |
| F7 | `[PlayerBody / Model] Model / Texture / ArmsTexture` | Models/Player_female.* | Female model files (Male / Max files are fixed names). |

## Notes

In 1.0, seated fists blend between knee-rest and punches using the native attack timing. Fists and weapons share torso/whole-body turning; the first-person body follows the final posed head to keep the view clear. Melee props remain visible, blast lances animate and leave the hand when thrown, and grenade throws continue across temporary weapon holstering. Gunfire, steering-wheel hands and on-foot actions retain their existing paths. Check both camera modes, repeated punches/swaps and side/back/up/down turns; visual fit and performance remain Testing.
Model files live in `plugins\WildWasteland\PlayerBody\Models`. The body is rebuilt automatically after a scene load or a character change; the TAB picture is restored when the module (or `ReplaceDriver`) is turned off.

RC32 (0.1.35) moves the render-only held-weapon copy onto the native layer excluded by the flashlight but included by the camera and sun. This removes that copy's flashlight shadow while keeping its sunlight shadow. Native world items and light settings stay unchanged; other lights retain their existing layer masks. Check weapon switching, both views, flashlight against a wall and the sun shadow. No new setting or save-format change; status remains Testing.

RC37 (0.1.40, Testing) gives the female first-person Player_leg a separate corrected trousers/boots texture copied from WWMP. The embedded atlas extracts only a missing Models/Player2_female_kick.png; custom kick textures and custom ArmsTexture paths are retained. Arm artwork, Male, third-person body, kick timing/damage and crawl positioning are unchanged. Check the first-person kick's trousers/boots, seams, weapon/tool arms and character/module switching. VerboseLog reports `Texture Player2_female_kick.png (2048x2048)` when loaded.
