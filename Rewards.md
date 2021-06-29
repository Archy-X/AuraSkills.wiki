## Introduction
Rewards are a way of granting rewards or performing actions when a player level ups skills. There are many different types of rewards, including stats, commands, permissions, items, and money. Rewards also support custom messages in menus and level-up chat messages.
## Yaml Syntax
Configuring rewards requires Yaml syntax that you might not have seen before, technically known as map lists. These are simply lists comprised of multiple line components, similar to an array of objects in JSON. Map lists are defined like this:
```
patterns:
  - type: stat # Start of first object in list
    stat: strength
    value: 1
  - type: stat # Start of second object in list
    stat: health
    value: 1.5
```
Pay attention to the spacing between the hyphen and the previous section, which should be the same amount of space as a regular sub-section. Therefore, the space between the start of your map list values from the previous section name should be double the space between normal sub-sections.
## File Structure
Rewards are configurable in files in the rewards folder and the name of the file corresponds to the skill it configures (eg. farming.yml controls Farming rewards only). Each file is split into two main sections, `patterns` and `levels`.
### Patterns Section
The patterns section is for rewards that repeat in a regular pattern within a skill's progression. Each reward in this section should have a `pattern` section that can define a `start`, `interval`, and `stop`. 

The `start` value is the skill level the reward should first appear at; this should be at least 2 since the first level up possible is from level 1 to 2. If `start` isn't specified, it will default to 2. 

The `interval` is the difference between consecutive rewards; an interval of 2 means the reward appears every other level (2, 4, 6,...). The default `interval` is 1. 

The `stop` number is the maximum level the should appear at, which may or may not be a level the reward would actually be at calculated by the `start` and `interval`. It simply means that there will only be that reward below or at the specified `stop` level. This defaults to the max skill level defined by the `max-level` option of that skill in config.yml.
### Levels section
The levels section is for defining single rewards at a specific level. You must first define a section of the level you want to define for, like so:
```
levels:
  5:
    - type: command
      command: say hi
```
This command reward will be executed when the player levels up to skill level 5.
## Reward Types
Every reward must have a `type` value of the reward type it is. Each type of reward has different keys you can define that configure the reward, both required and optional.
### Stat Rewards (`stat`)
Stat rewards level up an Aurelium Skills stat, which includes health, regeneration, strength, luck, wisdom, and toughness.

Keys:
* `stat` - The name of the stat the reward should level, use the default English names like `strength` (Required)
* `value` - The amount of the stat to level, defaults to 1 (Optional)

Example:
```
- type: stat
  stat: strength
  value: 1
```
### Command Rewards (`command`)
Command rewards allow you to execute any command, either through console or the player.

Keys:
* `command` - The command to execute; do not include the beginning slash. (Required)
  * Supported placeholders:
    * {player} - The player's name
    * {level} - The level of the skill that the player just leveled up to
    * {skill} - The name of skill that was leveled up
    * All PlaceholderAPI placeholders (requires the PlaceholderAPI plugin installed). Built-in placeholders are applied before PlaceholderAPI placeholders so you can combine them together.
* `executor` - Defines who executes the command, either `console` or `player`. Using a player executor may still take into account permissions. (Required)
* `revert_command` - Revert commands allow you to execute a command when a player loses the skill level due to admin commands. Placeholders work the same as the normal command value. (Optional)
* `revert_executor` - Defines who executes the revert command, `console` or `player` (Optional)

Example:
```
- type: command
  executor: console
  command: say leveled up!
  revert_executor: console
  revert_command: say removed level up
```
### Permission Rewards (`permission`)
Permission rewards grant a permission node to a player. You should use this over a command reward that gives the permission through a command because permission rewards automatically handle much of the pain and problems a direct command would have, such as:
1. Automatically removing the permission when the player loses the level
2. Automatically giving missing permissions if you added the reward to a level below what a player already has (applies on player join)

Keys:
* `permission` - The permission node to give (Required)
* `value` - The value of the permission, either `true` or `false`, but defaults to `true` (Optional)

Example:
```
- type: permission
  permission: some.permission.node
  value: true
```