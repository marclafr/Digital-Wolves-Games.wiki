# Index
1. [Licenses](#licenses)
2. [Scrum](#scrum)
3. [Dependencies](#dependencies)
4. [Milestones](#milestones)
5. [Risk assesment](#risk-assesment)

## Licenses
[MIT License](http://pugixml.org/license.html)

[SDL library](https://www.libsdl.org/license.php)

[PhysFS](https://icculus.org/physfs/) (license not found in manifest’s link)

[GNU free software](https://gcc.gnu.org/onlinedocs/libstdc++/ (stdlib))

[Return to Index](#index)

## Scrum

Sprints: 1 week

Meeting: Saturday afternoon, 5 o’clock

Scrum start: 25/02/2017 (first sprint)

Every scrum sprint will have:

**One task’s table with:**
- Sprint start and end date
- Task name
- Team member / team members who do it
- Estimated time
- Real hours
- Mean Deviation (%)
- Total Estimated Time
- Total Real Time
- Total Mean Deviation

**Trello table with:**
- Sprint start and end date
- Tasks to be done in that sprint
- Tasks in progres
- Tasks ready to test
- Tasks done & tested

[Return to Index](#index)

## Dependencies

The plan is to understand what tasks are needed in order to start others so that the minimum of tasks end up in a frozen state waiting for some other task to finish. This is vital for a good organization and so that milestones are met or delayed minimally and calendar can be met and followed in the most optimal manner.

### Vertical slice:

|    Name    |  Is needed for  |
|:----------:|:----:|
|Animation |Unit |
|Entity |Unit, Building |
|Unit | Enemy, Worker|
|Building |Town hall, Turret, Gate |
| Path finding| Unit movement|
| Map|Building Construction |
|Building |Building related UI |
| Entity selection| Entity related UI|
|Death sprites & sound | Enemy death animation|


### Alpha:

Assuming everything in the Vertical Slice

|    Name    |  Is needed for  |
|:----------:|:----:|
|Investigations|Turret & unit upgrades|
|Turret Upgrades|Fire / Ice animations |
|Fire/ice animation Code| Sprites for those animations|
|UI sprites|Investigation and upgrade UI |
| Cannon sprites| Cannon Attack animation|
| Allied Soldier sprites|Allied soldier draw|
|Wall sprites|Wall draw |


[Return to Index](#index)

## Milestones

### Calendar:
![Calendar](https://s7.postimg.org/71qy31szf/milestone_calendar.png)

### Vertical Slice:
![Vertical Slice](https://s7.postimg.org/hehu2vbwb/milestone_vertical.png)

### Alpha:
![alpha1](https://s7.postimg.org/d04rdaby3/milestone_alpha1.png)

![alpha2](https://s7.postimg.org/egg9vfeuz/milestone_alpha2.png)

### Gold:
![Gold](https://s7.postimg.org/ydm74dxq3/milestone_gold.png)

[Return to Index](#index)

## Risk assesment

The intention of risk assessment is to have a plan in case any of the possible problems that might occur during production actually happens. So that a planned solution or action is in place and the damage done by it can be minimized. To asses each possible problem two factors will be taken into account: impact and probability. Impact represents the weight that a given problem might have in the final product; delaying milestones or tasks and making the end product ultimately worse. Probability represents the chances of a given problem to actually occur. Impact and probability will combine to define a numerical value for each problem, that will determine its risk.

### Impact:

|     |  Impact  |Time|Quality  |
|:----------:|:----:|:----:|:----:|
|1|Very Low|Will not push back milestones and calendar in any way which is significant|The end product will not suffer significant loss, result will be almost unnoticed by the end user|
|2|Low|Will mildly push back milestones and calendar individually|The end product will suffer mildly, losing extra features not related to the core gameplay|
|3|Medium|Will push back milestones and calendar individually but doesn’t affect others|The end product will suffer some loss to its core gameplay and features|
|4|High|Will push back milestones and calendar a lot, it must be fixed and affects other workers|The end product will suffer significant loss to its core gameplay and features|
|5|Very High|Will push back milestones and calendar, it freezes production and solving this is imperative and must be done ASAP|The end product’s core gameplay will be broken and unusable if not fixed|

### Probability:

|     |  Scale |Probability|
|:----------:|:----:|:----:|
|1|Very Low|This is very unlikely to happen|
|2|Low|This will probably not happen|
|3|Medium|This might happen|
|4|High|There is a real possibility of this happening|
|5|Very High|This is almost inevitable|

### Risk value:

|     |    |    | Impact|      |      |      |
|:---:|:--:|:--:|:-----:|:----:|:----:|:----:|
|     | 1  | 2  |   3   |   4  |  5   |
|     | 1  | 2  |   3   |   5  |  9   |  17  |
|     | 2  | 3  |   4   |   6  |  10  |  18  |
|Probability|   3|4|5|7|   11  |  19  |
|     | 4  | 5  |  6    |   8  |  12  |  20  |
|     | 5  | 6  |  7    |   9  |  13  |  21  |

### Risk analysis:

|  Name   | Impact |Probability | Risk|
|:----------:|:----:|:----:|:----:|
|Map doesn’t print|5|1|17|
| Resources don’t exist in game | 3 | 1 | 5 |
|Resources are not collectable|3|3|7|
|Resource sprite is wrong|2|1|3|
|Entities aren’t created properly or at all|5|1|17|
|Entities can not be selected|5|3|19|
|Units Do not move|4|2|10|
|Units move wrong|4|4|12|
|Allied units AI doesn’t work|4|3|11|
|Enemy AI doesn’t Work|5|3|19|
|Unit sprite is wrong|3|1|5|
|Animations do not work|4|3|11|
|Unit does not blit|5|1|17|
|Turret AI doesn’t work|5|2|18|
|UI does not accomplish promised|5|3|19|
|UI is not well positioned|2|2|4|
|Pathfinding doesn’t work|4|3|11|
|Sound Effects do not play|3|3|7|
|Building sprite is wrong|3|1|5|
|Music does not play|2|3|5|
|Turrets do not upgrade|4|3|11|
|Walls do not connect|4|4|12|
|Start menu does not work|5|2|18|


[Return to Index](#index)