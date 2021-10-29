# Reflection 10/29/2021
This week we took a deeper dive into web and reverse shells. This was once again a nice and fun week. While simple PHP web shells can get the job done, an obfuscated one can be a much better solution, as it makes it much harder to get caught. As with normal web shells, anyone who can capture web traffic can see the malicious commands being sent over the network. We saw this when we tested our old web shell while capturing with wireshark. 

In the next lab, 8.2 we started messing with some reverse shells. We deployed reverse shells on both Linux and Windows hosts, using multiple methods. There is a huge amount of ways you can drop shells on a box once you gain initial access, the possibilities for customization are seemingly endless. I hope later in class we take a deeper dive into a more capable reverse shell such as the meterpreter shell. 

# Lab 8.1 Notes Weevely PHP reverse Shell
Weevely is a nice tool that we can use to generate and connect to a discrete PHP web shell.   

To generate a Webshell:  
`weevely generate {password} {output file}`  

Then once we drop the shell on a host, we can connect to it using the following:  
`weevely  {URL Path to webshell} {password}`    


# Lab 8.2 Notes, Windows and Linux reverse shells.

Launch a Netcat listener on kali on a port:  
`nc -nlv -p {port#}`  





