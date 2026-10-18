# Native quests and followers

| Field | Value |
|---|---|
| Module | Quests |
| Framework | Gameplay |
| Status | Testing |
| F6 toggle | [Quests] Enabled; generated quests; hiring; voices |
| F7 tools | Quests & hiring; Modules; Performance |
| Source | Apocalypter Quests 1.8.2 |
| Since | 0.1.36 RC33 |

Aim at a friendly living human within 4 metres and press F (rebindable) to ask for work, turn in jobs or hire. J opens the unpaused journal; Delete dismisses a follower. CleanHUD styles dialogue, journal, tracker and notifications; native fallback windows remain usable with Clean HUD off.

Player `You:` prefixes follow the UI accent; NPC prefixes and the dialogue heading are gray, with white body text. This presentation also applies to optional Talk conversations.

Quest objectives and returns use flags with matching stable tracker colors. Empty delivery destinations require a ready camp, fresh scan and 15 active-play seconds before return-goods recovery. Unknown/unloaded/spawning camps are not empty. Hires retain walking/combat/reload and passenger behavior through typed WW services. Seated crew cannot be hired; current/former crew do not offer new jobs, while existing turn-ins remain available.

Save-and-quit, normal saves, autosaves, two-slot isolation, old AQ1 import, runtime off/on, cursor restoration, voices and optional Talk all require Denis's acceptance. Check log lines [Quests] Native Quests 1.8.2 ready and [Quests] World ready. Full steps are in the repository's notes/port-Quests.md. No measured performance claim.

## Conversation input and voice policy (0.1.39 RC36, Testing)

Open quest conversations hold the player view still while the mouse interacts with the dialogue. Closing restores mouse look without accumulated turning. This applies to CleanHUD and fallback windows, including with PlayerBody off.

Authored quest voicelines are temporarily silent while recordings are incomplete. Text, choices, rewards, recordings and saved voice settings remain intact; other game sounds and optional Talk's own audio retain their behavior. No new config or save format. Startup confirms `[Quests] Conversation mouse-look guard installed.` and `[Quests] Quest voicelines temporarily disabled (recording set incomplete).` Test dialogue open/close, CleanHUD/PlayerBody off and save/load; status stays Testing.
