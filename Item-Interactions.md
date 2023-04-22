## Item Interactions

### Table of contents

- [Obtaining an empty cave map](#obtaining-an-empty-cave-map)
- [Using cave maps](#using-cave-maps)
- [Cloning a cave map](#cloning-a-cave-map)
- [Upgrading a cave map](#upgrading-a-cave-map)

### Obtaining an empty cave map

There are 3 ways you can obtain an empty cave map:
- **Looting:** You can find empty cave maps in ancient city treasure chests. Each treasure chest has a 46.1% chance of containing a single empty cave map.

    ![An ancient city treasure chest containing an empty cave map](https://raw.githubusercontent.com/MehradN/CaveSurvey/master/screenshots/Looting.png)

- **Crafting:** You can craft an empty cave map with the following recipe on a crafting table:

    ![Crafting recipe of empty cave map](https://raw.githubusercontent.com/MehradN/CaveSurvey/master/screenshots/Crafting.png)

- **Trading:** You can trade 2 echo shards for 3 empty cave maps with a master cartographer villager.

    ![A villager trading 2 echo shards and 36 emeralds for 3 empty cave maps.](https://raw.githubusercontent.com/MehradN/CaveSurvey/master/screenshots/Trading.png)

    | Trade info:           |                   |
    |-----------------------|-------------------|
    | Profession            | Cartographer      |
    | Level                 | Master            |
    | Items wanted          | Echo Shard x2     |
    | Emeralds wanted       | 36                |
    | Items given           | Empty Cave Map x3 |
    | Trades until disabled | 3                 |
    | XP to villager        | 30                |
    | Price Multiplier      | 0.05              |

### Using cave maps

You can create a cave map by right-clicking an empty cave map in the cave that you want to map.

Cave maps don't update automatically. You must right-click them to update the map. Because in cave maps, your Y coordinate matters when updating the map, and we don't want to update a cave map at the wrong height level.

Cave maps update using a 3D path-finding algorithm that searches for reachable air blocks. Therefore, cave maps are accurate even on slopes and complicated cave systems. However, this may cause cave maps to feel unreliable when the update radius of the map gets larger. So keep that in mind when [upgrading your maps](#upgrading-a-cave-map).

A pixel on the map gets updated if there's a reachable air block in the corresponding area. Therefore you can overlay maps of different height levels on top of each other.

Other interactions (banners, item frames, etc.) are identical to vanilla maps.

### Cloning a cave map 

You can clone a map with vanilla empty maps or empty cave maps on a crafting or cartography table. It's similar to [cloning vanilla maps](https://minecraft.fandom.com/wiki/Map#Cloning).

![Cloning a map on a crafting or cartography table](https://raw.githubusercontent.com/MehradN/CaveSurvey/master/screenshots/Cloning.png)

### Upgrading a cave map

Cave maps have 3 properties:

1. **Scale:** Similar to the scale property of vanilla maps. But the max level is level 2 instead of 4. ([More information about the scale property](https://minecraft.fandom.com/wiki/Map#Map_content))

    You can scale a map with paper on a crafting or cartography table.

    ![Scaling a map on a crafting or cartography table](https://raw.githubusercontent.com/MehradN/CaveSurvey/master/screenshots/Extending.png)

2. **Locked:** Similar to the locked property of vanilla maps. ([More information about the locked property](https://minecraft.fandom.com/wiki/Map#Locking))

    You can lock a map with glass panes on a crafting or cartography table.

    ![Locking a map on a crafting or cartography table](https://raw.githubusercontent.com/MehradN/CaveSurvey/master/screenshots/Locking.png)

3. **Sight:** This property is exclusive to cave maps. It has 3 levels (0 to 2) that dictate the update radius of the map. A cave map starts with a sight level of 0.

    Unlike the previous properties, this property is tied to the item instead of the map id, so there can be 2 cave maps that are clones of each other but have different sight levels.

    | Level | Update radius (blocks) |
    |:-----:|:----------------------:|
    |   0   |           16           |
    |   1   |           32           |
    |   2   |           64           |

    * The update radius doesn't increase with the scale level.

    You can improve a map's sight with amethyst shards on a crafting or cartography table. You can reset the sight level to 0 by [cloning the map](#cloning-a-cave-map).

    ![Increase the sight level in a crafting or cartography table](https://raw.githubusercontent.com/MehradN/CaveSurvey/master/screenshots/Improving.png)
