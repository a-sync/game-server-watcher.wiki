# How to get it
You need a discord account to acquire one.

1. create an app on the developer portal https://discord.com/developers/applications
1. go to _Application > Settings > Bot_ and create the bot for your application
1. under the bots name you should see a token or an option to reset the token  
![discord bot token](https://user-images.githubusercontent.com/14183614/167413424-93c0068d-76a1-4e22-951e-000e430d6666.png)

# Inviting the bot and giving permissions
1. go to _Application > Settings > Bot_
1. under Privileged Gateway Intents check message content intent
1. under _Application > Settings > OAUTH2 > URL generator_ check bot from scopes, then create bot invite link with the following permissions: **Read Messages / View Channels, Send Messages, Embed Links, Read Message History, Add Reactions** (85056)
1. copy the generated URL into your browser and open it to invite the bot to your servers (guilds)  
![discord bot invite url](https://user-images.githubusercontent.com/14183614/167423190-9e9a39a1-86a2-42e9-b8ea-0b64fb01000a.png)

# Environmental variables
Set your token as the value of the `DISCORD_BOT_TOKEN` env var to enable discord bot features.

# GSW Control Panel options
Each server can have multiple channels to post and update the server status message to. The channels are identified by the channel ID.  
The simplest way to get a discord channel ID is to enable developer mode in settings, then right clicking on the channel name will give you the _Copy ID_ option.
