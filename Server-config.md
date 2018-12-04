This plugin does not use the server config for configuration like most others, instead it has it's own plugin config in your global config directory.

Examples of this is ~/.config/SCPSL/SCPDiscord on Ubuntu and %appdata%/SCPSL/SCPDiscord on Windows. The plugin config is automatically created for you the first time you run the plugin.

**Important!**

The plugin does only have one single entry in the server config and it is very important if you run several servers.
`scpdiscord_config` - Decides what plugin config to use, you can for instance make it `server1.yml` and then in another server config `server2.yml`. The default is `config.yml`.