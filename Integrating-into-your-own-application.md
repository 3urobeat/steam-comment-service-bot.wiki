If you would like to integrate the comment command into your own application or you just don't want to deal with the Steam Chat then that is no problem! This can easily be done by pinging an URL.  

First make sure that you started the bot at least once.  
Go into your `plugins` and then `steam-comment-bot-webserver` folder, open `config.json` with a text editor, set `enabled` to `true` and save the file.   and set If that is the case and you start the bot then you should see a message like this:
```
EnableURLToComment is on: Server is listening on port 3034.
Visit it on: localhost:3034
```  

Visit the URL in your webbrowser and you will see a page that instructs you how to use it.  
If your bot is running on a different machine you will need to provide the IP of that machine instead of localhost but I will assume that you know basic networking here. To be able to reach the URL from outside your private network you will need to allow port 3034 in your router's settings and provide your public IP instead of localhost but this should also be basic networking knowledge.  

Requesting comments is very easy now. Just ping the `/comment` page with the required query parameters shown on the page you just opened and the webserver will respond with a HTTP status code and a message.  
Webserver comment requests will bypass the user specific cooldown but not the global cooldown.  
Webserver comment requests will always be credited to the first owner set in the config.  

Example:  
`http://localhost:3034/comment?n=5&id=76561198260031749&key=pc90qtmzfk`  

This will request 5 comments for the steam profile `76561198260031749`.  