# Release Process

How a Wild Wasteland build gets from the repo into Denis's game and into a release. Repo rules: `AGENTS.md` sections 7-9 and 11. Releases only when Denis asks.

## 1. Build

On Denis's Windows PC use `dotnet build WildWasteland.csproj -c Release -p:Deploy=true` with the game closed. Verification is a successful compile with zero errors and matching built/installed DLL MD5. Denis performs all in-game testing; do not launch or automate the game, run a harness, install a compiler or use WSL/mono here. The following commands are only for Claude cloud sessions.

```
apt-get update && apt-get install -y mono-mcs mono-runtime
# stage <game>\Apocalypter_Data\Managed\*.dll and <game>\BepInEx\core\*.dll
MANAGED=/path/Managed BEPCORE=/path/core sh build.sh /path/out          # /path/out/WildWasteland.dll, zero errors
MANAGED=... BEPCORE=... sh tools/config-harness/run.sh /path/out /path/old-BepInEx-config   # config + migration check
```
Windows alternative: `dotnet build WildWasteland.csproj` (`-p:Deploy=true` copies into the game; game closed). The version is `Plugin.VERSION` (plain `x.y.z`; a suffix like `-beta` makes BepInEx skip the plugin).

## 2. Deploy to Denis's game

1. Stage the DLL under a unique name per build (`WildWasteland_0.1.0a.dll`; same-name transfers have delivered stale bytes), game closed (Task Manager; Steam re-focuses a lingering process), copy to `BepInEx\plugins\WildWasteland\WildWasteland.dll`, compare md5.
2. Assets in `BepInEx\plugins\WildWasteland\` (`theme\`, `PlayerBody\`, `NPC\`, `Guns\`, `HUD\`, `Patrols\`) - not in git; from the old plugin folders or the previous zip. The absorbed standalone plugins live in `BepInEx\disabled-by-WildWasteland\` (moved, not deleted) so the conflict check passes; their cfg files stay for the first-run migration.
3. Launch; in `BepInEx\LogOutput.log`: `Loading [Wild Wasteland x.y.z]`, `[<Module>] started (N patches)` x5, the summary with every module `on`, no `(NOT PATCHED)`, no `PATCH CONFLICTS`, no `job DISABLED` / `module DISABLED` lines.
4. Run `verification/README.md`: A (load), B (menus: F6 page, F7 window, every editor opens), C (lifecycle: save / load round trips, runtime off -> on per module, old save with bikes / War Rig / crews restored, WW save without WW), D (world: origin shift, far travel, car / camera), E (performance: ModProfiler + F7 Performance page on S1-S5, numbers into `docs/perf-log.md`).
5. Remove ApocaFsmInspector from plugins when done debugging.

## 3. Release

1. Zip that unpacks into `BepInEx\plugins`: `WildWasteland\WildWasteland.dll`, `theme\`, the `<Module>\` asset folders, README. Tag `v<version>` == `[BepInPlugin]` version. Zips go to `V:\Repos\Apocalypter\_releases\`.
2. GitHub release: create the prerelease and upload the complete ZIP through `gh release upload` (working since 2026-10-15). Verify the uploaded asset's SHA256 against the local ZIP. Keep experimental features Testing.
3. Only after Denis declares a build verified, update Apocasetter-Index: `mods/com.denis.apocalypter.wildwasteland.json` with `pluginFolder: "WildWasteland"`, `replaces` listing absorbed standalones and `optional` listing host mods; later mark absorbed mods `deprecated` with `replacedBy`. Experimental prereleases do not trigger an index update.
4. README states which standalone mods it replaces.

## 4. Wiki

The wiki source is the separate repo `V:\Repos\Apocalypter\WildWastelandWiki` (exact spelling), pushed as the GitHub wiki of the WW repo. GitHub wikis flatten folders: every file name is unique and links are `[[Page-Name]]` / `[text](Page-Name)` without folders or `.md`.

Per release:
1. Update the feature pages: `Status` (Backlog / Working on / Testing / Verified / Done - the GitHub project columns; 0.1.0 ported features are `Testing` until Denis verified them), `Since` for new features, settings tables for changed defaults.
2. New module: `Modules/<Id>/<Id>-Module.md` + one page per feature with the metadata table (`docs/WIKI-FORMAT.md`). New candidate: an entry in [[Backlog-Candidates]].
3. `python3 tools/wiki-index.py <wiki folder>` (in the WW repo, no dependencies) regenerates `Home.md`, `_Sidebar.md`, `Feature-Status.md` and `features.json` from the metadata tables. It fails on an unknown status, a duplicate file name or a link to a missing page. Never edit the generated files by hand.
4. Commit and push the wiki repo; `features.json` is the export for the project board (title, page, module, framework, status, f6, f7, since).

## 5. Carrying fixes from the standalone mods

`docs/modules.md` records the commit each module was taken from (gunplay `006d690`, gunplayhud `a8f94cf`, npcai `5d3871e` + 1.9.15 tree, Apocaplayer `ba17d32`, Apocapatrol `ed0c422` + 2.14.4 tree, WarRig `89419ea`). A later fix in a standalone repo is diffed against that commit and applied to the module (same class names, so diffs apply almost verbatim; namespaces, `Plugin.X` -> `<X>Module.X`, logging and config calls differ). Record the new source commit in `docs/modules.md`.
