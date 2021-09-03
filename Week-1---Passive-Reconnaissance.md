This week we had our first class and talked about passive recon.  
This type of recon entails not interacting directly with the target but using the power of the internet to see what we can find out about them.

# Some Methods:
In class, we had an activity where we had to do some passive recon on an medium-sized Vermont company. My group decided to take a look at Cabot.  
Website: https://www.cabotcheese.coop/    

## WHOIS & NS Lookup:
First, we did a quick nslookup lookup of the main domain to see if we could find anything interesting:  
![](https://i.imgur.com/yI0cDhS.png)  

This gave us the IP address.

We also got more information from a whois lookup:

![](https://i.imgur.com/qR8TTKN.png)


## Shodan:
[Shodan](https://www.shodan.io/) is a powerful tool that we can use to get more information on this IP address. We were able to find out a bunch of stuff, like what ports were open, running web services, who was hosting the server and some more dns records:  

![](https://i.imgur.com/b778r88.png)
![](https://i.imgur.com/5okgiM7.png)
![](https://i.imgur.com/HHylZPQ.png)
![](https://i.imgur.com/1FBC8SH.png)

