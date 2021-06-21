# Before Updating to Beta
**Downgrading back to Alpha is not supported, once you update you must stay on Beta to avoid data loss issues.**
## Data Changes
### Yaml File Storage
If you are using Yaml storage, which is the default, your data.yml file will be automatically converted into individual files for each player in the `AureliumSkills/playerdata` folder. Your data.yml file will automatically be renamed to data-OLD.yml and will no longer be used. Each individual player data file is named the player's UUID and can be edited directly while the player is offline. The file is loaded when the player joins and saved when the player leaves.
### MySQL Storage
If you are using MySQL storage, your table format will be automatically converted. This is **not compatible with Alpha**. To prevent unforeseen issues, you should back up your entire database before updating.
## API Changes
When updating, you must also update any plugin that hooks into AureliumSkills and make sure those plugins are updated to the new API changes. If you do not update plugins that use the API, it will likely throw errors with Beta. If you are a plugin developer or need to ask one to update, please read or send: [Beta API Changes](https://github.com/Archy-X/AureliumSkills/wiki/Beta-API-Changes).