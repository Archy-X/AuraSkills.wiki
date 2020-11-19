# Loot Tables

This page is a guide to configuring the `loot.yml` file.

### Sections
Each section corresponds to a specific ability, and will only be used when the corresponding ability activates.

* `fishing-rare` - Treasure Hunter ability in Fishing
* `fishing-epic` - Epic Catch ability in Fishing
* `excavation-rare` - Metal Detector ability in Excavation
* `excavation-epic` - Lucky Spades ability in Excavation

### Basic Format
The basic format for each section is as follows:

`- [minimum amount] [maximum amount] [material]`

The minimum and maximum amounts indicate how much of the item should drop each time that item is chosen. Each entry in a single section has an equal and random chance of being chosen. The number of items to drop indicated by min and max is also randomly chosen from the range. Amounts support 0.

The material name to enter depends on the version of your server. If you are on **version 1.13 or higher**, you enter the standard name of the item seen at the bottom of an item when you have advanced tooltips enabled (F3+H). The material name is not case sensitive, but the convention is upper case. 

If you are on **version 1.12**, material names may be different than vanilla, see [here](https://helpch.at/docs/1.12.2/index.html?org/bukkit/Material.html) for a list. Additionally, some items may have an item id in addition to the material name (such as colored wool). Item ids may be seen at the top right of the item (with advanced tooltips enabled) and are the number after the `/` (the number should be a fairly small number generally between 0 and 15). If you don't see a slash near the end of the item name then it does not need an item id. Materials with item ids are formatted such as `WOOL:15`, separated by a colon.