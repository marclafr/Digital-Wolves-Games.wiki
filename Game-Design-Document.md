# Game Design Document

## Index

1. [Overview](#overview)
2. [Objectives](#objectives)
3. [History](#history)
4. [Game Pilars](#game-pilars)
 1.   [Buildings](#buildings)
 2.   [Units](#units)
 3.   [Resource management](#resource-management)
 4.   [Investigations](#investigations)
5. [Map](#map)
 1.   [Minimap](#minimap)
6. [Tutorial](#tutorial)
7. [Activity Loops Flow Chart](#activity-loops-flow-chart)
8. [Waves](#waves)
9. [Controls](#controls)
10. [Trophies](#trophies)


## Overview

In this game, being the commander from one of your civilization outpost, this land is quite new and unexplored to your empire. One day the people from this land started attacking you, you send a report to your king as you predict you will need some reinforcements, but those will take some time to get here. Defend your position meanwhile!

You will be able to collect and use different resources in order to build defensive buildings, train soldiers or do different investigations to improve all those.

You will need a solid strategy to survive those attacks before the reinforcements come.

Will you be able to survive?

Show them they can't mess with you!

[Return to Index](#index)

## Objectives

The objective of the game is to defend your city until the reinforcements come.

The player will win once the time counter is over (30 minutes) and will lose if the enemy destroys the wall to the city.

[Return to Index](#index)

## History

It is the year 1484; a new civilization emerged thanks to the union of some of the most powerful civilizations from that time. Thanks to this and the lack of war, there has been some technological advances and new knowledge. In order to explore the world, you, a commander of its military, have been sent to explore a new unexplored and unknown zone of the world.

The time has passed, your camp has grown enough to disconcert the other civilizations that live there, and one day they decide to attack you. Fortunately you found out before the first attack, and you are able to send a report to your king as you predict you will need some reinforcements, but those will take some time to get here, meanwhile you'll have to manage alone. Your camp is really well placed to defend, if you can handle your enemies until the reinforcements get here, they won't stand a chance.

[Return to Index](#index)

## Game Pilars

### Buildings

In this part we explain the different buildings, what each of them do, its costs, and other important information.

#### How to build

In the bottom zone there are the images of all available  buildings you can build, by clicking any of them (only possible if you have enough resources to build it) and moving the mouse into the map, a image of the build will appear in the position you are about to build (position of the mouse). If it is shown like it was already build, it means you can build it in that position, if it appears with a red color like the following image, it means you can't build it in that position.

![Can't build Img](https://s7.postimg.org/4k4pznqyj/Cantbuildimg.png)

In case you are able to build in that place, by left clicking with the mouse it will start building, after some time the edification will be completed.

#### Towers

The main buildings in order to defend your city. You can build 2  base towers: Tower and Bombard Tower.

The Towers and its upgrades are faster to build and less expensive, but only attack one objective.

On the other hand, the Bombard Towers and its upgrades are more expensive and take a bit longer to build, however, when they attack someone they do splash damage to the units around them (they attack 5 tiles around their objective, top/bottom/left/right tiles).


|    Name    |  HP  | Attack | Rate Of Fire|Range|Cost to Build(*) | Build Time |Image|
|:----------:|:----:|:------:|:-----------:|:---:|:------------:|:----------:|:----:|
| Tower      | 150 |   12  |      0.60      |  310  |   115w 50s   |  7 seconds | ![Tower Image](https://i.gyazo.com/fbab6011c16426b779f71b4051a2b263.png)   |
| Fire Tower | 190 |   25   |      0.85     |  250  |   50g 55w 40s  |      -     | ![Fire Tower Image](https://s9.postimg.org/kvb7re9gf/Tower_Fire.png)   |
| Ice Tower  | 175 |17 (+10% speed reduction)|0.88|300|   35g 25w 30s  |      -     | ![Ice Tower Image](https://s9.postimg.org/c1kbaamhr/Tower_Ice.png)   |
| Air Tower  | 165 |   8   |      0.30    |  350  |   40g 25w 30s |      -     | ![Air Tower Image](https://s28.postimg.org/b4aoa45st/Tower_Air.png)  |
|Bombard Tower|175|26 (+35 splash)|   1.95   |  310  | 135w 80s | 12 seconds | ![Bombard Image](https://s9.postimg.org/qgxmvga5b/Bombard.png)    |
|Fire Bombard Tower|225|33 (+35 splash)|   1.95   |  290  |   50g 55w 40s  |      -     | ![Fire Bombard Image](https://s9.postimg.org/svpifvqe7/Bombard_Fire.png)   |
|Ice Bombard Tower|195|28 (+35dmg and +5% speed reduction splash)|1.90|290| 35g 25w 30s|      -     | ![Ice Bombard Image](https://s9.postimg.org/5irgxdaan/Bombard_Ice.png)  |
|Air Bombard Tower|175|21 (+35 splash)|   1.45   |  325  |40g 25w 30s|      -     | ![Air Bombard Image](https://s9.postimg.org/h5bkyhxlr/Bombard_Air.png)  |

(*)f = food. w = wood. g = gold. s = stone.

#### Walls

Walls construction work a bit different from regular buildings.

As we do with the rest of the buildings, by clicking the wall icon you will select them. When a Wall is selected, you can click an unconstructed place of the map and drag the mouse to another place of the map to build the Walls across that zone. If you run out of resources while dragging the mouse, the walls that you can’t build will show in red instead of showing in their colour.

You can build the Wood Wall and upgrade to the Hard Stone Wall.

|    Name    |  HP  |Cost to Build | Build Time |Image|
|:----------:|:----:|:------------:|:----------:|:----:|
| Wood Wall  |  200 |       60 stone     | instant | ![Wood Wall Image](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/GDD/Wall1.PNG) |
|Hard Stone Wall|  500 |   85 stone    | instant | ![Hard Stone Wall Image](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/GDD/Wall3.PNG) |

#### University

![University Img](https://s16.postimg.org/7w07qoq5x/university.png)

Used in order to do all the avaiable [investigations](#investigations).

#### Townhall

![Townhall](https://s16.postimg.org/xg42c0oat/tonhall.png)

This is the building you have to defend to win the game, if this building is destroyed you will lose the game.

It is also used to train allied units by clicking in the townhall and then to the icon of the correspondant unit.

The player can train this [units](#units):

|   Unit  | Training Cost|
|:-------:|:------------:|
| [Champion](#champion)| 100 food|
| [Arbalest](#arbalest)| 125 food |
| [Heavy Cavalry Archer](#heavy-cavalry-archer)| 175 food|
| [Paladin](#paladin)| 200 food |

#### How to upgrade a tower

If you select a tower, you will have colored icons with the upgrades you can do to it. If you click the icon, the tower will instantly be upgraded.

[Return to Index](#index)

### Units

#### Infantry:
Infantry units are unranged foot soldiers, who in general have comparatively low armor and hit points, are relatively slow and usually hold a medium to high attack.

##### Militia:
![Militia Img](https://s21.postimg.org/g8xjlbm1j/Militia.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 43 | 6 | 2 | 1.35| 80 | 1 |1|

##### Man at Arms:
![Man at Arms Img]( https://s21.postimg.org/l6b46fo0n/Man_At_Arms_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 58 | 7 | 4 | 1.27| 120 | 1 |1|

##### Long Swordman:
![Long Swordman Img]( https://s21.postimg.org/4u12gp9p3/Longswords_Man_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 118 | 11 | 5 | 1.28| 95 | 1 |2|

##### Two-Handed Swordman:
![Two-Handed Swordman Img]( https://s21.postimg.org/6i07vcnkn/2_Handedswordsman_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 95 | 13 | 7 | 1.30| 100 | 1 |2|

##### Champion:
![Champion Img]( https://s21.postimg.org/q14t4pmc7/Champion_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 152 | 14 | 8 |1.30| 100 | 1 |3|

##### Spearman:
![Spearman Img]( https://s21.postimg.org/z3xvphbh3/Spearman_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 55 | 6 | 1 | 1.29| 95 | 1 |1|

##### Pikeman:
![Pikeman Img]( https://s21.postimg.org/bobd6e2c7/Pikeman_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 65 | 5 | 1 | 1.29| 95 | 1 |1|


***

#### Cavalry:
Generally speaking, cavalry units are mounted units with high speed, attack, HP, and armor. They have no range. In direct combat, they easily overpower archer, infantry, and siege units.

##### Knight:
![ Knight Img]( https://s2.postimg.org/x8vgdpm1l/Knight_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 137 | 12 | 5 | 1.60| 105 | 1 |3|

##### Cavalier:
![ Cavalier Img]( https://s2.postimg.org/5t6dw4btl/Cavalier_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 125 | 13 | 3 | 1.55| 100 | 1 |3|

##### Paladin:
![ Paladin Img]( https://s2.postimg.org/hd6maevh5/Paladin_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 167 | 16 | 6 | 1.58| 110 | 1 |4|


***

#### Archers
While being being comparatively frail, all archer units possess a ranged attack, giving them an edge over unranged units. Most archers are foot soldiers, but there are also mounted variants. Cavalry Archers set themselves apart from foot archers by having an above average speed, making them able to hit-and-run enemy foot soldiers without casualties.

##### Archer:
![ Archer Img]( https://s24.postimg.org/gbf80uoid/Archer_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 41 | 6 | 1 | 1.29|95 | 3 |1|

##### Arbalest:
![ Arbalest Img]( https://s24.postimg.org/e5gbslvo5/Arbalest_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 50 | 7 | 1 | 1.29| 80 | 2 |2|

##### Cavalry Archer:
![ Cavalry Archer Img]( https://s24.postimg.org/bqt1lx4t1/Cavalry_Archer_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 65 | 6 | 2 | 1.55| 85 | 3 |2|

##### Heavy Cavalry Archer:
![ Heavy Cavalry Archer Img]( https://s24.postimg.org/mvi0772j9/Heavy_Cav_Archer_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 81 | 8 | 4 | 1.55| 120 | 3 |2|

***

#### Siege Weapons:
Siege Weapons are powerful machines that excel at taking enemy buildings down.
All Siege Weapons are unlocked for the IA after wave 10. Player can't build them.


##### Siege Ram:
![ Siege Ram Img]( https://s13.postimg.org/ze0j4duh3/Siege_Ram_Icon.jpg)

This unit will focus walls.

This unit has increased damage against buildings: +200.

This unit has increased armor against arrows: +195.

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 600| 110 | 4 | 0.7| 210 | 1 |7|

##### Mangonel:
![ Mangonel Img]( https://s13.postimg.org/rg642qh6v/Mangonel_Icon.jpg)

This unit will focus towers.


This unit has increased armor against arrows: +10.

This unit has a minimum range of 3. I he is too close he can't attack.

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 500| 75 | -3 | 0.7| 300 | 4 |5|

[Return to Index](#index)

### Resource management

All 4 original resources from age are in the game (food, wood, gold and stone).

There will be an special isolated area where you can collect all of them with your resource buildings, each resource will have a building, which will collect resources.

There will be also some upgrades in order to collect resources faster, every time you upgrade a resource building (from the university, another villager will appear in that resource and your production will increase.

The resources buildings will be a sawmill, a mill, a gold mine and a quarry.

[Return to Index](#index)

### Investigations

All investigations cost GOLD.

Infinite resources upgrades!!
You can upgrade each resource infinite times in each building that stores those.
Each upgrade reduce the time you need to collect resources, each time you upgrade them, the next one will cost 150 extra gold. If you upgrade too many times and your villagers can't get resources faster, you will get more resources every time the collect them :)

You can investigate one for each elemental upgrade: one for fire, another one for ice and the last one for air upgrades.

2 investigations for each type: Infantry, Archers and Cavalry.
One to upgrade their attack, and another one to upgrade their defense.

![Investigations Tree](https://s3.postimg.org/3rgxx3ts3/putamerdawiki.png)

|  Investigation   |     Cost     | Usage|Time to complete|
|:----------------:|:------------:|:----:|:------:|
| Attack Cavalry++ |     300g     | All Cavalry units attack +7   |30s |
|Defense Cavalry++ |     300g     | All Cavalry units armor +4   |25s |
| Attack Infantry++|     300g     | All Infantry units attack +6   |30s |
|Defense Infantry++|     300g     | All Infantry units armor +4   |25s |
| Attack Archers++ |     300g     | All Archers units attack +5   |30s |
|Defense Archers++ |     300g     | All Archers units armor +3   |25s |
|Fire Towers|     450g     | Allows to upgrade Towers to Fire Towers   |10s |
|Ice Towers|     320g     | Allows to upgrade Towers to Ice Towers   |10s |
|Air Towers |     400g     | Allows to upgrade Towers to Air Towers  |10s |


[Return to Index](#index)

## Map

## Vertical Slice Map(Version 0.5)

![Version 0.5 Map](https://s8.postimg.org/vbnrzhakl/Mapa_VS.jpg)

### Collisions Map

![Version 0.5 Map Collisions](https://s8.postimg.org/jy18oa01x/Mapa_VS_Collisions.jpg)

### Map Specifications

Map dimensions: 50 x 50 (4800 x 2350 pixels).

Terrain Tiles size: 96x47 pixels.

## Final Map

![Map](https://s11.postimg.org/pxpimot2r/Alpha_One.png)

### Map Specifications

Map dimensions: 75 x 75 (7200 x 3525 pixels).

Terrain Tiles size: 96x47 pixels.

![Map with information](https://s15.postimg.org/vol0ifegb/map_info.jpg)

- **Resource zone**: the player will be able to upgrade the buildings in order to improve the yield and get more resources in less time. There won't be any conflict. The university will be in that zone in order to upgrade different things.

- **Apparition zone**: The enemies will appear in this spot and follow the path to the gate.

- **Path**: In this zone, the player won't be able to edificate inside it, however he can build towers between them, with the adventadge that enemy units without range won't be able to destroy them.

- **Open Zone**: In this zone, the player can build everything he want wherever he wants, from towers to walls. He can use those walls in order to make the enemy take a longer path than they should, but be careful! If the path is too long, some units may destroy the walls or the towers!

- **Soldiers training zone**: In those zones you can use your resorces to train some soldiers to fight the enemy.

- **City Wall Entrance**: Your enemy objective and what you must defend! If they destroy this wall your city won't be able to survive and you will lose the game.

[Return to Index](#index)

### Minimap
There will be a minimap in order to move in the map in an easier way. One screen will be equal to a 1/6 part of the map size.

[Return to Index](#index)

## Tutorial

There is a small tutorial.

In the menu you have the option to enter the tutorial instead of the main game.

In this tutorial you will recieve instructions to understand all the controls there are in the game, such as build towers, do investigations or train soldiers, between others.

## Activity Loops Flow Chart
![Flow Chart](https://s21.postimg.org/7lsai0w7r/Activity_Loops.png)

[Return to Index](#index)

## Waves

The game will start once the player clicked the following button or it has passed 30 seconds, after this, the player will start collecting resources and the first wave will appear.

![Start Button Img](https://s18.postimg.org/rmy1ufj61/Battle_Button.png)

Once a wave is cleared you have 30 seconds until the next one appears, however, if you want to get a good score, you can make the next wave appear inmediatly by clicking the button.

### Wave 1:
- 20 [Militias](#militia)

### Wave 2:
- 40 [Man at Arms](#man-at-arms)

### Wave 3:
- 64 [Long Sword Mans](#long-swordman)
- 4 [Archers](#archer)
- 2 [Siegeram](siege-ram)
### Wave 4:
- 80 [Two Handed Sword Mans](#two-handed-swordman)
- 12 [Cavalry Archers](#cavalry-archer)

### Wave 5:
- 88 [Champions](#champion)
- 6 [Siegeram](siege-ram)
- 6 [Mangonels](#mangonel)

### Wave 6:
- 20 [Paladins](#paladin)
- 6 [Siegeram](siege-ram)
- 4 [Mangonels](#mangonel)
- 24 [Knights](#knight)
- 48 [Two Handed Sword Mans](#two-handed-swordman)
- 8 [Cavalry Archers](#cavalry-archer)

### Wave 7:
- 48 [Champions](#champion)
- 12 [Heavy Cavalry Archers](#heavy-cavalry-archer)
- 48 [Paladins](#paladin)

### Wave 8:
- 8 [Heavy Cavalry Archers](#heavy-cavalry-archer)
- 48 [Knights](#knight)
- 8 [Cavalry Archers](#cavalry-archer)
- 24 [Champions](#champion)
- 12 [Mangonels](#mangonel)
- 12 [Siegeram](siege-ram)

### Wave 9:
- 42 [Mangonels](#mangonel)
- 24 [Siegeram](siege-ram)
- 40 [Cavalry Archers](#cavalry-archer)
- 8 [Heavy Cavalry Archers](#heavy-cavalry-archer)

### Wave 10:
- 30 [Paladins](#paladin)
- 6 [Mangonels](#mangonel)
- 60 [Champions](#champion)
- 30 [Knights](#knight)
- 8 [Siegeram](siege-ram)

### Wave 11:
- 30 [Paladins](#paladin)
- 9 [Mangonels](#mangonel)
- 60 [Champions](#champion)
- 30 [Knights](#knight)
- 9 [Siegeram](siege-ram)

### Wave 12:
- 30 [Paladins](#paladin)
- 10 [Mangonels](#mangonel)
- 60 [Champions](#champion)
- 30 [Knights](#knight)
- 10 [Siegeram](siege-ram)
[Return to Index](#index)

## Controls

 The game controles are based in a mouse and keyboard. While the keyboard can be used for  “hot-keys” the mouse is used for most of the game’s control:
- left click: select units or buildings and interact with ui (mainlly click buttons)
- left click and drag: grup selection of units and multi wall consturction.
- right click: is used to move selected units, chose targets and to change spawn destination of buildings that produce units.

- Build Basic Tower (1)  
- Build Basic Bombard Tower (2)  
- Build Wood Wall (3)  
- Center Camera to Townhall (SPACE)  
- University (U)  
- Move camera up (W)
- Move camera left (A)  
- Move camera down (S)  
- Move camera right (D)  

[Return to Index](#index)

## Trophies

In order to make the player play more than once and make them feel that they are getting better and better in the game we will add some trophies to collect:
**SUPREME**

- Gate untouched.
- Get X points or more.

**GOLD**

- Survive with 75% or more HP on townhall.
- Get X points or less.

**PLAT/SILVER**

- Survive with 50% or more Hp on townhall.
- Get X points or less.

**BRONZE**

- Survive with 25% or more Hp on townhall.
- Get X points or less.

**WOOD**

- Get X points or less

### Achievement

- Win the game once.
- Survive without any damage on townhall.(Gate untouched)
- Survive 15 rounds without not damage to townhall.
- Survive 10 rounds without damage to townhall.
- Win the game without not damage to towers.
- Completed wave 5.
- Completed wave 10.
- Complete all the investigations in one game.
- Win the game without completing any investigation.
- Get 50.000 gold in one game.
- Win only using bombard towers.
- Win with 1% or less HP on townhall.
- Win only using bombard towers.
- Get more than 50 resouces per second.
- Create 100 units or more in one game.
- Kill 35 units in 5 seconds.
- Win 3 times in a row.

[Return to Index](#index)