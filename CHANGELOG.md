# Changelog

Changes to dedicated server config and remote commands, by game version.

## 0.35

### Server config
- Added `StaffListPaths`: staff list files that set a player's permission level and server tag when they join. See [StaffListPaths](./DedicatedServerGuide.md#stafflistpaths)
- Enums in server config can use names instead of numbers (e.g. `RotationType`)
- Missing or `null` list paths in config are treated as empty
- Added Tacview settings: `EnableTacviewRecording` and `TacviewExportPath`
- Added `IdleBypass`, to stop the server unloading the mission or going idle when no players are connected
- Default max mission time is now 2 hours
- Added Cold Front to the default mission rotation

### Remote commands
- New `stafflist-reload` command: reloads the staff list and updates players in the match
- `reload-config` also reloads the staff list
- New `immunelist-clear` command: clears the error kick immune list
- `get-player-list` now includes `playerIndex` and `serverTag`
- Server commands show the player index, and `#index` can be used in place of a player in chat command arguments
- New Tacview commands: `get-tacview-status`, `start-tacview`, `stop-tacview`

### In game
- Server tag is always shown in chat and leaderboard (the player setting to hide it has been removed)

### Fixes
- Fixed decimal numbers in server commands (e.g. `set-time-remaining`) being parsed wrong on PCs that use `,` for decimals
