# Aurelium Skills Configuration
This is a complete guide to the `config.yml` file found in the `plugins/AureliumSkills` folder.

Current Version: `Alpha 1.5.0`

## Table of Contents
* [**General**](#general)
  * [MySQL](#mysql)
  * [Languages](#languages)
  * [Action Bar](#action-bar)
  * [Damage Holograms](#damage-holograms)
  * [Leaderboards](#leaderboards)
* [**Gameplay**](#gameplay)
  * [Worlds and Regions](#worlds-and-regions)
  * [Economy](#economy)
  * [Modifiers](#modifiers)
  * [Critical](#critical)

## General
`data-save-period` - How often data should be saved, in ticks

#### MySQL
`mysql:`

* `enabled` - Whether MySQL should be used for data storage (requires a restart to enable)
* `host` - MySQL hostname
* `port`- Port (must be number)
* `database` - Database name (must be created already)
* `username` - MySQL username
* `password` - MySQL password

#### Languages
`default-language` - The default language for players; must have a file that matches (ex: `messages_en.yml` for `en`)

`languages` - A list of languages players can switch to using ``/skills lang <language>``; must also have a file that matches. Custom language files are defined here.

#### Action Bar
`action-bar:`
* `enabled` - Whether the action bar should be enabled/disabled (Must be set to `true` to have any action bars; setting to `false` disables all action bar types)
* `idle` - Controls the idle action bar (not gaining xp)
* `xp` - Controls the action bar for gaining xp (not maxed)
* `maxed` - Controls the action bar when xp is gained in a maxed skill
* `update-period` - How often the action bar should update, in ticks (Increase this value if action bar is causing lag)
* `placeholder-api` - Whether PlaceholderAPI placeholders should be replaced in the action bar, given that you have PlaceholderAPI

`base-mana` - The base amount of mana players should have at 0 Wisdom

`enable-roman-numerals` - Whether Roman numerals should be used for skill levels

#### Damage Holograms
`damage-holograms` - Enable/disable damage holograms (requires HolographicDisplays)

`damage-holograms-scaling` - Whether the damage displayed on holograms should be scaled according to `health.hp-indicator-scaling`

`damage-holograms-decimal:`
* `display-when-less-than:` - Display decimals in damage holograms when less than a specified damage
* `decimal-max-amount` - The maximum amount of decimal digits to display

`damage-holograms-offset:`
* `x` - X coordinate offset
* `y` - Y coordinate offset
* `Z` - Z coordinate offset
* `random`:
  * `enabled` - Whether random hologram positions should be enabled
  * `x-min` - Minimum X coordinate offset
  * `x-max` - Maximum X coordinate offset
  * `y-min` - Minimum Y coordinate offset
  * `y-max` - Maximum Y coordinate offset
  * `z-min` - Minimum Z coordinate offset
  * `z-max` - Maximum Z coordinate offset

#### Leaderboards
`leaderboards:`
* `update-period` - How often leaderboards should be updated, in ticks
* `update-delay` - How long after server startup should the leaderboards be updated, in ticks (does not include the immediate update on startup)
## Gameplay
`skill-level-requirements-multiplier` - Changes the equation that calculates xp level requirements; defaults to 100 (`XpRequired - Multiplier * (level - 2) ^ 2 + 100`)

`enable-skill-commands` - Whether skill name commands should be enabled such as `/farming` or `/mining` (Requires restart to have an effect)

`check-block-replace` - Whether blocks placed by players should not give xp; keep `true` unless you are having plugin compatibility issues

#### Worlds and Regions
`blocked-check-block-replace-worlds` - Worlds on this list will not be checked for block replaces, allowing placing and breaking of blocks to gain xp.

`blocked-check-block-replace-regions` - WorldGuard regions on this list will not be checked for block replaces (requires 1.13+).

`blocked-worlds` - Players in worlds on this list will not be able to gain xp naturally in any skill.

`blocked-regions` - Players in regions on this list will not be able to gain xp naturally in any skill.

`disabled-worlds` - Most of the plugin's gameplay functionality will be disabled in worlds on this list, including but not limited to stats, abilities, gaining xp, and the action bar (commands and menus will still be available)

`disable-in-creative-mode` - Whether players should not be able to gain xp while in creative mode

#### Economy
`skill-money-rewards:`
* `enabled` - Whether players should gain money for leveling up skills (requires Vault)
* `base` - The base amount of money players gain at level 2
* `multiplier` - The multiplier (`money = base + multiplier * level * level`)

#### Leveler
`leveler:`
* `title:`
  * `enabled` - Whether a title should be displayed to players on skill level up
  * `fade-in` - Title fade in time, in ticks
  * `stay` - How long the title should last, in ticks
  * `fade-out` - Title fade out time, in ticks
* `sound:`
  * `enabled` - Whether a sound should be played to players on skill level up
  * `type` - The name of the sound that should be played (must be a valid sound name)
  * `category` - The sound category the sound should be played in
  * `volume` - Sound volume
  * `pitch` - Sound pitch
* `double-check-delay` - The level up check delay for large xp gains at once, in ticks (lower is faster)

#### Modifier
`modifier:`
* `armor:`
  * `equip-blocked-materials` - A list of blocks that should not grant stats of armor when right-clicked; add to this list when stats are given but armor is not equipped.
* `item:`
  * `check-period` - How often, in ticks, the item held in a player's hand should be checked for stat item modifiers (increase if you have lag)

#### Critical
`critical:`
* `base-multiplier` - The base damage multiplier for critical hits
* `enabled` - Options in this category control whether that item type should be able to deal critical hits. (`hand` is for empty fist, `other` is for holding any other item not on the list)
