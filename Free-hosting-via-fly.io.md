After you've set up your free accounts on both GitHub and fly.io, launching this app becomes straightforward. You just create your personal copy (fork) of the app on GitHub, and then use GitHub Actions to handle the initial setup and deployment of your app right from GitHub. From then on, all your future updates or adjustments will be deployed automatically.

# Create accounts
## Create GitHub repo
1. click the [fork button](https://github.com/a-sync/game-server-watcher/fork) to create your own copy of game-server-watcher  
   ![fork button](https://user-images.githubusercontent.com/14183614/163845110-51830bd1-2ff7-4b21-b2d4-2fe6097268cc.png)
1. go to the repo _Settings > Actions > General_: allow all actions (if no confirmation comes up, disable then re-enable all actions)  
   ![allow actions](https://user-images.githubusercontent.com/14183614/163846104-ef75f8ac-285a-4971-b70c-c173954df160.png)

## Create your free fly.io account
1. register an account at https://fly.io/app/sign-up  
   ![fly sign up](https://user-images.githubusercontent.com/14183614/221404150-74905467-82d5-4b9c-b4b4-c324cc3cfce3.png)
1. add a payment method to [your personal organization](https://fly.io/dashboard/personal/billing) to enable app deployments
1. go to _Accounts > [Access Tokens](https://fly.io/user/personal_access_tokens)_ and create a new fly API token  
   ![create token](https://user-images.githubusercontent.com/14183614/221404415-9db394ca-61f3-48be-aac4-d81a0c1474ce.png)

# Setup service
## Create required secrets on GitHub
1. go to the forked repo on GitHub: _Settings > Secrets > Actions_
1. create a new secret named `FLY_API_TOKEN`, with the value of the fly API token previously generated  
   ![token secret](https://user-images.githubusercontent.com/14183614/221404551-6af5d837-fe7f-4736-8d1f-ab2c9dfea413.png)
1. create a new secret named `FLY_REGION`, with the value of a [fly region](https://fly.io/docs/reference/regions/) ID  
   ![region secret](https://user-images.githubusercontent.com/14183614/221404856-c027206b-c312-4abf-aa38-4b3bf951326d.png)

## Create fly app from GitHub actions
1. go to the forked repo on GitHub: _Actions > Workflows_ and select _🏗 Create cloud app_
1. use the _Run workflow_ panel on the right and the _Run workflow_ button to create a new fly app and a 1gb volume for it  
   ![create app](https://user-images.githubusercontent.com/14183614/221405178-bcb20c5f-0c16-462d-9d5e-f8e49448c082.png)

## Configure fly app secrets from GitHub actions
1. go to the forked repo on GitHub: _Actions > Workflows_ and select _⚙ Configure cloud app_
1. use the _Run workflow_ panel on the right and the _Run workflow_ button to update the available settings  
   ![configure app](https://user-images.githubusercontent.com/14183614/221405395-39116637-ee48-4dc6-882b-6c698e2c60fb.png)
1. rules for the input fields:
   * empty fields are skipped (no action)
   * fields with the value `-` (minus, dash) delete the secret
   * fields with non empty or `-` value create/update the secret

### Refer to the wiki on how to get tokens for:
 * [steam](https://github.com/a-sync/game-server-watcher/wiki/Steam-Web-API-key)
 * [discord](https://github.com/a-sync/game-server-watcher/wiki/Discord-bot-token)
 * [telegram](https://github.com/a-sync/game-server-watcher/wiki/Telegram-bot-token)
 * [slack](https://github.com/a-sync/game-server-watcher/wiki/Slack-bot-token)

# Deploying the service
## Manually
1. go to the forked repo on GitHub: _Actions > Workflows_ and select _☁️ Deploy to the cloud_
1. use the _Run workflow_ panel on the right and the _Run workflow_ button to deploy the selected branch on demand
![run workflow](https://user-images.githubusercontent.com/14183614/167429909-21060f7c-2570-421e-affb-583719360f24.png)

## Continuous deployment
Pushing commits to GitHub on the `master` branch will trigger GitHub actions to push your files to fly.io and restart the service.  
![GitHub action pending](https://user-images.githubusercontent.com/14183614/163845719-43e318dc-4640-493f-944f-0cd5523c81bf.png)

_**Protip:** Use the dot (.) key to open your code in github.dev web-based editor when browsing GitHub!_
