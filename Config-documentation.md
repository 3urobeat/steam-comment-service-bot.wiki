# Config  
This is the full documentation to customize your `config.json`.  
  
**Note:** You don't need to change any values except the owner and ownerid values. Everything else is configured to work out of the box but there might be better settings for your specific situation. Recommendation: Try the default values and customize them if you get errors/problems.  
  
  
| Key           | Usage            | Description  |
| ------------- | ---------------- | ------------ |
| _help_ | String | No functionality. Links directly to here to provide easily accessible explanations. |
| disableautoupdate | true or false | Disables auto updates. **Setting to true is not recommended!** Default: false | 
| commentdelay  | Number in ms | Adds a delay between each comment to prevent a cooldown from steam. Default: 7500
| allowcommentcmdusage | true or false | Allows other users to use the !comment command or restrict it to the owner. **ownerid needs to be set in config!** |
| skipSteamGuard | true or false | When true, the bot will skip all accounts that require a steamGuard to be typed in when logging in. Default: false |
| commentcooldown | Number in min | Applies this cooldown in minutes to every user who used the !comment command to prevent spam. Set to 0 to disable cooldown. Default: 5
| globalcommentcooldown | Number in min | Applies this cooldown in milliseconds to every comment command usage to prevent getting a cooldown from steam. The user specific commentcooldown will still be applied. Set to 0 to disable. Default: 90000 |
| repeatedComments | Number | Removed functionality in 2.10.4 and replaced by maxComments. Key will be removed in the next update and only exists to transfer your settings to the new key. |
| maxComments | Number | Defines how many comments a normal user can request from your bot. Will automatically use accounts multiple times if it is greater than the amount of accounts logged in. |
| maxOwnerComments | Number | Defines how many comments owners can request (every user in the ownerid array). Will automatically use accounts multiple times if it is greater than the amount of accounts logged in. |
| randomizeAccounts | true or false | Defines if the order of accounts used to comment should be random. Default: false |
| unfriendtime  | Days | Number of days the bot will wait before unfriending someone who hasn't requested a comment in that time period except the owner. Set to 0 to disable. |
| playinggames  | ["custom game", game id, game id, ...] | This custom text will be shown on your profile as the name of a game you are playing. The bot will play the set game ids. |
| childaccplayinggames | ["custom game", game id, game id] | Same behaviour ad functionality as playinggames but sets the status and games for all child accounts. |
| yourgroup     | "url to group" | Advertise your group with the !group command. Leave it empty (like this: "") to disable the command. |
| botsgroupid   | "url to group" | All bot accounts will join this group. Disable this feature by leaving the brackets empty (like this: ""). |
| acceptgroupinvites | true or false | Defines if the bots will accept group invites from other users. A group invite from the main bot will always be accepted. |
| owner         | "url to profile" | Advertise your own profile with the !owner command. Leave it empty (like this: "") to disable the command. |
| ownerid       | ["profile id1", "id2"] | Needs to be set to enable different bot owner only features. You can set multiple ids like in the example to have multiple owners. |
| enableevalcmd | true or false | The eval command allows the botowner to run javascript code from the steam chat. **Warning: This can harm your machine! Leave it to false if you don't know what you are doing!** Default: false |
| enableurltocomment | true or false | Enables or disables the webserver to request comments via URL and to view the log from your browser. Default: false |