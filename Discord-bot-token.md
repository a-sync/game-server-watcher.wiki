# How to get it
You need a discord account to acquire one.

1. create an app on the developer portal https://discord.com/developers/applications
1. go to _Application > Settings > Bot_ and create the bot for your application
1. under the bots name you should see a token or an option to reset the token

# Inviting the bot and giving permissions
1. go to _Application > Settings > Bot_
1. under Privileged Gateway Intents check message content intent
1. under _Application > Settings > OAUTH2 > URL generator_ check bot from scopes, then create bot invite link with the following permissions: **Read Messages / View Channels, Send Messages, Embed Links, Read Message History, Add Reactions** (85056)
1. copy the generated URL into your browser and open it to invite the bot to your servers (guilds)

# Environmental variables
Set your token as the value of `DISCORD_BOT_TOKEN` env var to enable discord bot features.

# Configuration options
Set the `discord.channelIds` property for each game server with a list of discord channel IDs where the discord bot should post and update the server status message.

The simplest way to get a discord channel ID is to enable developer mode in settings, then right clicking on the channel name will give you the _Copy ID_ option.
