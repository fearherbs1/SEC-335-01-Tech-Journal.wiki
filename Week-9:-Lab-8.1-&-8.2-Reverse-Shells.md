# Reflection 10/29/2021
This week we took a deeper dive into web and reverse shells. This was once again a nice and fun week. While simple PHP web shells can get the job done, an obfuscated one can be a much better solution, as it makes it much harder to get caught. 

# Lab 8.1 Notes Weevely PHP reverse Shell
Weevely is a nice tool that we can use to generate and connect to a discrete PHP web shell.   

To generate a Webshell:  
`weevely generate {password} {output file}`  

Then once we drop the shell on a host, we can connect to it using the following:  
`weevely  {URL Path to webshell} {password}`    

