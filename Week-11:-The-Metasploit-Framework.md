# 11/19/2021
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

Every exploit has options that need to be set. To see these type:  
`show options`  

![](https://i.imgur.com/sRE5qcI.png)

To set these options use the following syntax:  
`set {option name} {value}`  

So in this case one example would be:  
`set RHOSTS 192.168.1.100` 

Once all desired options are set, execute the exploit by running:  
`exploit`  

Note: Metasploit has other auxiliary modules such as scanners these are started by the same "exploit" command

If you were successful you will obtain a meterperter shell on the box! 

# Merterperter shell Useage

A merterperter shell is not your normal reverse shell, as it can fully interact with the MSF console. Here are a few things to keep in mind:

Help Menu: `?`  
Shutdown session: `exit`  
Send session to the background: `background`  
List all sessions: `sessions -l`  
enter a background session: `session -i {session #}`  
spawn a shell on the system: `shell`  
upgrade shell to merterperter shell: `session -u {session #}`  



