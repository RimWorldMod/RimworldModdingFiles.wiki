#Modding/Coding 101
* [Github basics](https://github.github.com/on-demand/intro-to-github/) - [Better introduction to git](https://www.atlassian.com/git/tutorials/what-is-version-control) - [Different workflow](https://www.atlassian.com/git/tutorials/comparing-workflows)
* [A note to modders about xml definitions](https://ludeon.com/forums/index.php?topic=19499.msg212672#msg212672)
* [[A15] XML Auto-Documentation](https://ludeon.com/forums/index.php?topic=21440.0) : "_a listing of all Core (ie. vanilla) uses of Alpha 14's XML code_" - (Use CTRL + F for search on the page)
* [Tynan's working devlog for the A14 update](https://ludeon.com/rimworld/RimWorldGitLogA13toA14.txt) : All the changes (again use CTRL+F)

# Working files
* [Animal Table](https://docs.google.com/spreadsheets/d/13rgQecI_4Z6-olG9PCO-6uSVyC5cmXh6_Wp_v-Xt8FI/edit?usp=sharing) : Table reporting all animals and some of their characteristics 

# Definition
Mtb = Mean time between - Mtb = 1/x

# Game mechanics
## WorkTags
```
None = 0,
Intellectual = 2,
ManualDumb = 4,
ManualSkilled = 8,
Violent = 16,
Caring = 32,
Social = 64,
Scary = 128,
Animals = 256,
Artistic = 512,
Crafting = 1024,
Cooking = 2048,
Firefighting = 4096,
Cleaning = 8192,
Hauling = 16384,
PlantWork = 32768,
Mining = 65536
```
## Ticks    
![GenDate](http://i.imgur.com/UhmWMIL.png)

| In-Game Time | Ticks | Real Time |
|---|:---:|---|
| **1 hour** - | 2500 |  |
| **1 day** - 24 hours | 60000 |  |
|  **1 Season** - 15 days | 900000 |  |
| **1 Year** - 4 seaons | 3600000 |  |
