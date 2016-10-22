### Commands for the bot
**All commands must start with the command prefix you set for the bot and by default its `!!`; if its something else, change the !! to the correct one in the commands below. ie `!!kick`**. All placeholder text is in brackets. Reasons are _not_ required for moderator actions, just don't add it to your message. For example: `!!ban @jjMadden`


## Commands for that the normal user can use
* `!!register`: Start the registration process to get the bot working on your server
* `!!joinserver`: Get the discord OAuth2 invite link for the bot
* `!!url`: Get the discord OAuth2 invite link for the bot
* `!!help`: Get a link to this page
* `!!ping`: Test the bot's responsiveness
* `!!info`: Returns information about the bot
* `!!serverinfo`: PMs info about the server to you
* `!!stats`: Returns information about the bot's current uptime
* `!!ban`: Bans a specified user. Usage: `ban @[User] "[reason]"`
* `!!forceban`: Bans multiple users at once. Usage: `forceban [id1, id2, id3, etc] "[reason]"`
* `!!softban`: Bans a user and then immediately unbans them. Usage: `softban @[User] "[reason]"`
* `!!tempban`: Bans a user, then unbans them after a set time. Usage: `!!tempban @[User] [time] "[reason]"`
* `!!kick`: Kicks a specified user. Usage: `!!kick @[User] "[reason]"`
* `!!role`: Gives or removes a role from a specified user. Usage: `!!role [+ or -] @[User] "[role name]" "[reason]"`
* `!!rolecolor`: Changes the color of a role to a given color. Usage: `!!rolecolor "[role name]" "[hex code with #] "[reason]"`
* `!!mute`: Adds a user to the "Muted" role (if made). Usage: `!!mute [+ or -] @[User] [time (blank for ∞) "[reason]"]`
* `!!slowmode`: Make users only able to talk every _ seconds in a channel. Usage: `!!slowmode #[channel] [time between msgs] "[reason]"`    0 to turn off
* `!!ignore`: Ignore a channel from checks. Usage: `!!ignore [+ or -] #[channel] "[reason]"`
* `!!serverlog`: Sets a log for server interactions. Usage: `!!serverlog [set true false] [if set; #channel] "[reason]"`
* `!!modlog`: Records moderator actions. Usage: `!!modlog [set true false] [if set; #channel] "[reason]"`
* `!!ratelimit`: Limits the amount of messages per second. Usage: `!!ratelimit [true false] "[reason]"`
* `!!dupeletters`: Limits duplicating letters. Usage: `!!dupeletters [true false] "[reason]"`
* `!!dupemessages`: Limits duplicating messages. Usage: `!!dupemessages [true false] "[reason]"`
* `!!twitchemotes`: Limits using twitch emotes. Usage: `!!twitchemotes [true false] "[reason]"`


## Commands for bot owner
* `!!dropdeadbeats`: Leave all servers that have not registered their bot
* `!!servers`: List all servers the bot is on
* `!!blserver`: Blacklists a server from the bot joining. Usage: `!!blserver [server ID]`
* `!!globalban`: Bans a specified user on all servers the bot is present on; **USE CAUTION WITH THIS**. Usage: `!!globalban [userID] [reason (no quotation marks)]`
* `!!shutdown`: Power off the bot. Will need to be restarted from SSH
* `!!remind`: Send a reminder message to all servers who have not registered
