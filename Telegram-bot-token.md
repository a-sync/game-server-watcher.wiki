# How to get it
You need a telegram account to acquire one.
1. talk to [@BothFather](https://telegram.me/BotFather)
1. click `/newbot` and follow the instructions
1. at the end of the process you should see the token  

You can use `/revoke` when talking to \@BtohFather to invalidate your token at anytime.

# Environmental variables
Set your token as the value of `TELEGRAM_BOT_TOKEN` env var to enable telegram bot features.

# Configuration options
Set the `telegram.chatIds` property for each game server with a list of telegram chat IDs where the telegram bot should post and update the server status message.

The simplest way to get a telegram chat ID is to invite [@getidsbot](https://telegram.me/getidsbot) and use `/start` to make it return (among other data) the chat ID.
