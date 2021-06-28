## Introduction
Rewards are a way of granting rewards or performing actions when a player level ups skills.
## Yaml Syntax
Configuring rewards requires Yaml syntax that you might not have seen before, technically known as map lists. These are simply lists comprised of multiple line components, similar to an array of objects in JSON. Map lists are defined like this:
```
patterns:
  - type: stat # Start of first object in list
    stat: strength
    value: 1
    pattern:
      start: 2
      interval: 1
  - type: stat # Start of second object in list
    stat: health
    value: 1.5
    pattern:
      start: 2
      interval: 2
      stop: 50
```
Pay attention to the spacing between the hyphen and the previous section, which should be the same amount of space as a regular sub-section. Therefore, the start of your values from the previous section name should be double the space between normal sub-sections.
## File Structure
Rewards are configurable in files in the rewards folder and the name of the file corresponds to the skill it configures (eg. farming.yml controls Farming rewards only). Each file is split into two main sections, `patterns` and `levels`.
### Patterns Section
The patterns section is for rewards that repeat in a regular pattern within a skill's progression. Each reward in this section should have a `pattern` section that can define a `start`, `interval`, and `stop`. 

The `start` value is the skill level the reward should first appear at; this should be at least 2 since the first level up possible is from level 1 to 2. If `start` isn't specified, it will default to 2. 

The `interval` is the difference between consecutive rewards; an interval of 2 means the reward appears every other level (2, 4, 6,...). The default `interval` is 1. 

The `stop` number is the maximum level the should appear at, which may or may not be a level the reward would actually be at calculated by the `start` and `interval`. It simply means that there will only be that reward below or at the specified `stop` level. This defaults to the max skill level defined by the `max-level` option of that skill in config.yml.
### Levels section
The levels section is for defining single rewards at a specific level. You must first define a section of the level you want to define for,