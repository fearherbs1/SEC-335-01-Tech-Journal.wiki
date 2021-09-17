## 9/17/2021 Reflection
This week we did some work with DNS. we messed around with scanning for DNS servers using our own handmade scripts on Linux and Windows, as well as a quick look into the dig command and how we can do a zone transfer on a vulnerable DNS server.

I learned a bunch about regex, grep, and awk this week. It was definitely a challenge at some points to filter the output of some commands to get a nice-looking output, but it does make it much easier to read.  
The very helpful resource I used [REGEX CHECKER](https://regex101.com/)    

It is very good to know how to do these things with only the os's built-in tools because most of the time that will be all you have at your disposal.  

Knowing how to pick through DNS records is very important as it can give us more information to use as an attacker hunting for vulnerable systems.  

## Scripts for this week
from now on, all scripts will be located in the repo itself rather than the wiki, the folder for this weeks scripts can be reached by clicking:   
[HERE](https://github.com/fearherbs1/SEC-335-01-Tech-Journal/tree/main/week3)  
 * `dnsscan.sh` - scans a network for hostnames (bash)  
 * `dnsscanner.ps1` - scans a network for hostnames (powershell) 
 *  `portscan3_nmap.sh` - Scans a given network for a given open port and saves it to `portscan.txt` (bash)  


## Some Useful DNS Commands for this Week

 * Zone transfer via dig: `dig axfr @dns-server domain.name`
 * nslookup using a forced dns server: `nslookup <IP address> <dns server>`
 * add file to git: `git add <filename>`  
 * powershell resolve dns name: `Resolve-DnsName -DnsOnly <IP address> -Server <dns server>`
 * nmap list targets with specified dns server `sudo nmap -sL <IP range in cider notation> --dns-servers <dns server>`
