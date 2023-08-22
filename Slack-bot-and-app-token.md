# How to get it
You can follow the official documentation here: https://slack.dev/bolt-js/tutorial/getting-started#create-an-app  

---

1. go to slack API apps and create a new app _From an app manifest_ https://api.slack.com/apps/  
![create new app](https://github.com/a-sync/game-server-watcher/assets/14183614/3d037f1e-4a24-4d77-bbea-438ba7d9dde4)
1. Copy and paste the YAML manifest from below:  
```yaml
display_information:
  name: Game Server Watcher
  description: A simple discord/telegram/slack bot that can be hosted on a free service to monitor your game servers and players in style 😎
  background_color: "#440088"
features:
  bot_user:
    display_name: Game Server Watcher
    always_online: false
oauth_config:
  scopes:
    bot:
      - chat:write
      - app_mentions:read
      - channels:history
      - commands
      - reactions:read
settings:
  event_subscriptions:
    bot_events:
      - app_mention
      - message.channels
  interactivity:
    is_enabled: true
  org_deploy_enabled: false
  socket_mode_enabled: true
  token_rotation_enabled: false
```

# Inviting the bot and giving permissions
1. hit the _Install to workspace_ button  
![installing to workspace](https://github.com/a-sync/game-server-watcher/assets/14183614/39e1e3bf-4512-49ce-b461-d53f318c3b58)
## App token
1. go to _Basic Information_ scroll down to _App-Level Tokens_ and hit the _Generate Token and Scopes_ button to generate an app-level token
1. give it a name and add the `connection:write` scope, then hit the _Generate_ button and copy your slack app token
![generating app-level token](https://github.com/a-sync/game-server-watcher/assets/14183614/cbcc0016-c13f-41f5-8377-ebbebdb55eae)
## Bot token
1. go to _OAuth and Permissions_ and copy the _Bot User OAuth Token_  
![bot token](https://github.com/a-sync/game-server-watcher/assets/14183614/94122d65-1897-45bf-985e-84c61574629b)

# Environmental variables
Set your app token as the value of the `SLACK_APP_TOKEN` env var and your bot token as the value of `SLACK_BOT_TOKEN` env var to enable slack bot features.

# GSW Control Panel options
Each server can have multiple channels to post and update the server status message to. The channels are identified by the channel ID.  
The simplest way to get a slack channel ID is to right click on the channel name, then go to _View channel details_ and scroll down to the very bottom where you can copy the _Channel ID_.