# Troubleshooting

Start with `BepInEx\LogOutput.log` (and F7 -> Wild Wasteland -> Modules). Every WW line is tagged `[Wild Wasteland]`; module lines start with `[PlayerBody]`, `[NPC]`, `[Guns]`, `[HUD]`, `[Patrols]`; Core lines with `[Core]`, `[Keys]`, `[Patches]`.

## The lines a healthy start writes

```
[Info   :   BepInEx] Loading [Wild Wasteland 0.1.0]
[Info   :Wild Wasteland] [PlayerBody] migrated com.denis.apocalypter.apocaplayer.cfg [General] Character = Female     (first start only)
[Info   :Wild Wasteland] [PlayerBody] started (5 patches)
[Info   :Wild Wasteland] [NPC] started (N patches)
[Info   :Wild Wasteland] [Guns] started (N patches)
[Info   :Wild Wasteland] [HUD] started (0 patches)
[Info   :Wild Wasteland] [Patrols] started (N patches)
[Info   :Wild Wasteland] Wild Wasteland 0.1.0 modules:
  PlayerBody (Player body & animation): on, patches 5
  NPC (NPC AI & navigation): on, patches N
  Guns (Guns, ammo & tracers): on, patches N
  HUD (Combat HUD): on
  Patrols (Patrols, traffic & War Rig): on, patches N
  core hooks: CreateObject.OnEnter[1/6] SendEvent.OnEnter[3/0] SendEvent.OnUpdate[1/0] SetFsmFloat.OnEnter[1/3] ... ES3.GetPrefab[2/0] FloatingOrigin.Jump[0/0]
```
`[prefixes/postfixes]` = how many module handlers subscribed to each shared hook. The "Modules" page on F7 shows the same states, and "Write startup summary to the log" repeats the summary any time.

## Module states and why a module is off

| Summary says | F7 Modules page | Why | What to do |
|---|---|---|---|
| `on` | RUNNING | normal | - |
| `off by config` | off | `[<Module>] Enabled = false` in F6 | Switch it on (F6 or the toggle on the Modules page). |
| `off: standalone mod present - <Name> <version> (<dll>)` | OFF - standalone mod installed | The mod WW replaces is still in `BepInEx\plugins` (Apocaplayer, Apocaclimber, NPCAI, Gunplay, Apocaunloader, GunplayHUD, Apocapatrol, WarRig, MerchantSpotter). Log: `[<Module>] OFF: the standalone mod '...' is installed. Remove it from BepInEx\plugins (Wild Wasteland replaces it), otherwise every feature would run twice.` | Move that DLL / folder out of `plugins` and restart. The toggle is hidden while the conflict exists. |
| `off: init failed - <message>` | FAILED to start | An exception in the module's Init; the full stack is in the log right after `[<Module>] Init failed - module stays off`. WW ran the module's Shutdown to undo a partial start. | Report the stack. Switching the module off and on (F6 / Modules page) retries. |
| `DisabledAfterErrors` | DISABLED after repeated errors | 40 hook / lifecycle errors in 10 s: `[<Module>] 40 errors in 10 s - module DISABLED for this session (last: ...)`. The first 5 errors of the module were logged with stack. | Report them. Off -> on retries. |

A module page on F7 shows "<Module> is not running (<state>)" when its module is off; its settings stay editable.

## Other log lines

| Line | Meaning |
|---|---|
| `[<Module>] job 'X' threw 20 times in 10 s - job DISABLED for this session (last: ...)` | One scheduled loop of the module kept throwing; only that job is off ("(off)" on the Performance page), the rest of the module runs. The first stack traces are above it. Report; off -> on of the module re-registers the job. |
| `core hooks: ... <Target>(NOT PATCHED)[1/0]` | A shared Harmony dispatcher could not be applied (a game update changed the method). The features that subscribed to it do nothing. |
| `[<Module>] started (N patches, M FAILED)` / `[<Module>] patch class ... failed` / `patch of ... failed` | A module-only patch target was not found or refused. The rest of the module works. |
| `[Patches] CONFLICT: A and B both prefix <target> directly` / `PATCH CONFLICTS: n` | Two modules patch the same method directly (a bug: it must go through a Core dispatcher). |
| `[Keys] X and Y both use <key>` / `[Keys] X = F9 is a game key` | Two WW hotkeys share a key, or a WW key collides with the game's F2 (heal) / F9 (hide UI) / F11 (god mode). Rebind in F6. Alt+Q shared by NPC shout and the Patrols merchant stop is intended. |
| `(further repeats of the previous message are suppressed)` | A warning / error was written 5 times; later repeats are dropped until the next scene load. |
| `SaveTypes: Apocapatrol.Crew, Apocapatrol -> WildWasteland.Modules.Patrols.Crew` (VerboseLog) | An old save's component type was mapped to WW - expected on loading saves made with the standalone mods. |
| `SaveLoadGame: isPlay -> SaveGame` (VerboseLog) | SaveBus saw a state change of the game's save FSM. |
| `F7: another editor is open or the game is paused` | F7 refused to open: close the patrol ledger / recorder / Apocasetter window first, or unpause. |
| `[<Module>] migrated ...` | First-start copy of an old setting (see [[Migration-From-Standalone-Mods]]). |
| `[<Module>] could not migrate [section] key from <file>: ...` | An old value could not be parsed into the new entry; the default stays. |

## Common problems

**No body / arms / third person, "bundle" warnings.** The PlayerBody assets are missing: `BepInEx\plugins\WildWasteland\PlayerBody\Models\` (GLB + PNG + the three `apocaplayer_*.bundle`) and `Sounds\Female\`. Copy them from the old `plugins\Apocaplayer\` or the release zip. Changing `AnimationBundle` needs a game restart (a bundle cannot be loaded twice per session).

**Dogs bite without animations.** `NPC\Models\npcai_dogs.bundle` missing (fallback: `plugins\NPCAI\Models\`). The procedural bite is used, as NPCAI did without the bundle.

**No headshot sound / vanilla knife sound on corpses.** `HUD\Sounds\headshot.mp3` / `Guns\Sounds\knifestab.wav` missing (fallbacks: the old GunplayHUD / Gunplay `Sounds\` folders). One warning each.

**Raider cars without paint, no "Witness me!" sound, no War Rig.** `Patrols\Textures\`, `Patrols\Sounds\witness-me.wav`, `Patrols\WarRig\WarRig.glb` + `WarRig_colliders.glb` missing and the old `plugins\Apocapatrol\` / `plugins\WarRig\` folders no longer there for the first-run copy.

**The F7 window has no theme (plain boxes).** `plugins\WildWasteland\theme\game\` and `theme\ledger\` missing (Patrols copies `plugins\Apocapatrol\theme\` on the first run; otherwise take it from an Apocapatrol release).

**A feature runs twice (double damage numbers, two crosshairs, NPCs twitching).** A standalone mod is still loaded and WW's module was *not* off - check the summary; Apocaraider is not detected automatically. ApocalypterAI drives the same NPC actions as the NPC module: use one.

**Double damage numbers with Guns on.** Expected to be impossible: the HUD stays quiet while `Services.Guns` reports (`ExternalReporter`). If it happens, the F7 HUD page shows the current hit source; report it.

**Editor hotkeys do nothing.** They default to None since 0.1.0: open the editor from F7 or bind the key in F6 `[Keys]`. Numpad editors ignore input while the game is paused (F7 open).

**An old save loads without its motorcycles / War Rig / crews.** The Patrols module is off or the standalone DLL conflict kept it off: the ES3 prefab ids are resolved only while it runs. Switch it on and reload. The same save in a game without WW cannot restore those objects at all (documented, same as without the standalone mods).

**Settings I changed in F6 are gone.** Apocasetter writes to `com.denis.apocalypter.wildwasteland.cfg`; `tools.cfg` holds the F7 values. Both live in `BepInEx\config` (`WildWasteland\` subfolder for tools.cfg). Apocasetter's "remove settings" when uninstalling a mod deletes the `WildWasteland\` folder too.

**The game is slow with WW.** See [[Performance]]: F7 -> Debug & performance -> Performance shows which job costs what; `[NPC / Pathfinding] ScaleWithActors`, lower patrol caps, `World traffic` off and DebugMap / overlays off are the first levers.

## Routine console output

From RC32 (0.1.35), Vistas' routine Info/Debug output and PlayMaker's AddEventHandlerComponent diagnostics follow WW global VerboseLog, as do patrol-cache refill readiness messages. Warnings/errors and other mods' logs remain available. Leave VerboseLog off for normal play and enable it to diagnose a reproduction; Vistas' own Overlay/Trace/Probe switches control separate displays/files. Startup messages emitted before WW initializes can still appear. No BepInEx log-level configuration change is required.

## Reporting a problem

Attach: `BepInEx\LogOutput.log` (with `[Debug] VerboseLog` on if the problem repeats), the startup summary, the module states from F7, which standalone mods are still installed, the save slot if it is a save problem, and the WW version from the F7 header.
