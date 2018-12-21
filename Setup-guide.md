# Setting up the bot application and adding the plugin:

### **Bot:**

1. [Install Node](https://nodejs.org/en/download/package-manager)

2. [Download the SCPDiscord archive](https://github.com/KarlOfDuty/SCPDiscord/releases) and extract the bot anywhere you wish outside of the server directory.

* If you download the bot directly from the repository rather than the release tab you may have to add Discord.js by doing `npm install discord.js` while in the bot's directory. You may also have to add the yaml library by doing `npm install yaml`

* (Optional) If you run the bot on a Linux system I recommend installing [pm2](http://pm2.keymetrics.io/). It automatically restarts the bot if it crashes and you can add several bots to the program so you can simply with one command turn them on or off.

### **Plugin:**

Extract the contents of the Plugin folder into the `sm_plugins` directory and follow the [plugin config instructions](https://github.com/KarlOfDuty/SCPDiscord/wiki/Plugin-config-guide).

All plugin files are placed in the SCPDiscord folder inside your global config directory when the plugin is first started.

### To learn how to set up your configs continue to the next step [here](https://github.com/KarlOfDuty/SCPDiscord/wiki/Server-config)