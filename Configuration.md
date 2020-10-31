# Aurelium Skills Configuration
This is a complete guide to the `config.yml` file found in the `plugins/AureliumSkills` folder.

Current Version: `Alpha 1.5.0`

## Table of Contents
* [**General**](#general)

## General
`data-save-period` - How often data should be saved, in ticks

`mysql:`

* `enabled` - Whether MySQL should be used for data storage (requires a restart to enable)
* `host` - MySQL hostname
* `port`- Port (must be number)
* `database` - Database name (must be created already)
* `username` - MySQL username
* `password` - MySQL password

`default-language` - The default language for players; must have a file that matches (ex: `messages_en.yml` for `en`)

`languages` - A list of languages players can switch to using ``/skills lang <language>``; must also have a file that matches. Custom language files are defined here.

`action-bar:`
* `enabled` - Whether the action bar should be enabled/disabled (Must be set to `true` to have any action bars; setting to `false` disables all action bar types)
* `idle` - Controls the idle action bar (not gaining xp)
* `xp` - Controls the action bar for gaining xp (not maxed)
* `maxed` - Controls the action bar when xp is gained in a maxed skill
* `update-period` - How often the action bar should update, in ticks (Increase this value if action bar is causing lag)
* `placeholder-api` - Whether PlaceholderAPI placeholders should be replaced in the action bar, given that you have PlaceholderAPI

`base-mana` - The base amount of mana players should have at 0 Wisdom

`enable-roman-numerals` - Whether Roman numerals should be used for skill levels

`damage-holograms` - Enable/disable damage holograms (requires HolographicDisplays)

`damage-holograms-scaling` - Whether the damage displayed on holograms should be scaled according to `health.hp-indicator-scaling``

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

`leaderboards:`
* `update-period` - How often leaderboards should be updated, in ticks
* `update-delay` - How long after server startup should the leaderboards be updated, in ticks (does not include the immediate update on startup)