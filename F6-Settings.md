# F6 Settings

Open **F6 → Wild Wasteland** in Apocasetter. This page has two visible controls; module settings are in the internal SETTINGS menu ([[F7-Tool-Window]]).

| Setting | RC1 default | Meaning |
|---|---|---|
| `[Keys] In-Game Settings Button` | F3 | Opens the internal SETTINGS menu. Click to rebind in Apocasetter. |
| `[General] Enable Debug` | false | Shows Debug, including editors and diagnostics, in SETTINGS. |
| `[General] Apocasetter` | true | Lists Wild Wasteland in Apocasetter; this opt-in is hidden. |

File: `BepInEx\config\com.denis.apocalypter.wildwasteland.cfg`. Old module/key sections can remain as migration orphans; they are not active F6 controls. Internal gameplay values, module switches and hotkeys live in `config\WildWasteland\settings.cfg`; technical values live in `tools.cfg`.

The [RC1 defaults audit](https://github.com/DeonUrist/WildWasteland/blob/v0.1.4/docs/defaults-rc1.md) records all 691 bound settings. Existing values are preserved on upgrade. Toggle aiming stays off by default as explicitly requested.
