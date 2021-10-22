# Reflection 10/22/2021

In this lab we were set out to attack a new box with some new surprises. In the end, FTP was configured horribly, so bad that any user could write to the uploads folder on the system. This allowed me to upload a simple PHP reverse shell in order to interact with the compromised system. From there the MySQL root password was stored in plaintext and turns out that the password was the same one to log onto the main user account. From there we could read the MYSQL database for mediawiki. This gave us a hash for an admin account. We cracked it using hashcat and then were able to gain root on the box!
This was quite a fun lab and I look forward to labs like this one in the future.

It is crucial that sysadmins do not make these silly mistakes, as simple misconfiguration like this can be detrimental to security.


# Notes:
## Metasploit FTP module
Upon attempting to log into FTP with some fake creds, I noticed that anonymous access was the only access allowed.   
I used the following scanner in MSF to confirm this:  
Open msf console:  
`msfconsole`  
Select the correct module:  
`use auxiliary/scanner/ftp/anonymous`  
Set the IP of the target:  
`set RHOST 10.0.5.25`  
Then run:  
`exploit`  

This allowed me to confirm that I could log into FTP.

## FTP: 
I have not used the Linux FTP command line much so here are some simple commands I found:
### Basic usage:  
`ftp {ip address}`  

### Once logged in:
Upload file: (note: file has to be in the same dir in your PC where you ran the FTP command from)  
`put {filename}`    
Grab file: (note: this file will download to the dir where you ran the FTP command)  
`get {filename}`   
List directory contents:  
`dir`  
Help command:  
`help`  
delete remote file:  
`delete {filename}`  
terminate session:  
`exit`    

## Webshell:
Once we knew that we could upload files and access them via mediwiki's uploads folder, I grabbed a simple PHP web shell off of github and ran it.  
That web shell is linked here in case I ever need it again:   
https://github.com/WhiteWinterWolf/wwwolf-php-webshell  


## Searching entire system for string:  
In order to try and search for system information I used the following command through the webshell to search the entire system for the string "password"  
This allowed me to find the plaintext MySQL creds:   
`find / -xdev -type f -print0 | xargs -0 grep -H "password"`  


## Mysql command for finding mediawiki users
we needed to execute a basic MySQL command to access the database and get the hash.  
The command below shows us all results of the MediaWiki users table:  
`mysql -u {user} --password={password} -e "SELECT * FROM mediawiki_db.user"`  


## Using Hashcat on windows:
in order to take advantage of the nice hardware I had, I decided to use hashcat on windows.   
To get it to work, I had to do the following:  
1.) download the windows hashcat binaries from here: https://hashcat.net/hashcat/   
2.) I had a nvidia GPU, so to take full advantage of CUDA I installed the CUDA SDK toolkit from here:  https://developer.nvidia.com/cuda-toolkit   
3.) Open a powershell within the hashcat directory.  

Then I was able to create a text file with the hash and start cracking!.

The hash has to be in a specific format as seen below: (not actual hash from lab)    
`sha512:30000:RjELMZH8kG0rs+qSJkmMnQ==:7vGhAdzcOMmRPW/MEoMlF+SJ68zJy+FQ5SFpmuGGJ12fasenw9/ecHTAxXue+7xlnW7nHyB9AbBkLWNA1c6cw==`     

[(Useful link in regards to this)](https://forum.hashkiller.io/index.php?threads/25-reward-need-help-in-formatting-modifying-mediawiki-pbkdf2-sha512-hashes.32787/)  


Hashcat Command I used for this case (sha512):  

`./hashcat.exe -m12100 lab7hash.txt -w4 -a0 rockyou.txt`  









