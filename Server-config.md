This plugin does not use the server config for configuration like most others, instead it has it's own plugin config in your global config directory: ~/.config/SCPSL on ubuntu and %appdata%/SCPSL on windows for instance. The plugin config is automatically created for you the first time you run the plugin.

The plugin does have one single entry in the server config though and it is very important if you run several servers.
`scpdiscord_config` - Decides what plugin config to use, you can for instance make it server1.yml and then in another server config server2.yml. The default is config.yml.