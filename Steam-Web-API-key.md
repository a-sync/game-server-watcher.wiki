# How to get it
You need a steam account to acquire one.  
Go to https://steamcommunity.com/dev/apikey to request or revoke your key.  
![steam dev apikey](https://user-images.githubusercontent.com/14183614/167518217-9bfb115c-b8ab-4b8d-a11e-e861abde4494.png)

# Environmental variables
Set your key as the value of the `STEAM_WEB_API_KEY` env var to enable steam API features.

# GSW Control Panel options
Configure the steam app ID field for a game server to enable a backup lookup for the server via the steam API if the gamedig query fails.   
The app ID for games can be found here: https://steamdb.info/apps/  

_Note: The steam API query doesn't return individual player info, only player numbers._
