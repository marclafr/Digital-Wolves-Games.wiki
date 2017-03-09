# User Interface Document

## Index
1. [Introduction](#introduction)
2. [Game Menu UI](#game-menu-ui)
 1. [Main menu](#main-menu)
 2. [End Game menu](#end-game-menu)
3. [In-Game UI](#in-game-ui)
 1. [Top HUD](#top-hud)
 2. [Down HUD](#down-hud)
 3. [Some In-Game Info](#some-in-game-info)
4. [Flow chart and workflows](#flow-chart-and-workflows)
 1. [UI Flow chart](#ui-flow-chart)
 2. [Workflows](#workflows)
5. [Art Sheet](#art-sheet)
 1. [Main Menu](#main-menu)
 2. [HUD](#hud)
 3. [Fonts](#fonts)

## Introduction

This document provides the User Interface structure which will contain Age of Empires: Defenders going through the Main menu and In-Game menu. The diferents elements from the original game Age of Empires are explained in the document.

[Return to Index](#index)

## Game Menu UI

### Main Menu
![Main menu](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/main_menu.jpg?raw=true)

The main menu contains the next elements:

- Single Player: start a game with preconfigurations by player. Only Standard Game button we will use.
![Single Player Menu](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/single_player.jpg?raw=true)
![Peparing a Stadard Game](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/preparing_game.jpg?raw=true)
 - Tree tech: standard game contains a button that provides access to a tree tech little different from original game.
![Tree tech button](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/tree_tech_button.jpg?raw=true)
![Tree tech from original game](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/tree_tech.jpg?raw=true)
- Options: Some options will add according to game development.
![Options in main menu](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/options.jpg?raw=true)
 - Hotkeys: options contains a button that provides access to the hotkeys that we will use, only info.
![Hotkeys](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/hotkeys.jpg?raw=true)
- History: contains a little history about the game.
![history](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/history.jpg?raw=true)
- Info: the big flag is a button that provides access to some info about the team.
![info](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/info.jpg?raw=true)
- Trophies: some achievements for player.

![tropyes](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/Art%20Sheet/trophy.png?raw=true)

- Exit: Quit the application.

[Return to Index](#index)

### End Game Menu
When the player finishes the game, appears the score module. These module contains the final score of player and two buttons, one to exit at main menu and the other one start a new game with the same configurations.
![score](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/achivements-score.jpg?raw=true)

[Return to Index](#index)

## In-Game Menu
![first view in-game](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/in-game_first_view.jpg?raw=true)

[Return to Index](#index)

### Top HUD
![top hud](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/top_hud.jpg?raw=true)

The top hud contains:

1. Resource info: the resources recolected.
![resource info](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/top_hud-resouce_info.png?raw=true)

2. Round/Time left: in original game shows the actual age in game, but we will change to the time remaining and round.
![center](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/top_hud-center.jpg?raw=true)

3. Menus in-game: only we will use two buttons, stop the game when the player interacts with these menus.
![menus in-game](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/top_hud-menu.png?raw=true)
 
 1. Objectives: the first button, info of the actual game.
![objectives](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/objectives.jpg?raw=true)
 2. Menu in-game: last button, provides some options.

![menu in-game](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/menu_in-game.jpg?raw=true)
  1. Quit Current Game.
  2. Options: we can change some values.
  3. Restart: restart the current game.
  4. Cancel: return at the current game.

[Return to Index](#index)

### Down HUD
![down hud](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/down_hud.jpg?raw=true)
The first square shows the actions which can do with an unit or structure and the biggest square shows the info of selection. Some examples:
- Military unit selected:

![military unit](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/military_unit.jpg?raw=true)

- Structure selected: shows the upgrades and possible creations. When a structure is upgrading, it can't create a unit or select another upgrade for queue. We can queue a unit.

![structure](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/structure.jpg?raw=true)

-Unit creation:

![structure unit creation](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/unit_creation.jpg?raw=true)

-Upgrading:

![structure upgrading](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/while_updrading.jpg?raw=true)

The last square is the minimap, it can provide some info of the map.

![minimap](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/down_hud-minimap.jpg?raw=true)

The top left of minimap contains a button that activate or desactivate the description of some elements. It will show the resources of structures, units or upgrades.
![turn on/of descritions](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/turn_on-of_descriptions.jpg?raw=true)

![descritions](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/mini_description.jpg?raw=true)

[Return to Index](#index)

### Some In-Game Info
- A non unit selection: appears a white line square at the selection with a green bar(shows life).

![not unit selected](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/not_unit_selected.jpg?raw=true)

- An unit selection: appears a white line circle at the selection with a green bar(shows life).

![unit selected](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/unit_selected.jpg?raw=true)

- Building: shows when the player can build or not.

-Can build:

![building avaible](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/building_avaible.jpg?raw=true)

-Can't build: the structure is colored in red.

![building unavaible](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/building_unavaible.jpg?raw=true)

- Walls: shows where will build the wall. If the x and y distance is the same, the wall is diagonal.

![wall constructuion](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/wall_construction.jpg?raw=true)

- End Game: when the game finishes, the game pauses and the player can move around the map. At the top shows the instructions to the player for exit the game. "Game over. Click Menu, then Quit Current Game to exit."

![end game](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/end_game.jpg?raw=true)

[Return to Index](#index)

## Flow chart and workflows

### UI Flow chart
The main loop of user interface.

![flow chart](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/UI%20flow%20chart%20and%20workflows/UI%20Flow%20chart.png?raw=true)

[Return to Index](#index)

### Workflows

#### Legend of workflows
![legend workflows](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/UI%20flow%20chart%20and%20workflows/legend%20work%20flow.png?raw=true)

#### Main Menu
![main menu workflow](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/UI%20flow%20chart%20and%20workflows/Main%20Menu%20workflow.png?raw=true)

#### Standard Game
![standard game workflow](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/UI%20flow%20chart%20and%20workflows/Standard%20Game%20workflow.png?raw=true)

#### HUD (In-Game)
![HUD workflow](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/UI%20flow%20chart%20and%20workflows/HUD%20workflow.png?raw=true)

[Return to Index](#index)

## Art Sheet

### Main Menu

![Main Menu Sheet](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/Art%20Sheet/Main%20menu.png?raw=true)

Button:

![Button Sheet](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/Art%20Sheet/button.png?raw=true)

[Return to Index](#index)

### HUD

![HUD Sheet](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/Art%20Sheet/HUD.png?raw=true)

[Return to Index](#index)

### Fonts

- Lucida Blackletter:

![Lucida Blackletter Sheet](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/Art%20Sheet/Lucida%20Blackletter.png?raw=true)

- Lucida Black Italic:

![Lucida Black ItalicSheet](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/Art%20Sheet/Lucida%20Black%20Italic.png?raw=true)

- Lucida MT Italic:

![Lucida MT ItalicSheet](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/UI_document/Art%20Sheet/Lucida%20MT%20Italic.png?raw=true)

[Return to Index](#index)