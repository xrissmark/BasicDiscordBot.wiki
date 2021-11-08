Fulfil the .env file with the following information:
  
### TOKEN  
Your bot Token.  
**Value:** `string`
  
### CLIENT_ID  
Your bot Application/Client ID.  
**Value:** `string`
  
### GUILD_ID  
Guild ID required for dev tests. To see more information on how to obtain it, consult the [Wiki page about it](https://github.com/xrissmark/BasicDiscordBot/wiki/Finding-your-Channel-ID).  
**Value:** `string`
  
### ENV_TYPE  
Due to Discord servers having 1h cooldown to register your commands again, you can set this to dev to use bot permissions on guild provided with GUILD_ID, to create commands. More information about this is [here](https://discordjs.guide/interactions/registering-slash-commands.html#global-commands), on the tip.  
**Value:** `dev` or `prod`