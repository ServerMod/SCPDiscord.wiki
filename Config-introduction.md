This plugin does not use the server config for configuration like most others, instead it has it's own plugin config in your config directory. Depending on how you have set up your server this could be in `./servers/servername` in your server dir or in a global config directory like `~./config/SCP Secret Laboratory` or `%Appdata%/SCP Secret Laboratory`.

The plugin config is automatically created for you the first time you run the plugin. The path is printed in the server console on startup.

## **Important!**

The plugin does however have three specific entries in the vanilla server config and it is very important that you use this if you run several servers.

`scpdiscord_config_global` - Decides what plugin config directory to use, true to use the global one, false to use the local one. Defaults to true.

`scpdiscord_rolesync_global` - Decides where to place the rolesync data, true to use the global dir, false to use the local one. Defaults to true.

`scpdiscord_languages_global` - Decides where to place the language folder, true to use the global dir, false to use the local one. Defaults to true.

## You can learn how to set the configs up in the next step [here](https://github.com/KarlOfDuty/SCPDiscord/wiki/Plugin-config-guide)