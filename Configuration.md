### Setting up the bot config
So now that we are this far, we need a bot account for ModTools to log into. **Note:** You only need to follow these directions if you *did not* use the autoinstaller or the autoinstaller failed.

Go to https://discordapp.com/developers/applications/me and select "New Application"

![](http://i.imgur.com/VhMkZbm.png)

Next we need to make a bot user account and get the bot token

![](http://i.imgur.com/vvQp5OK.png)

Now we need to get the token, click reveal token, then copy the entire string. While we are here, if you want users to be able to add your bot check "Public Bot". However, **do not** check "Require OAuth2 Code Grant", it will break the bot
![](http://i.imgur.com/3fEPoCI.png)


### Owner ID
Navigate to your bot's directory and find `/config/options.txt`. **It should be empty**. Copy the following into it and replace `YOURBOTTOKEN` with the token you just got, and put your discord userid in replace of `YOURUSERID`. You can find your userid by mentioning yourself in any chat, and adding a backslash (\) in front of the @. For example: `\@BillyBob#1234` will output something like `\@<12345678901234567>` in which case `12345678901234567` would be what you put in OwnerID. Change `!!` to the prefix you want for commands:

    [Credentials]
    Token = YOURBOTTOKEN

    [Permissions]
    OwnerID = YOURUSERID

    [Chat]
    CommandPrefix = !!
Go to the bot's main directory again, and goto `automod/constants.py` and open it with a code editor. Add the following line to a new line the top of the file, replacing `YOURBOTUSER` to the bot's user id. You can find your bot's id at [the application page](https://discordapp.com/developers/applications/me) by clicking on the bot app there, then copying the "Client ID".

    BOT_USER_ACCOUNT = YOURBOTUSER