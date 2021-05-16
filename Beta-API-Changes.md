## API Changes in Beta

The Stat enum has been renamed to Stats. For example, the usage of `Stat.HEALTH` must be changed to `Stats.HEALTH` for it to work with Beta.

The Skill enum has been renamed to Skills. For example. the usage of `Skill.FARMING` must be changed to `Skills.FARMING` for it to work with Beta.

### Why the change?
Skill and Stat have become interfaces that are implemented by Skills and Stats. Skill and Stat could represent more than just the skills and stats in the enums, allowing easier implementation of custom skills and stats by external plugins.

### How can I add custom skills and stats?
This API is currently experimental but first you would create an enum that implements Skill or Stat and define the behavior of your custom skill or stat there. Then, obtain an instance of the AureliumSkills main class using `Bukkit.getPluginManager().getPlugin("AureliumSkills")` and then casting it to the `AureliumSkills` type. Then you use `getStatRegistry` or `getSkillRegistry` and the `register(key, skill)` methods to register your custom skill or stat. The key should be a lowercase unique name that identifies your skill/stat. The second parameter is an instance of the class/enum that implements Skill or Stat. You should do any registering on startup.