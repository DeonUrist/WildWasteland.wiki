# Map, compass and exploration

Exploration saving in Wild Wasteland 1.0.10 (MP 0.1.54 / RC18) uses Windows-safe atomic file replacement to address error 1175. Save, overwrite and reload checks remain Testing; existing explored-map files keep their format.

Exploration uncovers the map and identifies the places you visit. The strip compass and map share discovered locations and quest objectives.

## Reveal the wasteland

Travelling reveals nearby terrain through fog of war. With the 1.0.1 correction, unexplored terrain is fully hidden by default, with a soft reveal edge; your discovered areas and deliberately customized opacity are retained. Exploration is remembered across saves, and continues to be recorded while the fog display is hidden. Unexplored ordinary location symbols are hidden; quest flags remain visible.

Approach a location to discover its real icon and details, or inspect it with binoculars. Visits within about **100 metres** count as discovery. A cleared raider camp can change from red to white once its cleared state is known.

## Scout from high ground

Climbing above the surrounding terrain extends exploration by up to **three times**, with the ordinary radial reveal capped at **4 km** before optic bonuses. Location and traffic compass range can grow from 1 km to **3 km**. Visible places and live groups can be identified when they are in view with a clear sight line. A ridge still blocks observation of what is behind it.

This makes a hilltop or other elevated viewpoint useful before choosing your route. You do not need an additional world-generation mod for this scouting feature.

## Choose how much information to show

Under **F3 → WORLD**, configure these independently:

| Choice | What it controls |
| --- | --- |
| Patrols on compass | Moving encounter information on the strip compass. |
| Locations on compass | Nearby places, normally within 1 km, extended by high-ground scouting. |
| Map markers | Place icons and details on the map. |
| World traffic markers | Moving groups on the map. |
| Map Routes | Traffic route information. |
| Weather storm areas on map | Moving storm areas. |

**Off** hides the chosen information. **Ambiguous** limits details until discovered or identified. **On** allows the fuller display, still subject to relevant exploration and visibility rules. Turning one choice on does not turn all the others on.

Use the game's map binding to open the map. The fog-of-war switch is under **Debug → CleanHUD → Map fog of war** in 1.0. HUD controls overall compass visibility and interface scale.

Route segments and encounter markers respect unexplored fog. Binoculars can identify a current traffic group so its moving name and color are shown while that group exists; they do not permanently identify every future group of the same kind. See [Binoculars and scouting](Binoculars-And-Scouting).

Detailed vehicle-group colors are yellow for merchants, green for Coyotes, red for hostile patrols and orange for other convoys. Ambiguous traffic keeps a white vehicle symbol and distance until more detail is available. Foot travellers use moving map information rather than vehicle-style compass icons or route lines.
