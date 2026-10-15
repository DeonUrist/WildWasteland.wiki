# Survival Module

| Field | Value |
|---|---|
| Module | Survival |
| Framework | - |
| Status | Testing |
| F6 toggle | `[Survival] Enabled` in settings.cfg |
| F7 tools | Debug → Switches → Survival; Developer |
| Source | Stew Pot 0.1.1, fd48061 |
| Since | 0.1.26 |

## What it does

Integrates [[Stew-Pot]] for filling, drinking, cooking and spoilage, using the original prefab ID and native save fields. Optional Apocaspawner adds Camp & Farming → Stew Pot. Standalone Stew Pot is a replacement: Apocasetter queues its disable and WW requests a restart before taking over.

## Settings and assets

The module switch is in F3 Modules/settings.cfg. Debug exposes logging and Allow stew pot spilling (default off); fine tuning stays in tools.cfg. Models, textures and boiling audio live in `plugins/WildWasteland/Survival/Models` and `Sounds`. Existing custom files are preserved; missing files migrate from the standalone before embedded defaults extract.

## Saves

Prefab ID 7392481500621300201 and original native save fields are unchanged. No mod component, new sidecar or save-format conversion is added. Verify existing standalone pots, save/reload and module off/on in game before treating this port as verified.
