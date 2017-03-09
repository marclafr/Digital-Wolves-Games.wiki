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

    #define WORKER_SPEED    

**Functions**

Use of capitalization at the begginig of a word without spaces or bars and open braces at the next line of the function declaration. “Else” and “else if” will put on the next line after the “if” closing braces, and we aligned with “if” position.

    void PathFinding(position)
    {
        if (position != goal)
        {
            position = goal;
            Changed = true;
        }
        else
        {
            Changed = false;
        }
    }

**Variables**

Use of lowercase on the word. Use of underscore between words.

    int sword_damage = 5;

**Enumerations**

Use of enumerations names..
Enumerations components will be all in uppercase.

    enum UNITS {WORKER,SWORDMAN,ARCHER};

**Constructors**

Will initialization without list.

    MyClass::MyClass(): capacity(15), data(NULL), len(0){}



# **Target hardware**

At the moment, we will focus to launch the game on PC platform. If succes we will propose to expand maybe on another platform.
Our minimum specifications will be the hardwere of our university laptops.

**Characteristics**

- Intel Core I3
- AMD Radeon
- 
- 2GB RAM
- Windows 10

# **Performance budgets**

We will set our game at 30fps.

To improve our game we will use **Dr.Memory**. To clean up all memory leaks.

Also we will use **Brofiler** to measure the function timings. We will stimated a time for the functions, at last if the time is above frome the expected we will optimize the function. We will use this like a guide to organize and distribute time on functions.

# **Branching policy**

We will not use branches at least during productiond and alpha phases. But if is necessary during the QA phase we are allowed to brunch if is necessary.

# **Version list**

**Concept discovery (10/03/2017)**
- Idea of the game
- Sprite extraction
- Mechanics
- General analysis
- GDD
- UI Document, Art Bible, Audio Bible, Tech Document, QA Plan, Production Plan

**Release 0.1V  (18/03/2017)**
- Entity manager system
- Print of the map
- Main HUD
- Path Finding
- Animations module
- Unit move
- Map tile textures
- One resouce without upgrades sprites
- Worker sprite
- Building sprites zone


**Release 0.2V (25/03/2017)**

- Unit Death animation
- One enemy type 
- Workers AI()
- Turret without upgrades (attack animation)
- UI Minimap, console (construction UI,construction percentage, building use)
- Turrets (arrow sprite, construction sprite)
- Music

**Release 0.3V Vertical Slice (01/04/2017)**
- Solving bugs and problems

**Release 0.4V (08/04/2017)**
- Turret Upgrades
- Allied soldier (grup movement,AI function,creation function,sprites sound)
- UI Settings, investigations and upgrade, sprites and sound
- Turret Upgrade (sprites, sounds)
- Walls sprites
- Investigations sounds

**Release 0.5V Alpha (15/04/2017)**
- Turret Draw and attack animation
- UI start Menu and console
- Investigation class
- Fire/ice animations
- Enemies (sprites, sounds)
- Trophies

**Release 0.6V Alpha (22/04/2017)**
- Walls drag and connect walls
- Minimap

**Release 0.7V Beta (22/04/2017)**
- Solving bugs and testing the game

**Release 0.8V Beta (6/04/2017)**
- Solving bugs and testing the game

**Release 0.9V (20/05/2017)**
- Perks 
- Iterations
- Hot-keys

**Release 1.0V (27/05/2017)**
- Solving the last issues

# **Delivery method**

We use the VisualStudio 2015 to do this project. We got all sprites on png format, and we extract by XML to the code. The audio will be .wav format. We will got a .txt document with introduction and instructions. 
We wil upload the releases on our github repository project every time that we get some new mechanics.

[Return to Start](#game-concept)
