## Important bot info:

**Using several SCP:SL servers and only one bot server is not supported. Defy at your own risk.**

If you have downloaded the bot directly from the repo rather than from the releases tab you have to rename the config from `default_config.yml` to `config.yml`. This is to make sure I or anyone else who adds to this bot don't accidentally post their bot token or other sensitive information in the public repository.

**The bot has no authorization of incoming connections** so if you use it over the internet, which again is not supported but possible, you need to set your firewall to only allow connections from the plugin's IP address to the bot's port.

For instance on Ubuntu using UFW (assuming you have already set ports to be closed by default):
```
sudo ufw allow from 111.111.111.111 to any port 8888
```

This only allows the IP 111.111.111.111 to connect to the bot on port 8888.

**If you leave the port open to the entire internet anyone can send Discord messages through the bot and change the channel topic.**

**SECURITY WARNING:**

If you ever reveal the bot token to anyone or post it somewhere where it can be read from the internet you need to reset it immediately. It gives others full access to the bot's Discord account so they can use it to do whatever they want with your Discord server, including deleting it. 

It is also highly recommended to make sure the bot only has the necessary Discord permissions and no more in order to limit the damage if you accidentally post your bot token somewhere.

## Bot setup:

First of all you need to create a Discord bot and add it to your server from here: https://discordapp.com/developers/ 

This is very simple, and you can follow [this guide](https://github.com/reactiflux/discord-irc/wiki/Creating-a-discord-bot-&-getting-a-token).

## Config setup:

The different options are described in the config. Get Discord IDs by turning on developer mode in Discord and right clicking on a server, role or user.

[Click here to view default config](https://github.com/KarlOfDuty/SCPDiscord/blob/master/SCPDiscordBot/default_config.yml)

Run the bot using:
```yaml
# Linux:
./SCPDiscordBot
# Windows
./SCPDiscordBot.exe
```

## If you have followed all the steps you should now have a working Discord bot, otherwise contact me in Discord.