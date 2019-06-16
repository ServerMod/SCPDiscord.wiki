## Important bot info:

**Using several SCP:SL servers and only one bot server is not supported. Defy at your own risk.**

The recommended setup is that you run one bot server (with one discord bot each) per SCP:SL server you have. The reason for this is that one discord bot can only send 5 messages per 5 seconds, so if you have lots of servers sending to the same bot it will not be able to keep up.

Also, if you have downloaded the bot directly from the repo rather than from the releases tab you have to rename the config from `default_config.yaml` to `config.yaml`. This is to make sure I or anyone else who adds to this bot don't accidentally post their bot token or other sensitive information in the public repository.

**The bot has no authorization of incoming connections** so if you use it over the internet, which again is not supported but possible, you need to set your firewall to only allow connections from the plugin's IP address to the bot's port.

For instance on Ubuntu using UFW (assuming you have already set ports to be closed by default):
```
sudo ufw allow from 111.111.111.111 to any port 8888
```

This only allows the IP 111.111.111.111 to connect to the bot on port 8888.

**SECURITY WARNING:**

If you leave the bot port open to the entire internet others may gain access to sending their own discord messages through your bot. Either close the port or read the note above for info on how to run the bot on a different device over the internet securely.

**SECURITY WARNING:**

If you ever reveal the bot token to anyone or post it somewhere where it can be read from the internet you need to reset it immediately. It gives others full access to the bot's Discord account so they can use it to do whatever they want with your Discord server, including deleting it. 

It is also highly recommended to make sure the bot only has the necessary Discord permissions and no more in order to limit the damage if you accidentally post your bot token somewhere.

## Bot setup:

First of all you need to create a Discord bot and add it to your server from here: https://discordapp.com/developers/ 

This is very simple, and you can follow [this guide](https://github.com/reactiflux/discord-irc/wiki/Creating-a-discord-bot-&-getting-a-token).

## Config setup:

The different options are described in the config. Get Discord IDs by turning on developer mode in Discord and right clicking on a server or user. RoleIDs cannot be gained as easily through Discord so they are displayed when the bot starts.

```yaml
# The bot token from https://discordapp.com/developers/
token: "add-your-token-here"

# Prefix for discord commands
prefix: "+"

# Port to listen on, this has to be the same as the "bot port" in the plugin config and all bots you run have to have different ports or they will clash.
listeningPort: 8888

# Channel to post the bot status messages in
statusChannels: [ "add-channel-id-here", "add-channel-id-here" ]

# The channels where bot commands can be used
commandChannels: [ "add-channel-id-here", "add-channel-id-here" ]

# Log more messages to the console, useful for debugging
verbose: false

# Message cooldown, number of milliseconds to wait between sending messages. Use this if your server sends too many messages for the bot to keep up. (Bot will get delayed if it hits more than 5 messages per 5 seconds)
cooldown: 1000

# Message cooldown in milliseconds, use this if you want to keep players from ghosting by looking at the Discord channel while they play.
delay: 0

# Set permissions for discord roles here, the list names are the names of the discord roles and the list items are the first word of a command. Discord admins have access to all commands.
permissions:
    "add-role-id-1-here": # An everyone role example
        - list
    "add-role-id-2-here": # A donator role example
        - vs_whitelist
        - syncrole
        - unsyncrole
    "add-role-id-3-here": # A moderator example
        - syncrole
        - ban
        - unban
        - kick
        - roundrestart
        - hidetag
        - showtag
        - vs_reload
        - vs_enable
        - vs_disable
        - scpd_reload
        - scpd_unsync

# You need to enter your server id here to use role syncing, this will also show your server's roleIDs on startup
serverID: "add-server-id-here"
```

Run the bot using:
```yaml
node SCPDiscordBot.js
```

## If you have followed all the steps you should now have a working Discord bot, otherwise contact me in Discord.