# Reflection 10/29/2021


# Lab 8.1 Notes Weevely PHP reverse Shell
Weevely is a nice tool that we can use to generate and connect to a discrete PHP web shell.   

To generate a Webshell:  
`weevely generate {password} {output file}`  

Then once we drop the shell on a host, we can connect to it using the following:  
`weevely  {URL Path to webshell} {password}`    

