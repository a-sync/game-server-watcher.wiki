You can fork (copy) this repo on github, and automatically deploy your configuration or other changes as a cloud service.

# Part 1: create and setup https://cloudno.de/ repo
1. register account
1. create app: https://cloudno.de/myapps?new (make sure to set the latest node.js version and leave server.js as entry point)
1. provision app
1. copy https git URL from app
1. go to profile and save your token (https://cloudno.de/account --> API tokens)
1. add username and token as authentication to the URL like this: `https://username:secrettoken@git.cloudno.de/git/username/xyz`; save it for later use on (github)
1. go to application --> manage --> environment
1. set DATA_PATH=/mnt/ in cloud app env
1. go to the forked repo on github: settings --> secrets --> actions and setup CLOUDNODE_REPO_URL secret with the full URL

# Part 2 (optional): create and invite discord bot and get token
1. create app (https://discord.com/developers/applications)
1. create bot
1. under the bots name you should seee a token or an option to reset token
1. check message content intent
1. oauth2 --> url generator --> check bot as scopes; create bot invite link with permissions: view channels, send messages, message history, embed links, add reaction (85056),
1. invite bot to servers (guilds)
1. create bot auth token, copy it
1. setup DISCORD_BOT_TOKEN in cloud app env
1. //CONFIG: find and copy then setup channel ids in config

# Part 3 (optional): create telegram bot and get token
//TODO: get token from botfather and setup as TELEGRAM_BOT_TOKEN in cloud app env; get chat id from getidsbot and setup chat ids in config

# Part 4 (optional): create steam web api key
1. Request a web api key and configure it as STEAM_WEB_API_KEY in cloud app env; set appId fields in config

# Part 5: create and setup github repo
1. hit fork button
1. repo settings page --> actions --> general: allow all actions (if no confirmation comes up, disable then re-enable all actions)
Part 6: edit cloud branch, configure and deploy the service
Protip: Use the dot (.) key to open your code in github.dev web-based editor when browsing github!
1. switch to the cloud branch of your fork; (git checkout -b cloud)
1. create a new config file (and setup GSW_CONFIG in cloud app env to point to it) or edit config/default.config.json and save it
1. commit and push your changes (git add . && git commit -m :shipit: && git push origin cloud)

You can also just use the edit this file button to make changes to the default config file, just make sure to switch to the cloud branch to have it automatically deployed!

Commiting your changes and pushing your commits to github will trigger github actions to push your files to cloudno.de and restart the service.