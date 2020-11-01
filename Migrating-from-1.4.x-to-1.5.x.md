# Migration guide for 1.4.x -> 1.5.x

## Do before updating
* **Create a backup of your config.yml!** Make a backup in case something goes wrong, or if you want to regenerate it.
* **Create a backup of your data.yml!** While a data loss is unlikely, it's better to have a backup plan.

## When updating
* **Restart the server! NEVER RELOAD** Reloads are not supported and will likely break the plugin.

## After updating
* Your existing messages in the messages.yml file will no longer work! See [here](https://github.com/Archy-X/AureliumSkills/wiki/Messages-Guide) for more info.
* On some versions, new config options will be placed at the bottom of the config.yml file. If you want them in the intended order and you want unused config options to be removed, consider regenerating the file (this is not required). If you regenerate the file, your options will be lost and you will have to replace them.