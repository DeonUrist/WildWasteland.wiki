# Core Services

`src/Core/Services.cs` is the only way modules talk to each other. Modules never reference another module's types. A provider assigns its implementation in `Init()` and sets the field back to `null` in `Shutdown()` (with an `is` check so it never clears another instance); every consumer null-checks at the call site and falls back exactly as the standalone mod did when the provider mod was not installed. Any module can therefore be off without breaking the others.

## Interfaces

| Field | Interface | Provider | Mirrors (standalone API) | Consumers |
|---|---|---|---|---|
| `Services.Animation` | `IAnimationApi` (static part: `ApiVersion`, `Version`, `Ready`, `ClipNames`, `IsPlayerClip`, `GetClip`, weapon keys / kinds / poses, reload timings, `NativeSpeed`, `Count`, `Attach(Animator)`, `Find(Animator)`) + `IAnimatedCharacter` (per driven Animator: weapon, velocity, crouched / aiming / firing / airborne, aim pitch, `Shoot`, `Reload`, `Pump`, `Jump`, `Kick`, `Throw`, `Strike`, `Dispose` ...) | PlayerBody (`AnimationService` over the static `ModAPI`; one cached adapter per Animator) | `Apocaplayer.ModAPI` / `ModAPI.Character` v1 | NPC (gunmen animations, probes every 5 s until `Ready`), Patrols (human turrets, `GetClip` for riders) |
| `Services.Npc` | `INpcApi`: `ContractVersion`, `SetSimpleConvoyBandit(npc, on)`, `SetSimpleConvoyBanditState`, `SetSimpleConvoyBanditTarget`, `Shot(shooter, pos, weaponKind, player)`, `Hurt(victim, attacker)`, `SpreadFactor(distance)`, `Inform(npc, target)`, `Structures(List<NavStructure>)` | NPC (`NpcApi`) | `NPCAI.Api` v1 + `NPCAI.Nav._structures` (reflection) | Guns (shot noise, hurt reactions, spread; built-in spread fallback `1 + 0.1 per 5 m beyond 5 m`), Patrols (simple-bandit crews; camp maps for traffic locations) |
| `Services.Guns` | `IGunsApi`: `ContractVersion`, `ProjectilesEnabled`, `EffectiveRange(kind)`, `TryGetWeaponKind(owner, out kind)`, `HandlesFittedWheelMelee` | Guns (`GunsApi`) | `Gunplay.Api` v1 + the `Apocapatrol.MeleeWheels.RaiderHandles` patch | NPC (weapon ranges; vanilla shot observers stand down while projectiles are on), Patrols (its fitted-wheel melee stands down) |
| `Services.Hud` | `IHitFeedback`: `Enabled`, `PlayerHit(target, point, damage, head)`, `PartHit(target, point, percent)`, `ExternalReporter` | HUD (`HitFeedbackService`) | `GunplayHUD.Api` | Guns (reports every hit; keeps `ExternalReporter == ProjectilesEnabled` every frame; HUD seeds it in its Init) |

Weapon kinds shared by NPC and Guns: 0 Pistol, 1 Smg, 2 Rifle, 3 Sniper, 4 Shotgun, 5 Crossbow.

`NavStructure` (ex `NPCAI.Nav.Structure`): `Root`, `Box` (bounds at bake time; re-validate after origin jumps), `Baked`, `FloorY[]` (NaN = no floor), `W`, `Cell`.

## Events

| Event | Raised by | Args | Subscribers |
|---|---|---|---|
| `Services.CrewBailedOut` | Patrols, at the end of `Patrol.BailOut` (`Services.RaiseCrewBailedOut(car, pax, npc)`) | car, previous passenger object, new on-foot NPC | NPC senses (the bailed crew keeps its knowledge) |
| `Services.VehicleExploded` | Patrols, at the start of `Explode.Blast` (`Services.RaiseVehicleExploded(car)`) | car | NPC senses (the explosion is heard) |

These replace NPCAI's Harmony postfixes on `Apocapatrol.Patrol.BailOut` / `Explode.Blast`. Handlers are invoked inside try/catch; subscribe in Init, unsubscribe in Shutdown.

## The double-report rule (Guns <-> HUD)

The HUD's vanilla observer (a `SetFsmFloat.OnEnter` prefix) counts hits only while `ExternalReporter` is false **or** `Services.Guns` is null. Guns sets `ExternalReporter = ProjectilesEnabled` every frame and on the toggle, clears it in Shutdown; HUD seeds it from `Services.Guns` in its own Init (Guns inits first). There is no state in which both or neither report.

## Init order matters only here

PlayerBody, NPC, Guns, HUD, Patrols: every provider starts before its consumers, and NPC's observe-only prefixes on `Raycast.OnEnter` / `SensorGetDetectionRayHit.OnEnter` run before Guns' skipping prefixes on the same dispatchers (shot counting). Nothing else depends on order.

## Other Core services modules use

- `GameRefs` (Player, PlayerCameraHolder, GameManager, Menu FSM, SaveLoadGame FSM, NewGOArrayList, ItemNameId, `MainCamera`, `InGame`, `InPlay`), `FsmUtil.Find(go, name)`.
- `SaveBus` (`StateChanged`, `State`, `Slot`, `Saving` / `Loading` / `Busy`, `AfterSave(action, delay)`), the module hooks `OnSaveBegin` / `OnSaveEnd` / `OnLoadBegin` / `OnWorldReady`.
- `Origin` (`OnOriginShift(delta)` on the module; `Anchor`, `World()`, `Scene()`).
- `Hotkeys.Register(module, entry, action, when, allowWhilePaused)`, `Pressed`, `Held`.
- `Scheduler` ([[Scheduler-And-Frame-Budget]]), `Hooks` / `Patches` ([[Harmony-Hooks]]), `ModuleConfig` ([[Config-And-Tools]]).
- `Assets.ModuleDir / ModuleConfigDir / LegacyPluginDir`, `Log.Info / Always / Warn / Error`, `ApocasetterBridge.InputBlocked / SetInputBlock / GameFont`.
- `UI.EditorSession` (one modal owner for the whole mod), `UI.Skin`, `UI.Ledger`, `UI.ToolWindow.CloseThen`.

## Known gaps / requests from the ports

- A Core `MigrateKey` that converts legacy `KeyCode` names (PlayerBody has `KeyMap`).
- Registering context-polled keys for the conflict check only (PlayerBody registers them with a never-true gate).
- A Core inventory interface if Apocapocket / Apocainventory are ever absorbed (PlayerBody reads them by type name today).
- One shared WAV loader (Guns and Patrols each have one) and one weapon-classification service (Guns `ShooterInfo` vs NPC `WeaponRanges`).
- Dispatchers for `Wait.OnEnter`, `RandomWait.OnEnter`, `AudioPlay.OnEnter`, `Rotate` / `LookAt` / `AddForce`, `FsmState.OnEnter`, `IntClamp` / `FloatClamp`, `PlayMakerFSM.OnEnable` if a second module ever needs them (module patches today).
- Third-party consumers of the old public APIs need a shim (none known).
