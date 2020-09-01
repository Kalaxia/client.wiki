# 0.1.7

**Long name** : 0.1.7-0-gdbda805

## Feature
- Transfer of money
- Transfer of fleet
- The version of the game is shown on the loading screen
- The credits screen display people that worked or are working on the game

## Evolution
- Organisation of shortcut menu
- The contributors of the project are now listed in the credit screen (if I did not forgot anyone)
- Change position of config file : it is now at the root of the directory where the executable is
- Add logging in `%appdata/Godot/app_userdata/Kalaxia/logs%` on Windows
- Reorganization of the option screen

## Fix

- Hangar showing queue of ships in different system
- Ship queue visually stuck at 100% in hangar
- Key binding reassignment not working
- Number of ships in hangar not updating
- Notification flickering

## Technical
- We have now automated the compilation of the Godot executable using a makefile, now more pushing the dev version on itch.io


# 0.1.6-1 (Hot fix)

**Long name** : 0.1.6-1-0-g6e96946

## Fix

- Menu of composition closing all the time

# 0.1.6 (Game speed and size configuration)

**Long name** : 0.1.6-0-g16c3989

## Features

- Game size and speed configuration

## Evolution

- Changed picto of portal
- HUD
  - menu evolution
  - added hint label for key shortcut

## Fix

- unnecessary request to get hangar
- Total point for wining the game not updating properly before gaining points


# 0.1.5 (Building)

**Long name** : 0.1.5-0-gab11965

## Features

- Building construction
- Mining gains
- Blinking shipyard icon if ships are available
- View allied systems buildings

## Evolutions
- Interface colors depending on the played faction
## Fixes

- Memory overflow when computing the construction time of heavy ship commands, which could cause very fast times for big quantities
- Ship assignment issues for an existing ship group
- HUD duplication

# 0.1.4 (Ships)

**Long name** : 0.1.4-0-g4e0a64f

## Features

- Ship production queue
- Ship assignment
- New ships (corvette, frigate, cruiser)
- Loading screen

## Evolutions

- Circular menu for current system tabs
- Removed fleet cost when creating a new one
- Defensive fleets now fight together instead of one by one
- Loading screen at the game start to show initialization steps
- Strategic systems now glow to show themselves
- Faction players can now be placed anywhere on the map at game start

# 0.1.3

**Long name** : 0.1.3-0-ga89cb45

## Features

- Check if an username is already in use

## Evolution

- added blue tint to strategic systems
- Galaxy map generation


## Fix

- Fix ship shortcut that did not work all the time
- Fix zoom on map
- Fix key binding for scores not configurable
- Fix signal when deselecting button for key binding

# 0.1.2 (Strategic systems)

**Long name** : 0.1.2-0-g1694bfd

## Features

- Display of the goals when a new game starts
- Fleet travel time
- Strategic systems generations
- Gain of victory points
- Board of the factions victory points


## Evolutions

- HUD redesign, selected system scaling, alerts
- Galaxy map generation

## Fix

- Fleets are properly updated after a defensive victory
- "Back to the main menu" button no longer crashes the server


# 0.1.1 (Map improvement)

**Long name** : 0.1.1-0-g52053ac

## Features

- Add shortcut to center on selected system (C by default)
- Range of fleet on map
- New galaxy map generation


## Evolution

- System loading with pagination
- the HUD scale with the screen size
- Lobby redesign
- Camera limits on map


## Fix

- HTTP(S) client
- monitor display option not working

# 0.1.0

**Long name** : 0.1.0-0-g135c67d

## Features

- Camera movement on map
- Menu option for key binding
- option saved in config file
- credits screen
- particles on map with paralax
- Stacking audio manager
- Volume option
- tranlations
- Graphical options

## Evolution

- custom HTTP(S) networking
- more intuitive username input
- moving fleet, fleet pin and systems have now a color different between you and your allies
- picto of system and fleet change (one per faction + 1 neutral)
- crown on fleet and system controlled
- moving fleet scale changed
- theming
- The back has now a Data Base

## Fix

- pin superposing
- data remaining in memory after the game finished


# 0.0.5 (Shortcuts)

**Long name** : 0.0.5-0-gf6021d9

## Features

- README
- go back to main menu
- highlight of system in rage
- shortcut for fleet creation and adding ships

## Evolution

- Update the lobby creator when the previous one leaves
- Highlight selected fleet
- Loading bar before game starts

## Fix

- visualisation of travelling fleets in a conquerred system
- fleet that move appear diffrently 


# 0.0.4

**Long name** : 0.0.4-0-gef1faa0

## Evolution

- Factions are return by the API instead of being hard coded inside the client


# 0.0.3 (Combat and ships)

**Long name** : 0.0.3-0-ge7d5f3a

## Features

- adding ships to fleet
- animation fleet sailing
- fleet pin
- basic combat


# 0.0.2 (Basic game)

**Long name** : 0.0.2-0-g0f7df8b

## Features

- Basic map
- Wallet and income
- system selection
- HUD system details

## Evolution

- update lobby name

## Fix

- There has to be at least 2 different faction to launch the game
- player count
- Size of banner in lobby

# 0.0.1 (Lobby)

**Long name** : 0.0.1-0-ge2295d7

## Features

- Authentication
- Web socket communication
- Lobby
- Player counter
- Launch game
