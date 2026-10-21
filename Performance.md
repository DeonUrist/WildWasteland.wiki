# Performance options

Use **F3 → Performance** for optional optimizations and measurements. The available preset names are **PERFORMANCE, BALANCED, VISUALS and VANILLA**.

**VANILLA** is the fresh default. It leaves the optional preset-controlled optimizations at their native behavior. Existing installations retain their saved choice.

## Tune for your world

Try a preset in an area you actually play and judge both responsiveness and appearance. Settings that help a crowded road battle may have little effect in an empty stretch of desert.

Encounter population and group size can also be reduced in the advanced patrol settings. Those choices change the amount of traffic you meet, so treat them as gameplay preferences as well as possible performance adjustments.

Detailed measurement and individual optimization controls are available in Debug/Developer when enabled. They are intended for investigation and tuning; normal play does not require them.

Performance features are experimental. The existence of measurements or a successful build does not guarantee a particular frame-rate improvement on your PC. Compare the same area, weather and mod setup before deciding whether a change helped.

For display choices see [HUD and menus](HUD-And-Menus). For unwanted accumulation of encounter wrecks see [World cleanup](World-Cleanup).

## Optional model detail

From 1.0.8, Performance no longer skips native IK updates based on distance or visibility. This avoids interfering with IK-driven creatures such as Juggernaut. The separate off-screen animator-culling option remains available.

Generated model-detail packs can simplify distant meshes. They are a separate optional installation; use the generator and instructions in the source repository to prepare a pack for your game assets. The release ZIP does not include one.

With this feature enabled, zooming restores original model detail, and normal distance transitions occur farther away by default. Town walls retain simpler distant panels. Fog, camera visibility and world streaming still limit what you can see. More original detail while zoomed can increase rendering cost.
