## Setup:

### **Bot:**

1. [Install Node](https://nodejs.org/en/download/package-manager)

2. [Download the SCPDiscord archive](https://github.com/KarlOfDuty/SCPDiscord/releases) and extract the bot anywhere you wish outside of the server directory.

* If you download the bot directly from the repository rather than the release tab you may have to add Discord.js by doing `npm install discord.js` while in the bot's directory. You may also have to add the yaml library by doing `npm insteall yaml`

* (Optional) If you run the bot on a Linux system I recommend installing [pm2](http://pm2.keymetrics.io/). It automatically restarts the bot if it crashes and you can add several bots to the program so you can simply with one command turn them on or off.

3. Follow the [bot config guide](https://github.com/KarlOfDuty/SCPDiscord/wiki/Bot-Config-Guide).

4. Run `start.bat` or `start.sh` to start the bot. Alternatively use `node .` or `node DiscordBot.js` from commandline while in the bot's directory. The `start.sh` script starts the server in a screen so you can simply press `ctrl-A` `ctrl-d` to have it run in the background. For more info google `linux screen`. 

* If the bot closes instantly add `PAUSE` at the end of the batch file to read any errors or remove the `screen -S <name>` if you are using the sh file.

### **Plugin:**

Extract the Plugin folder into the `sm_plugins` directory and follow the [plugin config instructions](https://github.com/KarlOfDuty/SCPDiscord/wiki/Plugin-config-guide).

All plugin files are placed in the SCPDiscord folder inside your global config directory when the plugin is first started.

### To learn how to set up your configs continue to the next step [here](https://github.com/KarlOfDuty/SCPDiscord/wiki/Server-config)