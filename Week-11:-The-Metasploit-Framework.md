# 11/23/2021
Today we took a look into the Metasploit framework and used it against some of our old targets. This tool definitely speeds up the process and makes things easier, but I am happy we learned how to crack these boxes manually before using a tool to do so. While tools are nice to use, if they break or something goes wrong, knowing how to do things manually can save your butt.


# MSF Usage:

Start metasploit:  
`msfconsole`  

Search for exploits:   
`search {search terms}`  
you can search for services, version numbers anything.  

Here is an example search, note the exploit ratings and date of release, these can be very important when searching for exploits:   
![](https://i.imgur.com/zeAnj1W.png)


If we find an exploit we want to use we type `use` and then the number on the left after a search or the full name.  
for example:  
`use 6`  

This will put us in the exploit menu:  
by default a merterperter shell will be selected as the payload:
![](https://i.imgur.com/oMB7pMA.png)   




  

