## Plugin config guide:

All config entries are listed below, here is a description of what the possible options for them are. Put them in the server config.

### **Possible connection settings:**

Well, an IP address or domain name for the IP entry and a port for the port entry, pretty self explanatory. Defaults to 127.0.0.1 and 8888 if not included in the config.

### **Possible channel settings:**

* `off` - Event is not sent to Discord. If an entry does not exist in your config it will default to this.
* `default` - The event is sent to the default Discord channel designated designated in the Bot's config.
* `<channel-id>` - The event is sent to this channel, get the channel ID by turning on developer mode in Discord and right click on the channel.

You can find descriptions for each event here: https://github.com/Grover-c13/Smod2/tree/master/Smod2/Smod2/EventSystem/EventHandlers

All events are listed inside of those files.

It is recommended to keep the following events off as they trigger regularly and will spam your discord channels:

```yaml
discord_channel_oncheckroundend
discord_channel_onintercom
discord_channel_onintercomcooldowncheck
discord_channel_onshoot
```

### **discord_formatting_date**

* `off`- No timestamp is added to the messages.
* `<time format string>` - Example: `dd-mm-yyyy HH:mm:ss` results in `[21-07-2018 14:18:26]: `. Click [here](https://msdn.microsoft.com/en-us/library/8kb3ddd4(v=vs.85).aspx) for all available format specifiers. If you do not add this entry to the config it will default to `HH:mm:ss`

### **discord_verbose**

* `true` - Logs all messages sent to Discord to the console, useful for setup or debugging.
* `false` - Disables this option, this is the default value if this option is not set.

### **discord_language**

* The name of a language file located in `SCPDiscord_Languages/` of your config directory (must be lower-case). Default value is `english`. More info [here](https://github.com/KarlOfDuty/SCPDiscord/wiki/Adding-a-language-or-switching-language).

### **discord_activity_playercount**

* `on` - This server's player count is posted to the bot's activity

* `off` - This server's player count is not posted to the bot's activity

### **discord_server_status**

The topic to be displayed in the selected channel. Supports variables through the same formatting as the language files, check the example below for info.

**Variables:**

* players
* maxplayers
* ip
* port
* isvisible
* isverified
* uptime
* warheaddetonated
* decontaminated
* roundduration
* dclassalive
* dclassdead
* dclassescaped
* dclassstart
* mtfalive
* scientistsalive
* scientistsdead
* scientistsescaped
* scientistsstart
* scpalive
* scpdead
* scpkills
* scpstart
* zombies
* tps

### **discord_server_status_regex**

A dictionary of replacement actions executed in order of writing, the first being the regular expression designating the string to replace and the second being the replacement.

### **discord_server_status_channel**

Same as the other channel settings, `default`, `off` or a `channel id`. Specifies the channel to put the channel topic in.

### **discord_overwrite_language**

Specifies whether or not to overwrite the language file with the latest version on every restart. If you want to make changes to a language file you need to turn this `false` or rename the file to something else.

### **Recommended config settings (The config I use for my server, includes all config options):**

```yaml
# Connection settings
discord_bot_ip: 127.0.0.1
discord_bot_port: 8888

# Round events. Options: off, default or a channel id
discord_channel_onroundstart: default
discord_channel_onconnect: default
discord_channel_ondisconnect: default
discord_channel_oncheckroundend: off
discord_channel_onroundend: default
discord_channel_onwaitingforplayers: default
discord_channel_onroundrestart: off
discord_channel_onsetservername: off
discord_channel_onscenechanged: default

# Environment events. Options: off, default or a channel id
discord_channel_onscp914activate: off
discord_channel_onstartcountdown: default
discord_channel_onstopcountdown: default
discord_channel_ondetonate: default
discord_channel_ondecontaminate: default

# Player events. Options: off, default or a channel id
discord_channel_onplayerdie: default
discord_channel_onplayerhurt: off
discord_channel_onplayerpickupitem: off
discord_channel_onplayerdropitem: off
discord_channel_onplayerjoin: default
discord_channel_onnicknameset: default
discord_channel_onassignteam: off
discord_channel_onsetrole: default
discord_channel_oncheckescape: default
discord_channel_onspawn: off
discord_channel_ondooraccess: off
discord_channel_onintercom: off
discord_channel_onintercomcooldowncheck: off
discord_channel_onpocketdimensionexit: default
discord_channel_onpocketdimensionenter: default
discord_channel_onpocketdimensiondie: default
discord_channel_onthrowgrenade: default
discord_channel_onplayerinfected: off
discord_channel_onspawnragdoll: off
discord_channel_onlure: default
discord_channel_oncontain106: default
discord_channel_onmedkituse: default
discord_channel_onshoot: off
discord_channel_on106createportal: off
discord_channel_on106teleport: off
discord_channel_onelevatoruse: off
discord_channel_onhandcuff: default
discord_channel_onplayertriggertesla: off
discord_channel_onscp914changeknob: off

# Admin events. Options: off, default or a channel id
discord_channel_onadminquery: off
discord_channel_onauthcheck: off
discord_channel_onban: default

# Team events. Options: off, default or a channel id
discord_channel_ondecideteamrespawnqueue: off
discord_channel_onsetrolemaxhp: off
discord_channel_onteamrespawn: default
discord_channel_onsetscpconfig: off
discord_channel_onsetntfunitname: default

# Misc options
discord_formatting_date: off
discord_verbose: false
discord_language: english
discord_activity_playercount: on
discord_server_status: Players online: <var:players>/<var:maxplayers>. Round has lasted <var:roundduration> minutes. Active SCP: <var:scpalive>. Warhead switchdetonation<var:warheaddetonated> been detonated. Server uptime: <var:uptime> minutes. TPS: <var:tps> Direct connect: <var:ip>:<var:port>
discord_server_status_regex: switchdetonationTrue:has,switchdetonationFalse:has not
discord_server_status_channel: default
discord_overwrite_language: true
```