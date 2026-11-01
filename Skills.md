# Skills

Skills make the actions you repeat faster. Each skill is a value from 0 to 1, shown in the inventory under `Skills` (open the inventory with `H`).

## How they work

- Every time you **finish** an action tied to a skill, the skill moves 2 % of the way towards 1. Early actions count the most: it takes roughly 115 actions to reach 0.9.
- Every time you **start** such an action, its time is shortened by up to 50 %, in proportion to the skill. At 1.0 a 3 second job takes 1.5 seconds.
- A skill appears in your list after the first finished action.
- Skills belong to the character and are saved when you log out. Dying wipes them.

## Levels

The list colours each skill by level:

| Level | Skill value |
|:--|:--|
| Novice | under 0.10 |
| Adequate | 0.10 to 0.20 |
| Intermediate | 0.20 to 0.33 |
| Experienced | 0.33 to 0.66 |
| Master | 0.66 and above |

## What trains what

| Skill | Trained and sped up by |
|:--|:--|
| Repair | repairing vehicles; also shortens welding armour onto a vehicle |
| Construction | building and removing [defences](Defences), fitting [keypads](Keypads) to vehicles (removing only shortens the job) |
| Medical | healing with bandages, Medkits and Doctor's Bags (see [Bleeding and Wounds](Bleeding-and-Wounds)); shortens the heal hold |
| Fishing | fishing with a rod: a better skill raises the chance a bite lands a fish |
| Forestry | chopping trees |
| Endurance | covering distance on foot (every 500 m run or sprinted, every 200 m swum, every 10th jump, at most once per 10 seconds); a better skill makes running jumps go further |
| An item's name | [crafting](Constructing) that item, on the ground or at a [workbench](Workbench): the skill is named after the thing you made, and it shortens the same recipe next time |

Use `/mstats` to see how far you have moved each way.
