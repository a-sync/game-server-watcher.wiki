You can fork (copy) this repo on github, and automatically deploy your configuration or other changes as a cloud service.

# Create and setup github repo
1. click the [fork button](https://github.com/a-sync/game-server-watcher/fork) to create your own copy of game-server-watcher
1. go to the repo _Settings > Actions > General_: allow all actions (if no confirmation comes up, disable then re-enable all actions)

# Create your free cloudno.de account
1. register account at https://cloudno.de/signup/basic
1. create a new app: https://cloudno.de/myapps?new  
   (make sure to set the latest node.js version and leave server.js as entry point)
1. provision app

# Setup environmental variables for your application
1. go to _[Application](https://cloudno.de/myapps) > Manage > Environment_
1. set `DATA_PATH` with value `/mnt/` in cloud app env

Check the [default.env](https://github.com/a-sync/game-server-watcher/blob/master/default.env) file for all available options.  

Refer to the wiki on how to get tokens for:
 * [steam](https://github.com/a-sync/game-server-watcher/wiki/Steam-Web-API-key)
 * [discord](https://github.com/a-sync/game-server-watcher/wiki/Discord-bot-token)
 * [telegram](https://github.com/a-sync/game-server-watcher/wiki/Telegram-bot-token)

# Create authenticated cloudno.de app repo URL
1. go to _[Application](https://cloudno.de/myapps) > Manage_
1. copy _HTTPS Clone URL_ from details
1. go to _[Account settings](https://cloudno.de/account#admin) > API Tokens_ and save your token
1. add username and token as authentication to the URL like this: `https://username:secrettoken@git.cloudno.de/git/username/xyz`
1. go to the forked repo on github: _Settings > Secrets > Actions_ and create `CLOUDNODE_REPO_URL` secret with the full URL

# Edit cloud branch, configure and deploy the service
_**Protip:** Use the dot (.) key to open your code in github.dev web-based editor when browsing github!_

1. switch to the `cloud` branch of your fork (`git checkout -b cloud`)
1. edit config/default.config.json and save it
1. commit and push your changes (`git add . && git commit -m :shipit: && git push origin cloud`)

_You can also just use the edit this file button to make changes to the default config file, just make sure to switch to the `cloud` branch to have it automatically deployed!_

Commiting your changes and pushing your commits to github on the `cloud` branch will trigger github actions to push your files to cloudno.de and restart the service.
