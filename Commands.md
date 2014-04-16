# Commands {#commands}
[TOC]

# BWAPI Commands {#cmd-bwapi}
The following commands were established by BWAPI and are not a part of the original game.

## Release Commands {#cmd-release}
This list contains commands that are available in both `RELEASE` and `DEBUG` modes.

| Command       | Description
|:--------------|:-----
| `/leave`      | Leaves the game.
| `/speed #`    | Sets the game speed to the number specified, 0 being fastest. Blank will reset the speed.
| `/fs #`       | Sets the frame skip to the number specified. Blank will reset the frame skip value to 1.
| `/cheats`     | Enters several cheat codes.
| `/restart`    | Restarts the game.
| `/nogui`      | Toggles the display of Starcraft's Graphical User Interface (GUI).
| `/wmode`      | Toggles the display between windowed mode and fullscreen mode.
| `/grid`       | Toggles the display of the tile grid.
| `/record`     | Begins video recording. Should only use in BWAPI windowed mode.
| `/stoprecord` | Stops video recording.

## Debug Commands {#cmd-debug}
This list contains commands that are only available in `DEBUG` mode.

| Command      | Description
|:-------------|:-----
| `/latency`   | A test that displays results from the latency commands.
| `/dlgdebug`  | A test for the BW::Dialog class usage.
| `/pathdebug` | Toggles debugging of BW-level pathfinding.
| `/unitdebug` | Toggles debugging of BW-level unit data.
| `/test`      | Used for quickly testing various temporary things.
| `/resize`    | Sets the unfinished resolution hack display resolution to 1024x768.
| `/hud`       | Toggles the display of the HUD (minimap/buttons/stats GUI).


## Hotkeys {#hotkeys}
| Hotkey        | Description
|:--------------|:-----
| `ALT + ENTER` | Toggles the display between windowed mode and fullscreen mode.
| `ALT`         | When held down, it will prevent the cursor from leaving the game window. This is only available in Windowed Mode.
| `CTRL`        | When held down while resizing the window in Windowed Mode, it will maintain its original aspect ratio of 4:3.


# StarCraft Commands {#cmd-starcraft}
The following commands are a part of the original game StarCraft: BroodWar and are left unchanged by BWAPI.

## Cheat Codes {#cheats}
This list contains cheat codes that were already part of StarCraft. They can only be used in Single Player games. The 'player' refers to the only human player in single player games.

| Command                       | Description
|:------------------------------|:--------
| `power overwhelming`          | All non-player attacks deal 0 damage.
| `show me the money`           | Gives the player 10000 minerals and 10000 vespene gas.
| `operation cwal`              | All units and structures build times are significantly reduced. Upgrade and research times become 0.
| `the gathering`               | All abilities cost no energy.
| `game over man`               | Ends the game with Defeat.
| `staying alive`               | Prevents the game from ending.
| `there is no cow level`       | Ends the game with Victory.
| `whats mine is mine`          | Gives the player 500 minerals.
| `breathe deep`                | Gives the player 500 gas.
| `something for nothing`       | Increases the level of all upgrades for the player by 1.
| `black sheep wall`            | Provides the player with full vision of the entire map.
| `medieval man`                | All abilities are enabled, despite not being researched.
| `modify the phase variance`   | Removes the technology tree restrictions on units and structures for all players.
| `war aint what it used to be` | Disables the fog of war.
| `food for thought`            | All players can exceed their maximum supply.
| `ophelia`                     | Allows the player to start a specific campaign map immediately. After entering this command, type the campaign id, i.e. `xprotoss1`, `terran2`, etc.
| `radio free zerg`             | Plays the hidden Zerg song. Must play as the Zerg in BroodWar.

## Replay Commands {#cmd-replay}
The following commands only work when watching a replay. The show commands enable a leaderboard that shows a given statistic for every player in the game.

| Command                        | Description
|:-------------------------------|:----------
| `/replay show kills`           | Shows the number of kills.
| `/replay show razings`         | Shows the number of razings.
| `/replay show slaughter`       | Shows the slaughter leaderboard.
| `/replay show resources`       | Shows the resources.
| `/replay show minerals`        | Shows the amount of minerals.
| `/replay show gas`             | Shows the amount of gas.
| `/replay show score`           | Shows the total score.
| `/replay show score units`     | Shows the units score.
| `/replay show score buildings` | Shows the buildings score.
| `/replay show score kills`     | Shows the kill score.
| `/replay show score razings`   | Shows the razings score.
| `/replay show score user`      | Shows the custom score.
| `/replay hide`                 | Hides the leaderboard.

## Command Line Options {#cmd-cmdline}
The following commands can be passed to StarCraft: BroodWar via command-line.
In addition to these, any cheat codes, specifically the `ophelia` level skipping code, can also be passed to the command line.

| Command     | Description
|:------------|:----------
| `ddemulate` | Uses an alternative DirectDraw method which fixes drawing issues in some versions of Windows.
| `nosound`   | Disables the sound engine.
