## Bot config guide:

First of all you need to create a bot and add it to your server from here: https://discordapp.com/developers/ 

This is very simple, and you can follow [this guide](https://github.com/reactiflux/discord-irc/wiki/Creating-a-discord-bot-&-getting-a-token).

If you have downloaded it directly from the repo rather than from the releases tab you have to rename the config from `default_config.json` to `config.json`. This is to make sure I or anyone else who adds to this bot don't accidentially post their bot token or other sensitive information in the public repository.

The different options are described in the config:

```json
{
  "_description": "The bot token from https://discordapp.com/developers/",
  "token": "add-your-token-here",

  "_description": "Prefix for discord commands.",
  "prefix": "+",

  "_description": "Port to listen on.",
  "port": 8888,

  "_description": "Channel to post generic plugin messages in. Everything set to 'default' in the plugin config goes to this channel",
  "genericMessagesChannel": "add-channel-id-here"
}
```

Get the channel ID by turning on developer mode in Discord and right click on the channel. You must add the bot token and channel id for the bot to work.