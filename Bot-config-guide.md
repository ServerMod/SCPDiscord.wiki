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

```yaml
﻿bot:
    # The bot token from https://discord.com/developers/applications
    token: "add-your-token-here"

    # You need to enter your server id here to use role syncing, this will also show your server's roleIDs on startup
    server-id: 000000000000000000

    # Prefix for discord commands
    prefix: "+"

    # Channel to post the bot status messages in
    status-channels: [ 000000000000000000, 111111111111111111 ]

    # The channels where bot commands can be used
    command-channels: [ 000000000000000000, 111111111111111111 ]

    # Decides what messages are shown in console
    # Possible values are: Critical, Error, Warning, Information, Debug.
    log-level: "Information"

    # Sets the type of activity for the bot to display in its presence status when the server is offline
    # Possible values are: Playing, Streaming, ListeningTo, Watching, Competing
    presence-type: "Watching"

    # Sets the activity text shown in the bot's status
    presence-text: "for server startup..."

    # Message cooldown, number of milliseconds to wait between sending messages. Use this if your server sends too many messages for the bot to keep up. (Bot will get delayed if it hits more than 5 messages per 5 seconds)
    message-cooldown: 1000

    # Message cooldown in milliseconds, use this if you want to keep players from ghosting by looking at the Discord channel while they play.
    message-delay: 0

plugin:
    # Host to listen on, localhost by default. In case you want server to listen on 0.0.0.0, make sure your firewall rules are correct
    address: "127.0.0.1"

    # Port to listen on, this has to be the same as the "bot port" in the plugin config and all bots you run have to have different ports or they will clash.
    port: 8888

# Set permissions for discord roles here.
# The dictionary defines the role ids and the commands they have access to.
# If a role has access to "server aabbcc" all users with that role will be able 
# to use the command "+server aabbcc" but also any command starting with it such as "+server aabbccdd"
permissions:
    000000000000000000: # An everyone role example
        - list
    111111111111111111: # A donator role example
        - vs_whitelist
        - syncrole
        - unsyncrole
    222222222222222222: # A moderator example
        - syncrole
        - ban
        - unban
        - kick
        - kickall
        - server roundrestart
        - server hidetag
        - server showtag
        - server vs_reload
        - server vs_enable
        - server vs_disable
        - server scpd_reload
        - server scpd_unsync
```

Run the bot using:
```yaml
# Linux:
./SCPDiscordBot
# Windows
./SCPDiscordBot.exe
```

## If you have followed all the steps you should now have a working Discord bot, otherwise contact me in Discord.