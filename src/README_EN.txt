PDA Notification Sounds 1.0.3 by Expand
For S.T.A.L.K.E.R. Anomaly / G.A.M.M.A.

WHAT IT DOES
Lets you pick the sound of each type of PDA notification, turn it off, or make it
quieter or louder. The notifications themselves are not changed.

Types: new task, task completed, task failed, task updated, story radio messages,
tips, rank and reputation, achievements, stash coordinates, Zone news, NPC
messages, SOS and faction reports, random news, network lost / back, map discoveries, receiver and
device beeps, other PDA sounds from mods.

SETTINGS (MCM -> PDA Notification Sounds)
- General: master switch, debug log.
- Per type: Sound (Default, Off, one of 11 PDA sounds of the game, Custom 1-15)
  and Volume (0-150 %, 100 = unchanged), and a "Play sample" button that plays
  the sound with the values on screen, before you apply them.
Changes apply at once. Everything is "Default, 100 %" at first, so the game sounds
as before until you change something. Works without MCM too (then nothing changes).

YOUR OWN SOUNDS
Put .ogg files (Ogg Vorbis, mono) here:
  gamedata\sounds\pda_notif_sounds\custom_1.ogg ... custom_15.ogg
(with MO2: inside this mod's folder or a new mod), then pick "Custom 1-15" in MCM.
If a file is missing, the game's own sound plays and one line goes to the log.

COMPATIBILITY
- Replaces no game or GAMMA files; hooks the game's notification functions.
- Works with GAMMA's Dynamic News Manager Fixes, Tasks QoL Pack, Descriptive Stash
  Coordinates, Tasks Guide Spot, WearableDevices, PDA Taskboard Redesign, DOGMA.
- Mods that replace the PDA sound files (e.g. pda_vibrate) still apply to
  "Default" and to the built-in sound choices.
- A few mod sounds are played in a way this mod can't catch (e.g. the artefact
  cash-back message); they stay unchanged.
- Revival System by Expand (optional): while it hides the PDA news, this mod
  plays no PDA sounds either.
- Safe to install or remove in the middle of a playthrough (no save data).

VERSION HISTORY
1.0.3 - Delayed news respects the master switch. Customized PDA themes use the
        stock sound slot and cooldown. The Other PDA sounds hint names defense chatter.
1.0.2 - 15 slots for your own sounds (Custom 1-15) instead of 4.
1.0.1 - PDA sounds stay silent while Revival System by Expand hides the news
        (player knocked down, "Hide news after waking").
1.0.0 - first public release (same features as the 0.1.0 test build).
0.1.0 - first version.
