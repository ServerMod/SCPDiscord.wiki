This plugin does not use the server config for configuration like most others, instead it has it's own plugin config in your global config directory.

Examples of this is ~/.config/SCPSL/SCPDiscord on Ubuntu and %appdata%/Roaming/SCPSL/SCPDiscord on Windows. The plugin config is automatically created for you the first time you run the plugin.

**Important!**

The plugin does however have one single entry in the server config and it is very important that you use this if you run several servers.

`scpdiscord_config` - Decides what plugin config to use, you can for instance make it `server1.yml` and then in another server config `server2.yml`. The default is `config.yml`.

**Example:**

If you have three servers on Windows and you set `scpdiscord_config` to server1.yml, server2.yml and server3.yml respectively:

![](https://cdn.discordapp.com/attachments/490327563525292032/519657353537257472/unknown.png)
![](https://cdn.discordapp.com/attachments/490327563525292032/519657533829545994/unknown.png)
![](https://cdn.discordapp.com/attachments/490327563525292032/519657666314764300/unknown.png)

They will create the following plugin configs when they are started:

![](https://cdn.discordapp.com/attachments/490327563525292032/519654938746552328/unknown.png)

These files are plugin configs for SCPDiscord and you can learn how to set them up in the next step [here](https://github.com/KarlOfDuty/SCPDiscord/wiki/Plugin-config-guide)