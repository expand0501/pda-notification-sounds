# Changelog - PDA Notification Sounds by Expand

- 1.0.3: Delayed news uses the master switch at playback. Customized themes share the game's actor sound slot and cooldown. The Other PDA sounds hint now names defense chatter.
- 1.0.2: 15 slots for your own sounds (`custom_1.ogg` ... `custom_15.ogg`, MCM "Custom 1-15") instead of 4.
- 1.0.1: PDA sounds played by this mod (custom choices, changed volume, Zone news) stay silent while Revival
  System by Expand hides the news (player knocked down, its "Hide news after waking" time). Detected at runtime
  (`aaa_revival_system.pda_muted()`, Revival System 0.6.11+), not required.
- 1.0.0: first public release, same features as 0.1.0 (tested in game).
- 0.1.0: first version. MCM sound choice (default, off, 11 game PDA sounds, 4 custom slots) and volume for 17 types
  of PDA notifications: tasks (new, completed, failed, updated), story radio messages, tips, rank/reputation,
  achievements, stash coordinates, Zone news (news, NPC messages, SOS/faction reports, random news, network lost/back), map
  discoveries, receiver/device beeps, other PDA sounds. "Play sample" button per type (uses the
  values on screen before Apply). Master switch, debug log.
