## Global bans
If you see a global ban in your serverlog, do not worry. A global ban is where a user account is banned in every server the bot is currently in that it has permission to. These are usually done when an incredibly dangerous individual or bot is found to have been causing damage and are performed by the owner of the mod bot at their discretion. You will be able to unban the affected user from your server bans list still if you wish.

## Adding your bot to a server
Replace `CLIENTID` in this link with the client id on your [application page](https://discordapp.com/developers/applications/me) then paste it in your web browser: `https://discordapp.com/oauth2/authorize?client_id=CLIENTID&scope=bot&permissions=536345663`

**Note**: You must have "Manage Server" permission to add a bot account to a server and the bot needs the permissions set on the oauth page to function properly.

## Tokens
A token represents a message. One token = one message. The token reset time is how long until a user's tokens are set back to the set token amount.

Example: Tokens = 4 and Token reset time = 5. A user can send 4 messages every 5 seconds. If this limit is exceeded and ratelimiting is on, then the user will be rate limited and later spam flagged if they continue.