Adding proxies allows the bot to spread all accounts onto multiple IPs which reduces the amount of requests on one IP and therefore the probability of getting an IP cooldown (`HTTP error 429`).  
  
This means that you'll probably also be able to reduce your `commentdelay` to comment more quickly.  
  
  
Adding proxies is quite simple:  
- Create a `proxies.txt` file in the bot folder  
- Open the file with a text editor  
- Add as many HTTP proxies as you wish line per line  
- Save the file and start the bot  
  
The bot will automatically spread all your bot accounts over all available proxies (your own IP will also be used).  
  
Your proxies should be in this format: `http://user:pass@1.2.3.4:8081`  

Please note that Steam might block some proxy providers.  
I personally have no experience where to buy working proxies so I sadly can't make any recommendations.  