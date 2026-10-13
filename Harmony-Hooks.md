# Harmony Hooks

`src/Core/Hooks.cs` and `src/Core/Patches.cs`. The complete inventory with filters and frequencies is the repo's `docs/harmony.md`; the live list is on F7 -> Debug & performance -> Harmony patches.

## Why

Five mods used to patch the same PlayMaker actions (`SendEvent.OnEnter`, `CreateObject.OnEnter`, `SetFsmFloat.OnEnter`, `GetButtonDown.OnUpdate`, `Raycast.OnEnter`, the SensorToolkit actions ...) with their own Harmony instances, each with its own string compares on every FSM in the game. In WW a shared target is patched **once** by a thin Core forwarder and the modules subscribe handlers. A target only one module uses is patched by that module through `Core.Patches`.

## Harmony ids

`Core.Patches` is the only code that creates `Harmony` instances:
- the plugin GUID `com.denis.apocalypter.wildwasteland` for Core patches and the shared dispatchers;
- `com.denis.apocalypter.wildwasteland.<ModuleId>` per module, so `Patches.Unpatch(module)` (`UnpatchSelf`) removes exactly that module's patches when it is switched off.

Never `new Harmony(...)`, never `PatchAll`. `Patches.ApplyClass(module, typeof(PatchClass))` applies one `[HarmonyPatch]` class (each separately, in try/catch, so one bad target disables only itself and shows as `patches N (M failed)` in the startup summary); `Patches.Patch(module, original, prefix:, postfix:, finalizer:)` for manual patches. Every patch is recorded (owner, target, kind); a second direct patch of the same target + kind by another module is logged as `[Patches] CONFLICT` and counted in the summary (`PATCH CONFLICTS: n`) - it must become a dispatcher.

## Dispatchers (`Core.Hooks`)

```csharp
Hooks.CreateObjectEnter.Postfix(this, Senses.AfterCreateObject);       // PostfixHandler<CreateObject>: void (action)
Hooks.SendEventEnter.Prefix(this, Brain.BeforeSendEvent);              // PrefixHandler<SendEvent>: bool (action); false = skip the original
Hooks.SensorRayHitEnter.Finalizer(this, VanillaEvents.AfterNpcShot);   // FinalizerHandler<T>: Exception (action, exception)
Hooks.ProcessEvent.Prefix(this, (fsm, ev, data) => ...);               // Fsm.ProcessEvent
Hooks.EnterState.Prefix / Postfix(this, (fsm, state) => ...);          // Fsm.EnterState
Hooks.GetPrefab.Resolver(this, id => prefabOrNull);                    // ES3ReferenceMgrBase.GetPrefab: first non-null wins
```

Semantics are those of separate HarmonyX plugins: **every prefix runs** (in module init order PlayerBody, NPC, Guns, HUD, Patrols), the original is skipped when any returned false, postfixes and finalizers always run. Handler exceptions are caught per handler and reported to the owning module (owner arrays are kept parallel to the handler arrays and swapped together, so a module removed in the middle of a dispatch still reports correctly). `Hooks.RemoveAll(module)` on Shutdown.

A dispatcher is patched **lazily**: `Hooks.ApplyUsed()` (after `StartAll` and after a runtime on) applies the forwarder of every hook that has at least one subscriber and is not applied yet. Unused targets are never patched. `FloatingOrigin.Jump` is always patched (Core raises `OnOriginShift` from it).

| Dispatcher | Target | Kinds |
|---|---|---|
| `CreateObjectEnter` | `CreateObject.OnEnter` | prefix, postfix |
| `SendEventEnter`, `SendEventUpdate` | `SendEvent.OnEnter` / `.OnUpdate` | prefix (+ postfix on Enter) |
| `SetFsmFloatEnter`, `SetFsmFloatDo` | `SetFsmFloat.OnEnter` / `.DoSetFsmFloat` | prefix, postfix / prefix |
| `SetVelocityDo` | `SetVelocity.DoSetVelocity` | prefix |
| `GetButtonDownUpdate`, `GetButtonDo`, `GetButtonUpUpdate`, `GetMouseButtonDownUpdate` | `GetButtonDown.OnUpdate`, `GetButton.DoGetButton`, `GetButtonUp.OnUpdate`, `GetMouseButtonDown.OnUpdate` | prefix |
| `RaycastEnter`, `RaycastDo` | `Raycast.OnEnter` / `.DoRaycast` | prefix, postfix / prefix |
| `SmoothLookAtDo` | `SmoothLookAt.DoSmoothLookAt` | prefix |
| `ActivateGameObjectEnter`, `ActivateGameObjectDo` | `ActivateGameObject.OnEnter` / `.DoActivateGameObject` | prefix, postfix / prefix |
| `SetPositionDo` | `SetPosition.DoSetPosition` | prefix, postfix |
| `SensorRayHitEnter` | `SensorGetDetectionRayHit.OnEnter` | prefix, finalizer |
| `LosEnter3D`, `LosUpdate3D` | `SensorGetLineOfSightResult.OnEnter3D` / `.OnUpdate3D` | prefix |
| `SensorDetectionsDo` | `SensorGetDetections.DoAction` | prefix |
| `ProcessEvent` | `Fsm.ProcessEvent(FsmEvent, FsmEventData)` | prefix |
| `EnterState` | `Fsm.EnterState(FsmState)` | prefix, postfix |
| `GetPrefab` | `ES3ReferenceMgrBase.GetPrefab(long, bool)` | resolver |
| `OriginJump` | `NWH FloatingOrigin.Jump` | prefix, postfix (Core only; modules use `OnOriginShift`) |

Who subscribes to what in 0.1.0 (in order): see `docs/harmony.md` section 1. Highlights: `CreateObject.OnEnter` has one prefix (Patrols War Rig) and six postfixes (PlayerBody, NPC x3, Guns, Patrols); `SendEvent.OnEnter` three prefixes (NPC Brain, NPC Aim, Patrols War Rig storm); `GetButtonDown.OnUpdate` three (PlayerBody third person, NPC shout, Guns reload); `Raycast.OnEnter` and `SensorGetDetectionRayHit.OnEnter` NPC observing before Guns skipping; `Fsm.ProcessEvent` NPC dogs + Guns unloader; `Fsm.EnterState` Guns magazines; `GetPrefab` the two Patrols prefab ids. `GetMouseButtonDown.OnUpdate` has no subscriber (never patched).

## Core patches

`ES3Internal.ES3Reflection.GetType(string)` prefix (`SaveTypes`): maps `Apocapatrol.X, Apocapatrol`, `WarRig.X, WarRig` (and `Apocaplayer`, `NPCAI`, `Gunplay`, `GunplayHUD`) to `WildWasteland.Modules.<Id>.X` by prefix rename, cached per type string, left to ES3 when the old assembly is still loaded.

## Module patches

Targets only one module uses, applied with that module's id: PlayerBody (`MouseLook.OnUpdate`, `ActionHelpers.DoMousePick`, `iTweenMoveTo.OnEnter`, `PlayRandomSound.OnEnter`), NPC (`Rotate`, `LookAt`, `AddForce`, `AudioPlay`, `RandomWait`, `ActivateGameObjects`, `Wait` with the dog bundle, Dog Companion's `Dog.*` when loaded), Guns (`GetLayer`, `SetAudioClip`, `TranslatePosition.OnFixedUpdate`, `IntClamp` / `FloatClamp.DoClamp`, `FsmState.OnEnter`, `ES3PlayMaker.SaveAll` / `LoadAll.Enter`, `ES3.StoreCachedFile`), HUD (none), Patrols (`ActionHelpers.GetGameObjectFsm`, `ArrayListGetRandom` x2, `PlayMakerFSM.OnEnable`, `Explosion.ShouldApplyForce`, `Tornado.OnTriggerStay`, and the third-party bridges MotorcycleMod / Apocaspawner / ApocaDustStorm when loaded).

## Handler rules

1. First line = cheap filter: a static bool (`!On`, `_npcs.Count == 0`, `WarRigUnit.All.Count == 0`), a reference compare (`ReferenceEquals(gameObject.Value, Factory.Cached)`), a length gate before a string compare (`Fsm.Name.Length != 12`), or a dictionary lookup keyed by the action / FSM instance (per-FSM classification caches in PlayerBody's button and sway handlers). No allocations, no string building, no LINQ before the filter has passed.
2. Private action fields: `AccessTools.FieldRefAccess` / `Traverse` set up once in Init, never by name per call.
3. Prefer observing (postfix / prefix returning true). When skipping, respect `eventTarget` on `SendEvent` and call `Finish()` where the original would have (only when `!everyFrame` where that applies).
4. Handlers must not depend on another module's prefix having run or skipped, except the documented NPC-before-Guns shot counting.
5. Apocasetter's `InputBlocker` prefixes every PlayMaker input action and skips the originals while its window is open; WW's input prefixes still run (all prefixes run) and early-out on `ApocasetterBridge.InputBlocked` / `timeScale <= 0` where it matters.
6. Apocasaver patches `Fsm.ProcessEvent`, `Fsm.EnterState` (postfix), `ES3PlayMaker.Save/SaveAll/Load/LoadAll.Enter`, `ES3Settings.get_FullPath`, `ES3IO.CommitBackup` as a separate owner: WW observes those with postfixes / observe-only prefixes and never redirects paths or keys.

## Known other patchers of WW's targets

ApocalypterAI (NPC actions, Raycast, Rotate, AddForce, SensorToolkit), Apocasetter InputBlocker (every input action), Part Adjustment / Ultimate Tools (`GetButtonDown`), Apocasaver (Fsm / ES3), the standalone Gunplay / NPCAI / Apocapatrol / War Rig when still installed (which is why their modules stay off).
