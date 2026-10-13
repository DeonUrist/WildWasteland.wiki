# Config And Tools

`src/Core/ModuleConfig.cs` (binding + migration), `src/Core/UI/ToolWindow.cs`, `ToolPage.cs`, `CorePages.cs` (the F7 window). Decision: `docs/decisions.md` 2026-10-13 "tools.cfg (F7) vs main cfg (F6)".

## Two files

| | Main cfg (F6) | tools.cfg (F7) |
|---|---|---|
| Path | `BepInEx\config\com.denis.apocalypter.wildwasteland.cfg` (the plugin's own `ConfigFile`) | `BepInEx\config\WildWasteland\tools.cfg` (a second `ConfigFile`, invisible to Apocasetter) |
| Shown by | Apocasetter (F6), page "Wild Wasteland"; also the F6 toggles repeated on F7 pages | the F7 tool window (`ConfigPage`s) |
| Content | player-facing gameplay settings, one on/off toggle per feature, all hotkeys (`[Keys]`), `[General] Apocasetter`, `[Debug] VerboseLog` | tuning constants, offsets, poses, editor switches, debug options, developer settings, the old mods' hidden never-saved settings |
| Sections | `[General]`, `[Keys]`, then `[<Id>]`, `[<Id> / <Sub>]` per module in init order, `[Debug]` last | `[Core]`, `[<Id> / <Sub>]` |
| Count (0.1.0) | 136 | 544 |

`ModuleConfig` (one per module, `cfg.Prefix` = the module id):
```csharp
cfg.Enabled                                         // bound by Core as the first entry of [<Id>]
cfg.Player(sub, key, def, desc[, range])             // -> main cfg, section Section(sub) = "<Id>" or "<Id> / <sub>"
cfg.Tool(sub, key, def, desc[, range])               // -> tools.cfg
cfg.Hotkey(key, Key.X, desc)                         // -> main cfg [Keys]; InputSystem Key = the only type Apocasetter rebinds
cfg.Migrate(entry, "old.cfg", "OldSection", "OldKey") // first run only, logged
```

Rules: bind order = display order (Apocasetter shows sections in the order their first entry was bound, entries in bind order, no sorting); feature toggles first; <= ~25 F6 entries per module; `AcceptableValueRange` for sliders, enum / `AcceptableValueList` for dropdowns; descriptions plain text (the word "restart" produces Apocasetter's NEEDS A RESTART chip); a section name containing "debug" folds; > 40 entries in a section collapse. React to `SettingChanged` for anything live (both UIs write entries live; Apocasetter forces `Save()`); handlers check the module's `Running` flag. InvariantCulture everywhere. No never-saved `ConfigFile`s, no orphan purges / `Config.Clear()` / section re-ordering on the shared files.

## First-run migration

`Core.Legacy.FirstRunMain` = the main cfg did not exist when the game started; `FirstRunTools` = tools.cfg did not exist. `cfg.Migrate` applies only in the matching case, reads the old cfg file **raw** (`Legacy.Get(file, section, key)`: BepInEx's `ContainsKey` only sees bound entries), sets the value with `SetSerializedValue`, logs `[<Id>] migrated <file> [section] key = value`. Old files are read-only. Chains of moved keys are migrated oldest first so the newest wins. Hotkeys that changed their default to None are migrated only when the old value differed from the old default. KeyCode -> Key name conversion lives in PlayerBody's `KeyMap` (a Core version is a known request). The config harness (`tools/config-harness`) runs every `BindConfig` and the migration against the real old cfg files on plain mono before the first in-game run.

## Hotkeys

All in `[Keys]`, type `UnityEngine.InputSystem.Key`. `Core.Hotkeys.Register(module, entry, action, when, allowWhilePaused)` polls them once per frame (EarlyUpdate); nothing fires while Apocasetter's input blocker is active, the window is unfocused, or timeScale is 0 (unless `allowWhilePaused`, used by the F7 key). `Hotkeys.CheckConflicts()` after Init logs duplicates (modifier keys excluded) and game keys (F2 heal, F9 hide UI, F11 god mode). Policy: editor / debug keys default to `None` with an F7 button instead; gameplay keys keep their old defaults.

## The F7 tool window

- `ToolWindow`: one window, key `[Keys] Tool window` (`Plugin.ToolWindowKey`, default F7, `allowWhilePaused` so it can close itself). Opening acquires the shared `EditorSession` (pause, cursor, input block); refused while another editor (patrol ledger, recorder) is open or the game is already paused (`F7: another editor is open or the game is paused`). Drawn from the Core runner's `OnGUI` with the ledger skin at `GUI.depth -900`, scaled to the screen. Esc / CLOSE close; release one frame later so the closing click does not reach the game.
- Pages are collected once on the first open: Core's (`CorePages.Register`: Modules, Performance, Harmony patches, Core settings) and every module's `ToolPages()`. Groups in `ToolGroups.Order`: Wild Wasteland, Player body & animation, NPC AI & navigation, Weapons & HUD, Patrols & vehicles, Seat & turret poses, Merchants, Debug & performance.
- Page types: `ConfigPage(owner, group, title, file, "Id / Section", "Id / Prefix*") { Intro }` lists the matching entries of a `ConfigFile` as editable rows (exact section or prefix match); `ActionPage(owner, group, title, draw)` for a delegate; or subclass `ToolPage` (`OnShow`, `Update` per frame while shown, `Draw(ToolLayout l)`). `ToolLayout`: `Heading`, `Text`, `Value`, `Button`, `Buttons`, `Toggle(entry)`, `Slider`, `Entry(ConfigEntryBase)`, `Space`, `Next(h)` for custom rects; key entries get a CLICK TO REBIND slot.
- A page whose module is not running shows "<Module> is not running (state)" and is drawn disabled unless `ShowWhenModuleOff` (ConfigPages stay editable). Buttons that need the world check `GameRefs.InPlay` (the game is paused while the window is open, so `InGame` is false).
- `ToolWindow.CloseThen(action)` closes the window and runs the action on the next frame (open another modal editor). In-world numpad editors keep running after the window closes; their page has the on/off toggle, the key list, the selection and SAVE / RESET buttons ([[F7-Tool-Window]]).

## Adding a setting checklist

1. Player-facing? `cfg.Player` in the module section, toggle before values, description in plain words, range if numeric. Technical? `cfg.Tool`.
2. Old mod had it? `cfg.Migrate` right after binding (old file, section, key; chains oldest first).
3. Must react live? `SettingChanged` handler gated by `Running`.
4. F7: a `ConfigPage` over the section exists? If not, add the section to the module's page list.
5. Run the config harness. Update the wiki page's Settings table and the F6 guide.
