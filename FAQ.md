# Frequently Asked Questions and Troubleshooting
## How do I get the action bar will health and mana to always show on the screen?
Set action-bar.idle to true in config.yml.
## How do I use mana?/How does mana work?
Read this: https://github.com/Archy-X/AureliumSkills/wiki/Mana-Abilities
## Why does it say "Player does not have a Skills profile!" when trying to open the skills menu? / Why are the items in the skills menu missing?
Restart the server. You likely reloaded the server, which you should NEVER do! Reloading is NOT supported by this plugin and will break many other plugins.
## Will you ever support 1.8?
No. Too much would have to be re-coded and features would be cut.
## Is there a developer API?
Yes, find the dependency info at the bottom of the README. The main class is AureliumAPI, which contains static methods you can use.
## How do I uninstall the plugin and remove extra hearts
To uninstall, put the plugin back and run skills resethealth in the console when no players are online. Then immediately remove the plugin and restart.