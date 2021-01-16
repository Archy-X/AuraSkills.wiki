## Basic
Abilities are perks and buffs that you unlock and level up as you level up skills. Each skill has a maximum of 5 abilities. If a skill does not have any abilities, then the abilities for that skill have not been added yet. Abilities are usually passive, meaning they do not require any extra player input to activate or use. For active abilities, see [**Mana Abilities**](https://github.com/Archy-X/AureliumSkills/wiki/Mana-Abilities).

To see your ability levels easily, hover over an item in the skills menu (/skills). If an ability name is dark gray and crossed out, that means you have not unlocked that ability yet. To see the descriptions for what each ability does, hover over the items in the level progression menu, which is seen by clicking on any skill item in the skills menu. Each skill level shows what abilities are unlocked/leveled up at that skill level with descriptions.

To allow for the leveling of abilities, each ability has one or two **values**. This value(s) determines how powerful the ability is depending on the level. This could be a percentage chance, percent extra damage, etc. When dealing with percentages in the config, you should use the percent as the value in the config (0-100).
## Using abilities_config.yml
The abilities_config.yml is a new file in version Alpha 1.6.0.

The file is split into 2 main sections, `abilities` and `mana_abilities`.
### abilities
This section contains the options for the regular, passive abilities. Each ability is split into sections by their skill.

The options:
* `enabled` - Whether this ability should be enabled. If set to false, the ability will be hidden from menus or messages and will not function.
* `base` - The base value of this ability at level 1 (see above for what values are). If the ability has 2 values, this is the first one displayed in the default English description.
* `per_level` - This is how much the value should increase **per ability level**. The formula for the value of an ability at a given level is `value = base + ((level - 1) * per_level)` where `level` is the level of the ability, not the skill.
* `unlock` - This is the skill level the ability should unlock at. The default is from 2-6, depending on the ability.
* `level_up` - This is the multiple the ability levels up at (every x levels the ability should level up). If an ability has a `level_up` of 3, it would level up every 3 skill levels. Defaults to 5.
* `max_level` - The maximum ability level. Setting this value to 0 allows infinite levels. Keep in mind that an ability level cannot exceed what the maximum skill level allows. This value should be below the max skill level to have any effect naturally. This will still apply if you use commands to set your skill level above the max. Defaults to 0.