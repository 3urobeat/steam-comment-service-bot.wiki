# Errors, FAQ & Common problems
This is a documentation of all bot errors and all steam errors I know and is therefore always under construction. 🚧  
You can search for your error on this page by pressing `CTRL+F` in your browser.  
If you can't find your error and need help, please open a new [issue.](https://github.com/HerrEurobeat/steam-comment-service-bot/issues/new/choose)  
<br />
Please remember that the steam errors list is incomplete and the descriptions are only assumptions as there is no proper documentation from steam and sometimes errors seem to thrown randomly. The list only contains errors I have encountered and think to know what they mean.  
<br />
Bot errors are errors that are being directly returned from my bot, not from steam. I created this documentation so that my bot doesn't suffer the same fate as the steam errors.

* [Bot Errors](#bot-errors)
* [Steam Errors](#steam-errors)
* [FAQ/Common problems](#faqcommon-problems)

## Bot Errors:  
| Error message | Description |
| ---- | ---- |
`The bot is currently waiting for the last requested comment to be finished in order to download an update! Please wait a moment and try again.` | The bot found an available update and is waiting for the last comment process to be finished in order to install the update and restart. Please wait until the bot restarted before requesting a comment.
`The bot owner set this command to owners only.` | The bot owner set `'allowcommentcmdusage'` in the config to false and you are not an owner (your steam64id is not in the config ownerid array).
`You requested a comment in the last x minutes. Please wait the remaining x x.` | Your last comment request is more recent than the `'commentcooldown'` in the config.json file. Please wait for your cooldown to expire before requesting again. As the owner you can also do [!resetcooldown.](https://github.com/HerrEurobeat/steam-comment-service-bot/wiki/Commands-documentation)  
`You are currently recieving previously requested comments. Please wait for them to be completed.` | You recently requested comments which are still not all sent yet. This error can't be bypassed by any setting or user. 
`Someone else requested a comment in the last xms. Please wait a moment.` | The last comment request of another user is more recent than the `'globalcommentcooldown'` in the config.json file.  
`You can request max. x comments` | You requested a larger amount of comments that are possible. This number depends on how many accounts are logged in.  
`This is not a valid profileid` | You have provided an steam64id that doesn't seem to exist.  
`Specifying a profileid is only allowed for bot owners.` | You can only comment on another profile when your steam64id is in the ownerid array. | 

  
## Steam Errors:
Please don't take all error descriptions for granted. Steam sometimes seems to throw random errors that might not actually have an impact or have completely different reasons.  
<br /><br />
| HTTP Errors |
| ----- |
`Error: HTTP Error 403`: Steam denied your request. Why? I don't know for sure.  
`Error: HTTP Error 429`: You have made too many requests to steam and got a cooldown. Just wait a few minutes and then try again.  
`Error: HTTP Error 502`: The steam servers seem to have a problem/are down. Check [steam server status.](https://steamstat.us)  
`Error: HTTP Error 504`: The steam servers are slow atm/are down. Check [steam server status.](https://steamstat.us)  
  
You can find all HTTP status codes here: [Wikipedia](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)
<br /><br />
| Other Errors | Description |
| ----- | ----- |
`Error: Unknown error` | As the error already states - the reason is unknown. Just try again.  
`Error: There was a problem posting your comment. Please try again` | Reason unknown - wait a moment and try again.  
`Error: You've been posting too frequently, and can't make another post right now` | The account has made too many comments in a specific time frame. Wait a few minutes and try again.  
`Error: The settings on this account do not allow you to add comments` | The profile's comment section you are trying to comment on is private or your account doesn't meet steams regulations. Read more about steam limitations: [Click](https://github.com/HerrEurobeat/steam-comment-service-bot#steam-limitations)  
`Error: socket hang up` | The steam servers seem to have a problem/are down. Check [steam server status.](https://steamstat.us)  
`Error: Failed loading profile data, please try again later` | The bot couldn't get profile data to prevent other possible errors and give a more precise error. Do not worry, the comment process can still work fine but other preventable errors could occur.
`Error: Already logged on, cannot log on again` | The account is already logged in somewhere. Make sure the bot is not running already and that you aren't logged into them in your browser. Also make sure the bot is not in a .zip anymore.
`Error: To post this comment, your account must have Steam Guard enabled` | You must have at least an email steam guard configured for that account in order to comment on any steam profile.  

## FAQ/Common problems  

**Q: I got a problem/bug that isn't listed here.**  
A: Please open a new [issue](https://github.com/HerrEurobeat/steam-comment-service-bot/issues/new/choose) and describe your problem there!
