# Configuration {#config}
[TOC]

The configuration file `bwapi.ini` found under `Starcraft/bwapi-data/` can be used to configure various options in BWAPI.

# Configuration Settings {#config-main}
## ai {#config-ai}
Contains settings for loading a user's AI module or tournament module.
### ai {#config-ai-ai}
### ai_dbg {#config-ai-aidbg}
### tournament {#config-ai-tournament}

## auto_menu {#config-auto-menu}
Contains settings pertaining to automatic menu navigation and automation.

### auto_menu {#config-auto-auto}
Value | Description
------|------------
OFF | Disables menu automation.
SINGLE_PLAYER | Automates the navigation to a single-player game.
LAN | Automates the navigation to a specific multi-player mode chosen by the `lan_mode` option.
BATTLE_NET | Automates the navigation to Battle.net. Beyond that this feature is non-functional.

### pause_dbg {#config-auto-pausedbg}
Value | Description
------|------------
ON  | 
OFF | 

### lan_mode {#config-auto-lanmode}

### auto_restart {#config-auto-restart}
Value | Description
------|------------
ON  | 
OFF | 

### map {#config-auto-map}

### game {#config-auto-game}

### mapiteration {#config-auto-mapiteration}
Value | Description
------|------------
RANDOM  | 
SEQUENCE | 

### race {#config-auto-race}
Value | Description
------|------------
Terran  | 
Protoss | 
Zerg |
Random |

### enemy_count {#config-auto-enemycount}

### enemy_race {#config-auto-enemyrace}
Value | Description
------|------------
Terran  | 
Protoss | 
Zerg |
Random |
RandomTP |
RandomTZ |
RandomPZ |

### enemy_race_# {#config-auto-enemyraceno}
Can be any one of the values from `enemy_race`, along with one additional value.

Value | Description
------|------------
Default |

### game_type {#config-auto-gametype}


### save_replay {#config-auto-savereplay}

### wait_for_min_players {#config-auto-waitmin}

### wait_for_max_players {#config-auto-waitmax}

### wait_for_time {#config-auto-waittime}

## config {#config-config}
Contains settings associated with BWAPI functionality.

### holiday {#config-holiday}
Value | Description
------|------------
ON  | 
OFF | 

### shared_memory {#config-sharedmem}
Value | Description
------|------------
ON  | 
OFF | 

## window {#config-window}
Settings for BWAPI's windowed mode hack.

### windowed {#config-window-on}
Value | Description
------|------------
ON  | 
OFF | 

### Window settings {#config-window-other}
The left, top, width, and height settings can be changed directly by the user and these values will be overwritten.

## starcraft {#config-starcraft}
Settings that alter the behaviour of Starcraft.

### sound {#config-sc-sound}
Value | Description
------|------------
ON  | 
OFF | 

### screenshots {#config-sc-screenshot}
Value | Description
------|------------
gif | 
pcx | 
tga |
bmp |

### seed_override {#config-sc-seed}
