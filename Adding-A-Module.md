# Adding A Module

The recipe that turned the five standalone mods into modules (repo: `docs/PORTING.md`, binding rules in `AGENTS.md`). Core is in `src/Core` and is **read-only for a module port**: if it lacks something, work around it inside the module and list the request in the port report.

## 0. Decide the shape

- Module id (folder, namespace suffix, config section prefix, Harmony id suffix, asset folder): short and stable (`PlayerBody`, `NPC`, `Guns`, `HUD`, `Patrols`).
- `ConflictsWith` = the GUIDs of the standalone plugins it replaces; add a soft `BepInDependency` on each to `Plugin` so they load first and the conflict check sees them.
- **Keep every class name and nesting** of the source mod; only the namespace becomes `WildWasteland.Modules.<Id>` (sub-namespaces only when the source had them, e.g. `.Motorcycles`, `.WarRig`). `Core.SaveTypes` needs a pure prefix rename for saved component types: add an `Alias(oldAssembly, oldNamespace, newNamespace)` in `SaveTypes.Install` (longer prefixes first).
- Subfolders = frameworks (`NPC/Detection`, `NPC/Brain` ...); they do not change the namespace. Embedded files go under `src/Modules/<Id>/Embedded/...` (resource name `<Id>.<path with / -> .>`).
- A feature that shares another module's machinery becomes a feature of that module, not a sixth module (War Rig inside Patrols).

## 1. Entry point

Replace the `BaseUnityPlugin` with `public sealed class <X>Module : ModuleBase`:
- `Id`, `DisplayName`, `ConflictsWith`, `DefaultEnabled` (true).
- `BindConfig(ModuleConfig cfg)`: bind ALL entries (step 3). Called even when the module is off / conflicting, before any Init.
- `Init()`: everything the old `Awake` did except config binding and the runner: patches (2), jobs (4), hotkeys (5), services (6), assets (7). **Re-runnable after Shutdown**: reset statics at the start of Init or in Shutdown; keep AssetBundles loaded (Unity refuses a second load).
- `Shutdown()`: set `Running = false` first, undo game-state side effects (materials, renderers, camera, FSM variables, module-added components, created objects, coroutines), null the provided service. Core then removes patches, jobs, hooks and hotkeys. Safe after a partial Init.
- `OnSceneLoaded`, `OnWorldReady`, `OnSaveBegin/End`, `OnLoadBegin`, `OnOriginShift(delta)`: map the old handlers (old `SceneManager.sceneLoaded +=` lambdas become `OnSceneLoaded`; old SaveLoadGame pollers become `SaveBus.StateChanged` or the hooks).
- Statics: keep a static `Instance` if the old code used `Plugin.X` statics (the ports kept the names: `Plugin.X` -> `<X>Module.X`). `Plugin.Log.LogInfo` -> `Core.Log.Info` (verbose-gated), `LogWarning` -> `Log.Warn`, `LogError` -> `Log.Error`, prefix `[<Id>] `.
- Data folder: `Dir` (`plugins\WildWasteland\<Id>\`); sidecars `Core.Assets.ModuleConfigDir(Id)`; read the old locations as a fallback and copy missing files once (`Core.Assets.LegacyPluginDir("<OldFolder>")`). Save keys and formats stay verbatim.
- Register the module in `Plugin.RegisterModules()` in dependency order (providers before consumers) and add a stub line to `tools/build-module.sh`.

## 2. Harmony

Never `new Harmony`, never `PatchAll`. Shared targets (the table in [[Harmony-Hooks]]) are subscribed through `Core.Hooks` in Init; the rest through `Core.Patches.Patch(this, original, prefix: mi, ...)` or `Patches.ApplyClass(this, typeof(PatchClass))`. First line of every handler = cheap filter; private action fields through cached `FieldRefAccess` / `Traverse`. Patches against other absorbed mods are deleted and replaced by `Core.Services` calls or events. HarmonyX semantics are preserved by the dispatchers, so the old prefix / postfix logic ports as is.

## 3. Config (F6 vs F7)

`cfg.Player` for player-facing settings and one toggle per feature (bind toggles first, in feature order, <= ~25 per module); `cfg.Tool` for everything technical (the old hidden / never-saved entries keep their keys and defaults); `cfg.Hotkey` for keys (`Key.None` default for editor / debug keys, F7 button instead; old defaults for gameplay keys); `cfg.Migrate` right after each entry that existed in the old cfg. `SettingChanged` for live reactions. Drop the old config hacks (`SettingsLayout`, orphan purges, `Config.Clear`). Details: [[Config-And-Tools]].

## 4. Loops -> scheduler

Old runner `Update` / `LateUpdate` / `FixedUpdate` / `OnGUI` become jobs (`Scheduler.EveryFrame / Interval / Sliced / Gui`), registered in the old call order, with the old `[DefaultExecutionOrder]` mapped to `Phase.EarlyUpdate` / `LateUpdateLast`. An old runner component that needs `StartCoroutine` / sibling components can stay as a component on a module-owned child of `Core.Runner.Host` with its methods **renamed** `Tick` / `LateTick` / `FixedTick` / `Gui` (non-Unity names) and registered as jobs. Per-object components keep their Unity loops but gate on `Running`. Apply only the cheap, local perf fixes from the notes (GameRefs instead of `GameObject.Find`, `GameRefs.MainCamera`, reused buffers); never change behaviour for performance. Details: [[Scheduler-And-Frame-Budget]].

## 5. Hotkeys

`Core.Hotkeys.Register(this, entry, action, when)` for top-level keys; editor-internal polling (numpad while an editor is active) stays in the editor's tick. F7 is Core's.

## 6. Services

Provider: `Services.X = new Adapter()` in Init, `null` in Shutdown. Consumer: null-check at every call site, fall back like "provider mod not installed". New needs = new interface members in `src/Core/Services.cs` (a Core change: coordinate). Third-party bridges (Apocasetter via `Core.ApocasetterBridge`; Apocasaver, Dog Companion, ApocaDustStorm, MotorcycleMod, Apocaspawner, Apocapocket by reflection) stay one file each inside the module. Modal editors use `Core.UI.EditorSession`; IMGUI skin `Core.UI.Skin` / `Ledger`. Details: [[Core-Services]].

## 7. F7 pages

Return pages from `ToolPages()`: `ConfigPage`s over the module's tools.cfg sections, `ActionPage`s / `ToolPage` subclasses for live values, buttons and editor control (on/off toggle, key list, selection, SAVE / RESET). Groups from `ToolGroups`. A page that opens another modal editor uses `ToolWindow.CloseThen`. Details: [[F7-Tool-Window]].

## 8. Build and check

```
MANAGED=... BEPCORE=... sh tools/build-module.sh <Id>      # Core + this module, others stubbed; mcs 6.8 = C# 7.x, zero errors
MANAGED=... BEPCORE=... sh build.sh <outdir>               # whole DLL
MANAGED=... BEPCORE=... sh tools/config-harness/run.sh <outdir> <old BepInEx/config>   # every BindConfig + migration on plain mono
```
C# 7.x limits: no local functions, no `out var` / pattern variables inside iterator methods, no locals shadowing a lambda parameter, no tuples / `default` literal / `in` params.

## 9. Report and wiki

1. `notes/port-<Id>.md`: source commit, file mapping, Harmony rows for `docs/harmony.md`, F6 entries, F7 pages, migration list (cfg keys, data files, save keys), behaviour changes (should be none), perf changes, known gaps, Core requests.
2. Rows in `docs/modules.md` (status `in`, services, migrations), `docs/harmony.md`, a `docs/decisions.md` entry for anything a later session must not undo, the `docs/perf-log.md` baseline.
3. Wiki: `Modules/<Id>/<Id>-Module.md` + one page per feature with the metadata table ([[Release-Process]] for the format and the index script).
4. Verification A-C from `verification/README.md`; runtime off -> on; an old save.
