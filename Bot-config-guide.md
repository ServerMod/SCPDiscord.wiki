## Bot config guide:

First of all you need to create a bot and add it to your server from here: https://discordapp.com/developers/ 

This is very simple, and you can follow [this guide](https://github.com/reactiflux/discord-irc/wiki/Creating-a-discord-bot-&-getting-a-token).

If you have downloaded it directly from the repo rather than from the releases tab you have to rename the config from `default_config.json` to `config.json`. This is to make sure I or anyone else who adds to this bot don't accidentally post their bot token or other sensitive information in the public repository.

The different options are described in the config:

```yaml
# The bot token from https://discordapp.com/developers/
token: "add-your-token-here"

# Prefix for discord commands
prefix: "+"

# Port to listen on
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
    add-role-id-here: # An everyone role example
        - list
    add-role-id-here: # A donator role example
        - vs_whitelist
        - syncrole
        - unsyncrole
    add-role-id-here: # A moderator example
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
rolesync: 
    add-role-id-here: "owner"
    add-role-id-here: "moderator"
    add-role-id-here: "donator"
```

Get IDs by turning on developer mode in discord and right clicking on a server or user. RoleIDs cannot be gained through Discord so they are displayed when the bot starts.