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

## Google Dorking / Google Hacking:
Next, we used advanced search queries to see what else we could see was hosted on the website.  
We found quite some interesting PDFs, including some that were supposed to be confidential, and some with some names that could possibly be targeted for a hack. Even whole detailed maps of some of the farms with ecological data:

The query we used was: `site:www.cabotcheese.coop filetype:pdf`  

![](https://i.imgur.com/qQXy5RY.png)
![](https://i.imgur.com/7MfJAwc.png)
![](https://i.imgur.com/Ko5lPz5.png)
![](https://i.imgur.com/HqxksPD.png)
![](https://i.imgur.com/OSvEVoB.png)

## DNSrecon:
We were also able to get a bit more information with DNSrecon:  
![](https://i.imgur.com/NFQGBps.png)

## Netcraft:
The tool Netcraft gave us some more information about the type of server that was hosted at that IP address as well as some more data about the site:  

![](https://i.imgur.com/sE3z3ci.png)
![](https://i.imgur.com/R2ydZu1.png)



## Conclusion

It was quite amazing what we were able to find in a measly 30 min by only looking at public sources and using google.  