This plugin does not use the server config for configuration like most others, instead it has it's own plugin config in your config directory.

The plugin config is automatically created for you the first time you run the plugin.

## **Important!**

The plugin does however have three specific entries in the vanilla server config and it is very important that you use this if you run several servers.

**Any version higher than 1.1.0:**

`scpdiscord_config_global` - Decides what plugin config directory to use, true to use the global one, false to use the local one. Defaults to true.

`scpdiscord_rolesync_global` - Decides where to place the rolesync data, true to use the global dir, false to use the local one. Defaults to true.

`scpdiscord_languages_global` - Decides where to place the language folder, true to use the global dir, false to use the local one. Defaults to true.

**Older versions:**

`scpdiscord_config` - Sets the name of the plugin config, this was necessary as all servers shared a config folder back then. Defaulted to `config.yml`.

## **Example:**

If you have three servers on Windows and you set `scpdiscord_config` to server1.yml, server2.yml and server3.yml respectively:

![](https://cdn.discordapp.com/attachments/490327563525292032/519693312815529994/unknown.png)
![](https://cdn.discordapp.com/attachments/490327563525292032/519693179579138055/unknown.png)
![](https://cdn.discordapp.com/attachments/490327563525292032/519693117113368596/unknown.png)

They will create the following plugin configs when they are started:

![](https://cdn.discordapp.com/attachments/490327563525292032/519654938746552328/unknown.png)

## You can learn how to set the configs up in the next step [here](https://github.com/KarlOfDuty/SCPDiscord/wiki/Plugin-config-guide)