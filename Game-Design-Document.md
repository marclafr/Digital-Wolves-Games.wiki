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
6. [Activity Loops Flow Chart](#activity-loops-flow-chart)
7. [Gameplay phases](#gameplay-phases)
8. [Controls](#controls)
9. [Trophies](#trophies)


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
| Tower      | 1000 |   12   |      1      |  8  |   50w 125s   |  7 seconds | ![Tower Image](https://s9.postimg.org/e7j7ijfbz/Tower.png)   |
| Fire Tower | 1500 |   20   |      1      |  8  |   100g 100s  |      -     | ![Fire Tower Image](https://s9.postimg.org/kvb7re9gf/Tower_Fire.png)   |
| Ice Tower  | 1500 |15 (+10% speed reduction)|1|8|   100g 150s  |      -     | ![Ice Tower Image](https://s9.postimg.org/c1kbaamhr/Tower_Ice.png)   |
| Air Tower  | 1250 |   12   |      0.5    |  10  |   150g 100s  |      -     | ![Air Tower Image](https://s28.postimg.org/b4aoa45st/Tower_Air.png)  |
|Bombard Tower|1000|20 (+5 splash)|   2   |  7  | 50w 50g 150s | 12 seconds | ![Bombard Image](https://s9.postimg.org/qgxmvga5b/Bombard.png)    |
|Fire Bombard Tower|1500|23 (+7 splash)|   2   |  7  |   150g 125s  |      -     | ![Fire Bombard Image](https://s9.postimg.org/svpifvqe7/Bombard_Fire.png)   |
|Ice Bombard Tower|1500|20 (+5dmg and +5% speed reduction splash)|2|7|150g 175s|      -     | ![Ice Bombard Image](https://s9.postimg.org/5irgxdaan/Bombard_Ice.png)  |
|Air Bombard Tower|1250|20 (+5 splash)|   1   |  9  |   200g 125s  |      -     | ![Air Bombard Image](https://s9.postimg.org/h5bkyhxlr/Bombard_Air.png)  |

(*)f = food. w = wood. g = gold. s = stone.

#### Walls

Walls construction work a bit different from regular buildings.

As we do with the rest of the buildings, by clicking the wall icon you will select them. When a Wall is selected, you can click an unconstructed place of the map and drag the mouse to another place of the map to build the Walls across that zone. If you run out of resources while dragging the mouse, the walls that you can’t build will show in red instead of showing in their colour.

|    Name    |  HP  |Cost to Build | Build Time |Image|
|:----------:|:----:|:------------:|:----------:|:----:|
| Wood Wall  |  400 |       5w     | 12 seconds | ![Wood Wall Image](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/GDD/Wall1.PNG) |
| Stone Wall |  800 |       5s     | 15 seconds | ![Stone Wall Image](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/GDD/Wall2.PNG) |
|Hard Stone Wall|  1300 |   8s     | 20 seconds | ![Hard Stone Wall Image](https://github.com/marclafr/Digital-Wolves-Games/blob/master/Wiki/GDD/Wall3.PNG) |


#### Obelisk

A building that increases the damage of the towers around it.

|  HP  |Bonus Damage | Cost to Build | Build Time |Image|
|:----:|:-----------:|:------------:|:----------:|:----:|
|  500 |      5      |   300w 400g  | 10 seconds | ![Obelisk Image](https://s30.postimg.org/okejxx9kx/Egy_obelisk.jpg) |


#### University

Used in order to do all the avaiable [investigations](#investigations).

#### Training Camp

Used to train non-mounted units.

The player can train this non-mounted [units](#units):

|   Unit  | Training Cost|
|:-------:|:------------:|
| [Champion](#champion)| 60f 20g|
| [Halberdier](#halberdier)| 35f 25w|
| [Arbalest](#arbalest)| 25w 45g|
| [Elite Skirmisher](#elite-skirmisher)| 25f 35w|

#### Stable

Used to train mounted units.

The player can train this mounted [units](#units):

|   Unit  | Training Cost|
|:-------:|:------------:|
| [Hussar](#hussar)|  80f|
| [Paladin](#paladin)| 60f 75g|
| [Heavy Camel](#heavy-camel)| 55f 60g|
| [Heavy Cavalry Archer](#heavy-cavalry-archer)| 40w 60g|

#### How to upgrade a building



[Return to Index](#index)

### Units

#### Infantry:
Infantry units are unranged foot soldiers, who in general have comparatively low armor and hit points, are relatively slow and usually hold a medium to high attack.
##### Militia:
![Militia Img](https://s21.postimg.org/g8xjlbm1j/Militia.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 40 | 4 | 1 | 0.9| 2 | 1 |1|

##### Man at Arms:
![Man at Arms Img]( https://s21.postimg.org/l6b46fo0n/Man_At_Arms_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 45 | 6 | 1 | 0.9| 2 | 1 |1|

##### Long Swordman:
![Long Swordman Img]( https://s21.postimg.org/4u12gp9p3/Longswords_Man_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 60 | 9 | 1 | 0.9| 2 | 1 |2|

##### Two-Handed Swordman:
![Two-Handed Swordman Img]( https://s21.postimg.org/6i07vcnkn/2_Handedswordsman_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 60 | 12 | 1 | 0.9| 2 | 1 |2|

##### Champion:
![Champion Img]( https://s21.postimg.org/q14t4pmc7/Champion_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 70 | 13 | 2 | 0.9| 2 | 1 |3|

##### Spearman:
![Spearman Img]( https://s21.postimg.org/z3xvphbh3/Spearman_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 45 | 3 | 0 | 0.96| 3 | 1 |1|

##### Pikeman:
![Pikeman Img]( https://s21.postimg.org/bobd6e2c7/Pikeman_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 55 | 4 | 1 | 0.96| 3 | 1 |1|


##### Halberdier:
![Halberdier Img]( https://s21.postimg.org/uoav6h9p3/Halberdier_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 60 | 6 | 1 | 0.96| 3 | 1 |2|


***

#### Cavalry:
Generally speaking, cavalry units are mounted units with high speed, attack, HP, and armor. They have no range. In direct combat, they easily overpower archer, infantry, and siege units.

##### Scout Cavalry:
![ Scout Cavalry Img]( https://s2.postimg.org/evzx09hw9/Scout_Cavalry_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 45 | 3 | 2 | 1.5| 2 | 1 |1|

##### Light Cavalry:
![ Light Cavalry Img]( https://s2.postimg.org/jgh1i2va1/Light_Cavalry_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 60 | 7 | 2 | 1.5| 2 | 1 |2|

##### Hussar:
![ Hussar Img]( https://s2.postimg.org/w5bc1r1eh/Hussar_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 75 | 7 | 2 | 1.5| 1.93 | 1 |2|

##### Knight:
![ Knight Img]( https://s2.postimg.org/x8vgdpm1l/Knight_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 100 | 11 | 2 | 1.35| 1.83 | 1 |3|

##### Cavalier:
![ Cavalier Img]( https://s2.postimg.org/5t6dw4btl/Cavalier_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 120 | 12 | 3 | 1.35| 1.83 | 1 |3|

##### Paladin:
![ Paladin Img]( https://s2.postimg.org/hd6maevh5/Paladin_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 160 | 14 | 4 | 1.35| 1.93 | 1 |4|

##### Camel:
![ Camel Img]( https://s2.postimg.org/tvn7qzsgp/Camel_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 100 | 10 | 1 | 1.45| 2 | 1 |3|

##### Heavy Camel:
![ Heavy Camel Img]( https://s2.postimg.org/nlry3zt21/Heavy_Camel_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 120 | 12 | 1 | 1.45| 2 | 1 |4|

##### Battle Elephant:

Battle Elephant will only appear after wave 10.

![ Battle Elephant Img]( https://s2.postimg.org/xdz7ndtcp/Battleelephanticon.png)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 250 | 20 | 4 | 0.85| 2 | 1 |6|


##### Elite Battle Elephant:
Elite Battle Elephant will only appear after wave 10.

![ Elite Battle Elephant Img]( https://s2.postimg.org/rtmqcquhl/Elitebattleelephanticon.png)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 300 | 24 | 5 | 0.85| 2 | 1 |7|


***

#### Archers
While being being comparatively frail, all archer units possess a ranged attack, giving them an edge over unranged units. Most archers are foot soldiers, but there are also mounted variants. Cavalry Archers set themselves apart from foot archers by having an above average speed, making them able to hit-and-run enemy foot soldiers without casualties.

##### Archer:
![ Archer Img]( https://s24.postimg.org/gbf80uoid/Archer_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 30 | 5 | 0 | 0.96| 2 | 4 |1|

##### Crossbowman:
![ Crossbowman Img]( https://s24.postimg.org/ht0ocet91/Crossbowman_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 35 | 6 | 0 | 0.96| 2 | 5 |1|

##### Arbalest:
![ Arbalest Img]( https://s24.postimg.org/e5gbslvo5/Arbalest_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 40 | 7 | 1 | 0.96| 2 | 5 |2|

##### Skirmisher:
![ Skirmisher Img]( https://s24.postimg.org/5jhnlr91x/Skirmisher_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 30 | 4 | 2 | 0.96| 3 | 4 |1|

##### Elite Skirmisher:
![ Elite Skirmisher Img]( https://s24.postimg.org/tw5zzz4b9/Elite_Skirmisher_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 35 | 5 | 3 | 0.96| 2 | 5 |1|

##### Cavalry Archer:
![ Cavalry Archer Img]( https://s24.postimg.org/bqt1lx4t1/Cavalry_Archer_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 50 | 6 | 1 | 1.4| 2 | 4 |2|

##### Heavy Cavalry Archer:
![ Heavy Cavalry Archer Img]( https://s24.postimg.org/mvi0772j9/Heavy_Cav_Archer_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 60 | 8 | 2 | 1.4| 2 | 4 |2|

##### Hand Cannoneer:
![ Hand Cannoneer Img]( https://s24.postimg.org/o99n2i1sl/Hand_Cannoneer_Icon.jpg)

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 35 | 17 | 1 | 0.96| 3.5 | 7 |3|


***

#### Siege Weapons:
Siege Weapons are powerful machines that excel at taking enemy buildings down.
All Siege Weapons are unlocked for the IA after wave 10. Player can't build them.

##### Battlering Ram:
![ Battlering Ram Img]( https://s13.postimg.org/ig1iijl3b/Battering_Ram_Icon.jpg)

This unit will focus walls.

This unit has increased damage against buildings: +125.

This unit has increased armor against arrows: +180.

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 175 | 2 | -5 | 0.5| 5 | 1 |4|

##### Capped Ram:
![ Capped Ram Img]( https://s13.postimg.org/a0by11i87/Capped_Ram_Icon.jpg)

This unit will focus walls.

This unit has increased damage against buildings: +150.

This unit has increased armor against arrows: +190.

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 200| 3 | -5 | 0.5| 5 | 1 |5|

##### Siege Ram:
![ Siege Ram Img]( https://s13.postimg.org/ze0j4duh3/Siege_Ram_Icon.jpg)

This unit will focus walls.

This unit has increased damage against buildings: +200.

This unit has increased armor against arrows: +195.

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 270| 4 | -5 | 0.6| 5 | 1 |7|

##### Mangonel:
![ Mangonel Img]( https://s13.postimg.org/rg642qh6v/Mangonel_Icon.jpg)

This unit will focus towers.

This unit has increased damage against buildings: +35.

This unit has increased armor against arrows: +10.

This unit has a minimum range of 3. I he is too close he can't attack.

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 50| 40 | 0 | 0.6| 6 | 7 |5|

##### Onager:
![ Onager Img]( https://s13.postimg.org/fsc286s1z/Onager_Icon.jpg)

This unit will focus towers.

This unit has increased damage against buildings: +45.

This unit has increased armor against arrows: +10.

This unit has a minimum range of 3. I he is too close he can't attack.

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 60| 50 | 0 | 0.6| 6 | 8 |6|

##### Siege Onager:
![ Siege Onager Img]( https://s13.postimg.org/tbswdw613/Siege_Onager_Icon.jpg)

This unit will focus towers.

This unit has increased damage against buildings: +60.

This unit has increased armor against arrows: +12.

This unit has a minimum range of 3. I he is too close he can't attack.

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 70| 75 | 0 | 0.6| 6 | 8 |7|

##### Scorpion:
![ Scorpion Img]( https://s13.postimg.org/cziuo5rpj/Scorpion_Icon.jpg)

This unit has increased armor against arrows: +5.

This unit has a minimum range of 2. I he is too close he can't attack.

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 40| 15 | 0 | 0.65| 3.6 | 7 | 3|

##### Heavy Scorpion:
![ Heavy Scorpion Img]( https://s13.postimg.org/kofozvs7b/Heavy_Scorpion_Icon.jpg)

This unit has increased armor against arrows: +7.

This unit has a minimum range of 2. I he is too close he can't attack.

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 50| 20 | 0 | 0.65| 3.6 | 7 | 4|

##### Bombard Cannon:
![ Bombard Cannon Img]( https://s13.postimg.org/6s7gnzvyf/Bombard_Cannon_Icon.jpg)

This unit will focus towers.

This unit has increased damage against buildings: +200.

This unit has a minimum range of 5. I he is too close he can't attack.

|Hit Points | Attack | Armor | Speed| Rate Of Fire|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:-----------:|:---:|:---------:|
| 80| 40 | 2 | 0.7| 6.5 | 10 | 8 |


#### Suicidal:

This kind of units explode and disappear once they attacked.
Suicidal units will appear after wave 10. Player can't train them.

##### Petard:
![ Petard Img]( https://s22.postimg.org/5yoswk2z5/Petard_Icon.jpg)

This unit will focus walls.

This unit has increased damage against walls: +900.

This unit has increased damage against buildings: +500.

|Hit Points | Attack | Armor | Speed|Range|Cost for IA|
|:---------:|:------:|:-----:|:----:|:---:|:---------:|
| 50 | 40 | 1 | 0.8| 1 |3 |


[Return to Index](#index)

### Resource management
All 4 original resources from age are in the game (food, wood, gold and quarry).

There will be an special isolated area where you can collect all of them with your resource buildings, each resource will have a building, this place will have infinite resorces, so you can't run off of them. Every resource building will have one villager.

There will be also some upgrades in order to collect resources faster, every time you upgrade a resource building another villager will appear in that resource and your production will increase. The villagers will have a linear path from the resource to the resource building. You can't move villagers, they can't move through other resource buildings.

The resources will be a forest, a farm, a gold mine and a quarry.
The resources buildings will be a mill, a lumber camp and a mining camp.

Every villager generates 500 of it's resource per minute.

[Return to Index](#index)

### Investigations

Infinite resources upgrades!!
You can upgrade each resource infinite times in each building that stores those.
Each upgrade adds a new villager into the map to collect this resource (this villager can't be changed in another resource) and each time you upgrade, the next one will cost more resources.

|Resource level | Upgrade Cost | 
|:-------------:|:------------:|
|      2        |     300f     |
|      3        |     500f     |
|      4        |     750f     |
|      5        |    1000f     |
|      6        |    1300f     |
|      7        |    1600f     |
|      8        |    1900f     |
|      9        |    2400f     |
|     10        |    2900f     |
|     11        |    3500f     |
|     12        |    4000f     |
|     12+    |4000f (+ 500f/each level)|

Investigation: "Elemental" in order to investigate all other tower upgrades.
When this is done you can investigate one for each elemntal upgrade: one for fire, another one for ice and the last one for air upgrades.

3 investigations for each type: Infantry, Archers and Cavalry.
One to unlock them, one to upgrade their attack, and another one to upgrade their defense.

![](https://s12.postimg.org/l8h7oav8t/investigations_tree.png)

|  Investigation   |     Cost     | Usage|Time to complete|
|:----------------:|:------------:|:----:|:------:|
|  Train Cavalry   |     150g     | Allows to train Cavalry units | 15s |
| Attack Cavalry++ |     300g     | All Cavalry units attack +7   |30s |
|Defense Cavalry++ |     300g     | All Cavalry units armor +4   |25s |
| Train Infantry   |     100g     | Allows to train Infantry units |15s |
| Attack Infantry++|     300g     | All Infantry units attack +6   |30s |
|Defense Infantry++|     300g     | All Infantry units armor +4   |25s |
| Train Archers    |     150g     | Allows to train Archers units |15s |
| Attack Archers++ |     300g     | All Archers units attack +5   |30s |
|Defense Archers++ |     300g     | All Archers units armor +3   |25s |
|Elemental |     100g     | Allows to investigate *Fire Towers*, *Ice Towers* and *Air Towers*   |10s |
|Fire Towers|     200g     | Allows to upgrade Towers to Fire Towers   |10s |
|Ice Towers|     250g     | Allows to upgrade Towers to Ice Towers   |10s |
|Air Towers |     300g     | Allows to upgrade Towers to Air Towers  |10s |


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

![Map](https://s11.postimg.org/gl6il5b43/Map.jpg)

### Map Specifications

Map dimensions: 120 x 120 (11520 x 5640 pixels).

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

## Activity Loops Flow Chart
![Flow Chart](https://s21.postimg.org/7lsai0w7r/Activity_Loops.png)

[Return to Index](#index)

## Gameplay phases

Waves: 
The game will start once the player clicked the following button, after this, the player will start collecting resources and the first wave will appear.

![Start Button Img](https://s18.postimg.org/rmy1ufj61/Battle_Button.png)

Once a wave is cleared you have 25 seconds until the next one appears, however, if you want to get a good score, you can make the next wave appear inmediatly by clicking the button. There is no limit in the number of waves you can face at the same time, so be careful!

Each wave, the enemy have a number of resources, the number of units and the kind of unit that appears is random, but every new wave the enemy has more resources.

From wave 1 to 10: Enemy resources by wave = 10 + 3 * Wave_Number.
After wave 10: Enemy resources by wave = 10 + 5 * Wave_Number. (and new enemies unlocked, siege and elephants).

[Return to Index](#index)

## Controls
 The game controles are based in a mouse and keyboard. While the keyboard can be used for  “hot-keys” the mouse is used for most of the game’s control:
- left click: select units or buildings and interact with ui (mainlly click buttons)
- left click and drag: grup selection of units and multi wall consturction.
- right click: is used to move selected units, chose targets and to change spawn destination of buildings that produce units.

- Alternate through towers (Q)
- Training Camp (W)  
- University (E)  
- Mill (A)  
- Lumber Camp (S)  
- Mining Camp (D)  

[Return to Index](#index)

## Trophies

In order to make the player play more than once and make them feel that they are getting better and better in the game we will add some trophies to collect:

- Win the game once.
- Gate untouched.
- Completed wave 30.
- Completed wave 50.
- Complete all the investigations in one game.
- Win the game without completing any investigation.
- Get 50.000 gold in one game.

[Return to Index](#index)