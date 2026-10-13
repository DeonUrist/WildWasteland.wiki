# Crosshair Styles

| Field | Value |
|---|---|
| Module | HUD |
| Framework | Crosshair |
| Status | Testing |
| F6 toggle | `[HUD] Crosshair` |
| F7 tools | Weapons & HUD → HUD |
| Source | Gunplay HUD 1.2.2 (CrosshairController.cs, CrosshairMigration.cs) |
| Since | 0.1.0 |

## What it does
Changes the look of the game's weapon crosshair: hidden, vanilla, two horizontal lines, or a small dot (half the vanilla size). Only the graphic and size change; the game still decides when the crosshair is visible (weapon drawn, aiming down sights), so it appears and disappears exactly as before.

## How to use
Pick a style with `[HUD] Crosshair` in F6. The change applies at once.

## Settings
| Where | Setting | Default | Meaning |
|---|---|---|---|
| F6 | `[HUD] Crosshair` | 1 | 0 = none, 1 = vanilla, 2 = two horizontal lines, 3 = dot. |
| F7 | `[HUD / Crosshair] DotScale` | 0.5 | Size of style 3 relative to the vanilla crosshair. |
| F7 | `[HUD / Crosshair] SearchSeconds` | 1 | How often the game's crosshair UI is looked for while it is missing (menus, loading). |

## Notes
- Textures: `plugins\WildWasteland\HUD\Textures\crosshair_lines.png` / `crosshair_dot.png` if present, else the copies built into the DLL.
- The module writes the crosshair's scale and sprite only when they need to change and restores the vanilla sprite and scale on scene load and when the module is turned off.
- Another mod that re-skins `Canvas/MouseCrosshair` (e.g. a HUD replacer) can conflict.
- Old `TurnOffCrosshair = true` (Gunplay HUD before 1.1.0 / Apocaraider) is migrated to `Crosshair = 0`.
