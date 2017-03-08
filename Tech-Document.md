# **Game Concept**

The goal of our project is create a Tower Defense genre with the Age of empires ambientation. We will use all the sprites of the original game and adapt to a new game mode. 

## **Technical goals**

We now will mention some ideas that will include our game:
- World 2D.
- Different fases to defense the waves (Strategy).
- Resouce managment.
- Control of units and towers.
- Upgrade of towers, resouces and even units.

# UML

![UML](https://s2.postimg.org/y7fruavnd/uml_codigo.png)

# **Code Style**

All established permanent values ​​will be "#define" at the beginning of the .h of the specific modules.

**Macros**

Use of all caps and underscore between words.

Ej: WORKER_SPEED

**Functions**

Use of capitalization at the begginig of a word without spaces or bars.

Ej: PathFinding();

Open braces at the next line of the function declaration.

**Variables**

Use of lowercase on the word. Use of underscore between words.

Ej: sword_damage

**Enumerations**

Use of enumerations names..
Enumerations components will be all in uppercase.

Ej:

**Constructors**

Will initialization without list.

Ej:


# **Traget hardware**

At the moment, we will focus to launch the game on PC platform. If succes we will propose to expand maybe on another platform.
Our minimum specifications will be the hardwere of our university laptops.

**Characteristics**

- Intel Core I3
- AMD Radeon..

# **Performance budgets**

To improve our game we will use **Dr.Memory**. To clean up all memory leaks.

Also we will use a function that we create to measure the function timings. We will stimated a time for the functions, at last if the time is above frome the expected we will optimize the function.  
We will use like a guide to organize and distribute time on functions.

# **Branching policy**

We will not use branches at least during productiond and alpha phases. But if is necessary during the QA phase we are allowed to brunch if is necessary.

# **Version list**

**Concept discovery**
- Idea of the game
- Sprite extraction
- Mechanics
- General analysis
- GDD
- UI Document, Art Bible, Audio Bible, Tech Document, QA Plan, Production Plan

**Release 0.5V Vertical Slice (07/04/2017)**
- Entity manager system
- Print of the map
- One resouce without upgrades
- One enemy (Type)
- Worker/s
- Construction of towers
- The town hall
- UI without minimap or console

**Release 1.0V Alpha (15/05/2017)**
- All resouces done
- All turrets done with each update
- All enemies added
- All UI done + start menu

**Release 1.5V Gold (29/05/2017)
- Perks added
- All Iterations

# **Delivery method**

We use the VisualStudio 2015 to do this project. We got all sprites on png format, and we extract by XML to the code. The audio will be .wav format (except background music that will be .ogg). We will got a .txt document with introduction and instructions. 
We wil upload the releases on our github repository project every time that we get some new mechanics.

[Return to Start](#game-concept)
