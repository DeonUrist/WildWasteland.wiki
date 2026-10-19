# Keeping the world tidy

Wild Wasteland has two different cleanup choices. They affect different things, so review them separately.

## Abandoned encounter vehicles

The patrol system can remove unclaimed raider vehicles left far behind, together with their crew, loose associated parts and cargo. This limits the accumulation of abandoned encounters. Distance, time and vehicle limits can be adjusted in the advanced patrol settings.

**A vehicle you have sat in is protected from this patrol cleanup.** An untouched encounter wreck is not a permanent storage container. Scavenge what you need before moving far away for a long time.

## Optional cleanup on a successful save

**F3 → SYSTEM → Cleanup on successful save** is **off by default**. If enabled, its choices target non-resource zombie remains and exhausted disposable packs after they have continuously stayed far enough from the player for the chosen time.

Attached cargo, player-custody objects and uncertain references are protected. Unrecognized saved records are preserved. This setting is deliberately narrower than deleting every distant object in the world.

Keep it off if you want the default retention behavior. If you enable it, review the distance and duration first and retain a backup of a world whose abandoned objects you care about.

This save cleanup is independent of autosave retention and backup limits. Those control snapshot history, not objects inside the world. See [Autosaves](Autosaves).
