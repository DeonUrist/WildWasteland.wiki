# Player Body & Animation (module PlayerBody)

| Field | Value |
|---|---|
| Module | PlayerBody |
| Framework | - |
| Status | Testing |
| F6 toggle | `[PlayerBody] Enabled` |
| F7 tools | Player body & animation → Animation framework, Body & model, Camera, Climbing, Weapon pose editor, Car seat poses, First person, Animation tuning, Vehicles & ModAPI |
| Source | Apocaplayer 2.3.9 (incl. the absorbed Apocaclimber) |
| Since | 0.1.0 |

## What it does
Gives you a real character: a full body (Female, Male or Max) under the first-person camera and in the driver's seat, a third-person camera on foot and in cars, Mixamo animations for walking, running, crouching, aiming, reloading, throwing and melee, the carried gear on the body, ledge climbing and automatic step-up, vehicle hotkeys with a small status HUD, and first-person polish (smooth weapon sway, eased aim-down-sights). Its animation set is also used by the NPC and Patrols modules to animate gunmen and turret riders.

It replaces the standalone **Apocaplayer** (`com.denis.apocalypter.apocaplayer`) and the older **Apocaclimber** (`com.denis.apocalypter.apocaclimber`). Remove `BepInEx\plugins\Apocaplayer\` (and any Apocaclimber DLL) - otherwise this module stays off and says so in the log and on the F7 Modules page.

## Features
| Page | Framework | F6 toggle |
|---|---|---|
| [Character Body](Character-Body) | Body | `[PlayerBody] Character`, `BodyFirstPerson`, `FirstPersonArms`, `FirstPersonArmSkin` |
| [Equipment On Body](Equipment-On-Body) | Body | `[PlayerBody] EquipmentOnBody` |
| [Female Pain Sounds](Female-Pain-Sounds) | Body | `[PlayerBody] FemalePainSounds` |
| [Pick Assist](Pick-Assist) | Body | `[PlayerBody] PickAssist` |
| [Blast Lance From Car](Blast-Lance-From-Car) | Body | `[PlayerBody / Vehicles] LanceIgnoresOwnCar` |
| [Third Person Camera](Third-Person-Camera) | Camera | `[PlayerBody] ThirdPerson`, `ToggleObserving`, `DynamicCrosshair` |
| [Camera Culling](Camera-Culling) | Camera | `[PlayerBody / Camera culling] CameraCulling` |
| [Smooth Weapon Sway](Smooth-Weapon-Sway) | Camera | `[PlayerBody] SmoothWeaponSway` |
| [First Person Jump Legs](First-Person-Jump-Legs) | Camera | `[PlayerBody] FirstPersonJumpLegs` |
| [Player Animations](Player-Animations) | Animation | (part of the body) |
| [Smooth Aim Down Sights](Smooth-Aim-Down-Sights) | Animation | `[PlayerBody] SmoothAimDownSights` |
| [Animation Framework](Animation-Framework) | Animation | (service for other modules) |
| [Weapon Pose Editor](Weapon-Pose-Editor) | Animation | - (F7 `[PlayerBody / Editors] WeaponAdjustment`) |
| [Climbing](Climbing) | Climbing | `[PlayerBody / Climbing] Climbing`, `JumpTriggersClimbing` |
| [Automatic Step Up](Automatic-Step-Up) | Climbing | `[PlayerBody / Climbing] AutomaticStepUp` |
| [Driver Seat Body](Driver-Seat-Body) | Vehicles | `[PlayerBody] ReplaceDriver` |
| [Vehicle HUD And Hotkeys](Vehicle-HUD-And-Hotkeys) | Vehicles | `[PlayerBody / Vehicles] VehicleStatusHint`, `VehicleHotkeyHint` |
| [Ignition Key](Ignition-Key) | Vehicles | `[PlayerBody / Vehicles] IgnitionKey` |
| [Rustliner Doorways](Rustliner-Doorways) | Vehicles | `[PlayerBody / Vehicles] RustlinerDoorways` |

## Frameworks (source folders)
| Framework | Folder | What is in it | Pages |
|---|---|---|---|
| Body | `src/Modules/PlayerBody/Body/` | The character model (GLB), arms, props, ragdoll, equipment on the body, pain sounds, pick assist, projectile fixes | [Character Body](Character-Body), [Equipment On Body](Equipment-On-Body), [Female Pain Sounds](Female-Pain-Sounds), [Pick Assist](Pick-Assist), [Blast Lance From Car](Blast-Lance-From-Car) |
| Camera | `src/Modules/PlayerBody/Camera/` | Third-person camera, occlusion cutaway, first-person sway and jump legs, cave handling | [Third Person Camera](Third-Person-Camera), [Camera Culling](Camera-Culling), [Smooth Weapon Sway](Smooth-Weapon-Sway), [First Person Jump Legs](First-Person-Jump-Legs) |
| Animation | `src/Modules/PlayerBody/Animation/` | Locomotion and pose planning, weapon poses, aim lift and transitions, the animation framework (`Services.Animation`) | [Player Animations](Player-Animations), [Smooth Aim Down Sights](Smooth-Aim-Down-Sights), [Animation Framework](Animation-Framework), [Weapon Pose Editor](Weapon-Pose-Editor) |
| Climbing | `src/Modules/PlayerBody/Climbing/` | Ledge climbing and automatic step-up (ex Apocaclimber) | [Climbing](Climbing), [Automatic Step Up](Automatic-Step-Up) |
| Vehicles | `src/Modules/PlayerBody/Vehicles/` | Driver seat body, vehicle HUD and hotkeys, ignition key, Rustliner doorways | [Driver Seat Body](Driver-Seat-Body), [Vehicle HUD And Hotkeys](Vehicle-HUD-And-Hotkeys), [Ignition Key](Ignition-Key), [Rustliner Doorways](Rustliner-Doorways) |

Jobs: `Ignition control` (0.5 s), `Climbing` (EarlyUpdate), `Climbing (physics)` (EarlyFixedUpdate), `Body update`, `Body late`, `ModAPI characters`, `Step up` (FixedUpdate), `Weapon pose hint + vehicle HUD` (Gui), plus an end-of-frame coroutine. Shared hooks: GetButtonDown, ActivateGameObject.DoActivateGameObject, CreateObject, SmoothLookAt; module patches: MouseLook, DoMousePick, iTweenMoveTo, PlayRandomSound (see [[Harmony-Hooks]]).

## F6 section `[PlayerBody]`
| Setting | Default | Meaning |
|---|---|---|
| `Enabled` | true | Whole module. Off at runtime brings the game's own player back at once (arms, driver, TAB picture, camera). |
| `Character` | Female | Female, Male (the game's man) or Max. |
| `ThirdPerson` | true | The game's Change Camera key switches to third person, on foot and in cars. |
| `ToggleObserving` | false | The Observe key toggles orbiting instead of hold-to-orbit. |
| `DynamicCrosshair` | true | Third person with a weapon: the crosshair shows where shots really land. |
| `BodyFirstPerson` | false | See the body, legs and shadow in first person. |
| `FirstPersonArms` | false | First person with nothing in hand: the body's own arms. |
| `FirstPersonArmSkin` | true | The game's first-person arms wear your character's skin. |
| `ReplaceDriver` | true | Your character in the driver's seat and on the TAB screen. |
| `EquipmentOnBody` | true | Backpack, guns, blades, binoculars, flashlight shown on the body. |
| `FemalePainSounds` | true | Female hurt voice for the Female character. |
| `SmoothWeaponSway` | true | Frame-rate independent first-person sway. |
| `FirstPersonJumpLegs` | true | Knees stay below the hips when jumping in first person. |
| `SmoothAimDownSights` | true | The gun eases between hip and sights. |
| `PickAssist` | true | Third person: items near the crosshair are picked even if the eye ray misses. |
| `[PlayerBody / Climbing]` `Climbing`, `JumpTriggersClimbing`, `AutomaticStepUp` | true | Ledge climbing, Jump starts a climb, automatic step-up. |
| `[PlayerBody / Camera culling]` `CameraCulling`, `CameraCullingInVehicles` | false | See-through window between camera and body (prototype). |
| `[PlayerBody / Vehicles]` `VehicleStatusHint`, `VehicleHotkeyHint`, `IgnitionKey`, `RustlinerDoorways`, `LanceIgnoresOwnCar` | true | Vehicle HUD, hotkey list, ignition row, bus doorway clearance, lance fix. |
| `[Keys]` `Observe (third person)` | LeftAlt | Orbit the third-person camera. |
| `[Keys]` `Climb (alternative key)` | None | Separate climb key. |
| `[Keys]` `Cassette start/stop`, `Cassette volume down`, `Cassette volume up` | Z, Minus, Equals | Driving: cassette player. |

## F7
Group **Player body & animation**: Animation framework, Body & model, Camera, Climbing, Weapon pose editor, Car seat poses, First person, Animation tuning, Vehicles & ModAPI. Each page shows live state, the matching F6 switches and the technical settings (`[PlayerBody / ...]` sections of `BepInEx\config\WildWasteland\tools.cfg`).

## Services
Provides `Services.Animation` (`IAnimationApi` / `IAnimatedCharacter`, ex `Apocaplayer.ModAPI`), used by the NPC and Patrols modules. See [Animation Framework](Animation-Framework).

## Files
- `BepInEx\plugins\WildWasteland\PlayerBody\Models\`: `Player_female.glb/.png`, `Player_male.glb/.png`, `Player_max.glb/.png`, `Player2_female_arms.png`, `Player2_max_arms.png`, `Player2_max_arms_left.png`, `player_character_2_UI.png`, `player_character_2_UI_max.png`, `apocaplayer_anims.bundle`, `apocaplayer_climbing.bundle`, `apocaplayer_camera.bundle`, `Hud\ignition.png`, `Hud\handbrake.png`, `Hud\cassette.png`.
- `BepInEx\plugins\WildWasteland\PlayerBody\Sounds\Female\human_hurt.wav`, `human_hurt_2.wav`.
- Data: `BepInEx\config\WildWasteland\PlayerBody\` (`weapon-poses.txt`, `aim-lift.txt`, `ignition-key.txt`, `BuiltinPoses.generated.cs`, old `weapon-grips.cfg` / `legacy-base-lines.txt`).

## Migration
On the first Wild Wasteland start the settings of `com.denis.apocalypter.apocaplayer.cfg` (and `com.denis.apocalypter.apocaclimber.cfg` for climbing) are copied over, the wheel distances from `config\Apocaplayer\camera.cfg`, and the data files of `config\Apocaplayer\` are copied to `config\WildWasteland\PlayerBody\`. Nothing is stored in game saves.
