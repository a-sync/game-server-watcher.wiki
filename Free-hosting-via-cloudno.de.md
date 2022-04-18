You can fork (copy) this repo on github, and automatically deploy your configuration or other changes as a cloud service.

# Create and setup github repo
1. click the [fork button](https://github.com/a-sync/game-server-watcher/fork) to create your own copy of game-server-watcher  
   ![fork button](https://user-images.githubusercontent.com/14183614/163845110-51830bd1-2ff7-4b21-b2d4-2fe6097268cc.png)
1. go to the repo _Settings > Actions > General_: allow all actions (if no confirmation comes up, disable then re-enable all actions)  
   ![image](https://user-images.githubusercontent.com/14183614/163846104-ef75f8ac-285a-4971-b70c-c173954df160.png)

# Create your free cloudno.de account
1. register account at https://cloudno.de/signup/basic  
   ![free basic](https://user-images.githubusercontent.com/14183614/163844532-42379ba8-aa6d-4d0e-b95a-b79e7510f5ca.png)
1. create a new app: https://cloudno.de/myapps?new  
   _(make sure to set the latest node.js version and leave server.js as entry point)_
1. fill out all the details then click on **Provision app**

# Setup environmental variables for your application
1. go to _[Application](https://cloudno.de/myapps) > Manage > Environment_
1. create `DATA_PATH` env var with value `/mnt/` in cloud app env  
   ![new env var](https://user-images.githubusercontent.com/14183614/163844856-64355103-72ff-44b4-a81a-a8fb74496594.png)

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
   ![secrets - actions](https://user-images.githubusercontent.com/14183614/163845816-4eab4923-4b64-4687-ae2d-9df5986ae4d6.png)  
   ![new secret](https://user-images.githubusercontent.com/14183614/163845971-db814b3c-141a-4df6-8838-7bebbb9dcc70.png)

# Edit cloud branch, configure and deploy the service
_**Protip:** Use the dot (.) key to open your code in github.dev web-based editor when browsing github!_

1. switch to the `cloud` branch of your fork (`git checkout -b cloud`)  
   ![branch selector](https://user-images.githubusercontent.com/14183614/163846288-c34fda15-508e-433f-a280-3758d176e13c.png)
1. edit `./config/default.config.json` file and save it
1. commit and push your changes (`git add . && git commit -m :shipit: && git push origin cloud`)

_You can also just use the edit this file (pencil icon) button to make changes to the default config file, just make sure to switch to the `cloud` branch to have it automatically deployed!_  
![pencil icon](https://user-images.githubusercontent.com/14183614/163846561-90bf4d6e-cf26-4f9f-90de-631577994e55.png)

Commiting your changes and pushing your commits to github on the `cloud` branch will trigger github actions to push your files to cloudno.de and restart the service.  
![gh action pending](https://user-images.githubusercontent.com/14183614/163845719-43e318dc-4640-493f-944f-0cd5523c81bf.png)

