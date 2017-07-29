### Commands for the bot
**All commands must start with the command prefix you set for the bot and by default its `!!` (AutoMod uses this); if its something else, change the !! to the correct one in the commands below. ie `!!kick` could change to `*kick` if the bot's prefix is `*`**.

***
All placeholder text is in brackets; normal brackets(`[]`) means that info is required, curly(`{}`) means that info is optional. Reasons are _not_ required for moderator actions, just don't add it to your message if you are not going to use them. For example: `!!ban @jjMadden`. When given an option of + or - or true or false, use one, ie `!!ignore + #[channel]` will add the channel to the ignored list and `!!ignore - #[channel]` will remove it.

**Tokens** represent messages. 1 token = 1 message. If you set your tokens at 4 and the token reset at 5 seconds then the user can send 4 messages every 5 seconds at max until they get ratelimited (unless they are whitelisted)


## Commands for normal users

* `!!joinserver`: Get the discord OAuth2 invite link for the bot

* `!!url`: Get the discord OAuth2 invite link for the bot
* `!!help`: Get a link to this page
* `!!ping`: Test the bot's responsiveness
* `!!info`: Returns information about the bot
* `!!stats`: Returns information about the bot's current uptime

## Commands for Moderators
* `!!register`: Start the registration process to get the bot working on your server

* `!!serverinfo`: PMs info about the server to you
* `!!userinfo`: Posts information about a given user. Usage: `!!userinfo @[User]`
* `!!settokens`: Sets tokens a user gets every refresh (they do not stack). Usage: `!!settokens [number of tokens] "{reason}"
* `!!settokenreset`: Sets token reset time; how long until a user's tokens are replenished. Usage: `!!settokenreset [time in seconds] "{reason}"`
* `!!setpunishment`: Punishment for saying a blacklisted word. Usage: `!!setpunishment [ban OR kick OR mute OR nothing] "{reason}"
* `!!setlongtimemember`: Set the amount of time it takes for a user to become a long time member. Usage: `!!setlongtimemember [time in hours (ie 72)] "{reason}"`
* `!!nick`: Sets the nickname for AutoMod on your server. Usage: `!!nick ["name"] "{reason}"`
* `!!setnick`: Sets the nickname of a given user. Usage: `!!setnick @[User] ["Name"] "{reason}"`
* `!!clearnick`: Clears the nickname of a given user. Usage: `!!clearnick @[User] "{reason}"`
* `!!kick`: Kicks a specified user from the server. Usage: `!!kick @[User] "{reason}"`
* `!!ban`: Bans a specified user from the server. Usage: `!!ban @[User] "{reason}"`
* `!!forceban`: Bans a userid even if they are not in the server. Usage: `!!forceban [id] "{reason}"`
* `!!massforceban`: Bans multiple userids at a time even if they are not in the server. Usage: `!!massforceban [id1 id2 id3 etc.] "{reason}"`
* `!!softban`: Bans a user and then immediately unbans them. Effective to kick and purge a user's messages in a timeframe. Usage: `!!softban @[User] "{reason}"`
* `!!tempban`: Bans a user, then unbans them after the set time. Usage: `!!tempban @[User] [time in seconds] "{reason}"`
* `!!unban`: Unbans a userid from the server. Can specify multiple ids at once by adding a space between them. Usage: `!!unban [userid(s)] "{reason}"`
* `!!role`: Gives or removes a role from a specified user. Usage: `!!role [+ or -] @[User] "[role name]" "{reason}"`
* `!!rolecolor`: Changes the color of a role to a given color. Usage: `!!rolecolor "[role name]" "[hex code with #]" "{reason}"`
* `!!mute`: Adds a user to the "Muted" role (if made). Usage: `!!mute [+ or -] @[User] {time in seconds (blank for infinite)} "{reason}"`
* `!!blacklist`: Ban a word or phrase from being said in chat. Usage: `!!blacklist [+ OR -] ["Word"] "{reason}"
* `!!modlist`: Gives access to all AutoMod moderation command for user or role. Usage: `!!modlist [+ OR -] [@User OR "Role Name"] "{reason}"`
* `!!whitelist`: Allows a user or role to bypass the spam filter. Usage: `!!whitelist [+ or -] [@User OR "Role Name"] "{reason}"
* `!!slowmode`: Make users only able to talk every so ammount of seconds in a channel. Usage: `!!slowmode #[channel] [time between msgs in seconds] "{reason}"`    0 to turn off
* `!!ignore`: Ignore a channel from checks. Usage: `!!ignore [+ or -] #[channel] "{reason}"`
* `!!serverlog`: Sets a log for server interactions. `set` for specifying a channel, true/false to toggle use. Usage: `!!serverlog [set or true or false] [if using set; #channel] "{reason}"`
* `!!modlog`: Records moderator actions.  `set` for specifying a channel, true/false to toggle use. Usage: `!!modlog [set or true or false] [if set; using #channel] "{reason}"`
* `!!ratelimit`: Limits the amount of messages per second based on token amounts set. Usage: `!!ratelimit [true or false] "{reason}"`
* `!!dupeletters`: Limits duplicating letters. Usage: `!!dupeletters [true or false] "{reason}"`
* `!!dupemessages`: Limits duplicating messages. Usage: `!!dupemessages [true or false] "{reason}"`
* `!!twitchemotes`: Limits using twitch emotes. Usage: `!!twitchemotes [true or false] "{reason}"`
* `!!purge`: Purges a set number of messages from a channel or user in the channel. Usage: `!!purge [number of messages] {@user} "{reason}"`   When specifying the number of messages for a user purge, the number is how many messages the bot **looks through** to find them. Not the (ex. 10) most recent messages from them.
* `!!snailpurge`: Purges a set number of messages from a channel or user in the channel one by one. Usage: `!!snailpurge [number of messages] {@user} "{reason}"`   When specifying the number of messages for a user purge, the number is how many messages the bot **looks through** to find them. Not the (ex. 10) most recent messages from them.
* `!!perms`: Overrides the server's permissions for a given command. Can explicitly `allow` or `deny` a command to a user or role regardless if they are modlisted or not. Use `clear` to remove all exceptions for a role or user. **Use caution with this as you can mess up your ability to use the bot!** Usage: `!!perms [allow OR deny OR clear] [command (do not include when using clear)] [@User OR "Role Name"]`

## Commands for bot owner
* `!!dropdeadbeats`: Leave all servers that have not registered their bot
* `!!servers`: List all servers the bot is on.
* `!!blserver`: Blacklists a server from the bot joining. Usage: `!!blserver [server ID]`
* `!!globalban`: Bans a specified user on all servers the bot is present in both currently, and in the future; **USE EXTREME CAUTION WITH THIS, IT CAN CAUSE DAMAGE**. Usage: `!!globalban [userID] [reason]`
* `!!massglobalban`: Bans a specified list of users from all servers the bot is present in both currently, and in the future; **USE EXTREME CAUTION WITH THIS, IT CAN CAUSE DAMAGE**. Usage: `!!massglobalban "[reason. (use quotes)]" id1, id2, id3` etc
* `!!shutdown`: Power off the bot. Will need to be restarted from shell.
* `!!remind`: Send a reminder message to all servers who have not registered.
* `!!changename`: Changes the name of the bot. Usage: `!!changename ["Name"]
* `!!setavatar`: Changes the avatar of the bot. Usage: `!!avatar ["link to image"]
* `!!lurk`: Force the bot to idle and not respond to messages or log events on the server the command was used (Aka making it a vegetable). **There is no reversal unless you delete the server's config**.
* `!!eval` / `!!exec`: Send the bot input command and get a response/output (Usually for testing code). Usage: `!!eval ["eval string"]`