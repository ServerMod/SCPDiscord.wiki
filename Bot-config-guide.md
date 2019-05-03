## Important bot info:

**Using several SCP:SL servers and only one bot server is not supported. Defy at your own risk.**

The recommended setup is that you run one bot server (with one discord bot each) per SCP:SL server you have. The reason for this is that one discord bot can only send 5 messages per 5 seconds, so if you have lots of servers sending to the same bot it will not be able to keep up.

Also, if you have downloaded the bot directly from the repo rather than from the releases tab you have to rename the config from `default_config.yaml` to `config.yaml`. This is to make sure I or anyone else who adds to this bot don't accidentally post their bot token or other sensitive information in the public repository.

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

# Dictionary of discord roles to be synced to the game, value on the left is the discord role id and the right is the name of the game role they should be granted. (Not the role title but the role designation in the RA config)
# The bot will give players the first role in the list that they have access to so make sure to put the highest ranks in the top of the list.
roleSync: 
    "add-role-id-1-here": "owner"
    "add-role-id-2-here": "moderator"
    "add-role-id-3-here": "donator"
```
Next, open CMD prompt and input
```
pushd (Directory where the .js file is)' Ex. pushd E:\SCPDiscord\SCPDiscord\Bot
```
Then input:
```
node SCPDiscordBot.js
```

## If you have followed all the steps you should now have a working Discord bot, otherwise contact me in Discord.