Once you have set up the bot, you need to tell it which server(s)/guild(s) you want it to be in. To invite the bot manually, you go to the page:

https://discordapp.com/oauth2/authorize?&client_id=XXXXXXXscope=bot

**NOTE:** Replace the XXXXXXX with the client id of your bot (found on the [Discord developer page](https://discordapp.com/developers/applications/me) and will be a series of numbers.

From there, you should be shown a list of servers/guilds you have server management permissions to (those are the servers you can add a bot manually). Pick the one(s) you want to add your bot to and Authorize it.

If you now go in the server where new users have access to (usually #General), then you should see the bot account there being offline.

To give it life, open your console (e.g. Command Prompt on Windows or bash on Linux) and go to the directory containing MarshtompBot.tcl (e.g. `cd Desktop/DiscordBot` on Windows). Start a Tcl shell session with the command `tclsh`.

Then execute the command: `source MarshtompBot.tcl`

Your bot should get online shortly after and you can finally start interacting with it.