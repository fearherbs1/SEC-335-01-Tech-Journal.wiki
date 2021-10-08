# Reflection 10/8/2021
Once again we had a nice and fun lab this week. I have used hashcat before but not on system passwords. Last time I used it I was trying to crack my own wifi password after capturing a handshake. This lab once again highlighted how important it is to have a strong password rather than a common, or short one. It is quite fascinating how fast a computer can crunch hashes and plow through these massive wordlists. I have even seen password cracking rigs before that have multiple very expensive GPUs to make the cracking even faster. Especially after this Lab I will stick to randomly generated password manager passwords rather than simple ones.

# Notes: 

## How to grab password hashes:
In a Linux, password hashes are located in the `/etc/shadow` file. You need root to read this file, but if you are able to grab this file you can start cracking the hashes on another system. Note that not every line of this file will have a hash, so it is important to parse the file to only grab the lines with hashes.

## Format of the shadow file:
The linux shadow file is formatted as follows:  
![](https://i.imgur.com/UFLIJG7.png)
 
1.) The username for the account  
2.) The Encrypted password format is usually `$id$salt$hash`  
Some common ID/hash Alogritm's are:  
`$1$` is MD5  
`$2a$` is Blowfish  
`$2y$` is Blowfish  
`$5$` is SHA-256  
`$6$` is SHA-512   

3.) Days since jan 1 1970 that the password was changed 
4.) Minimum days required between password chagnes
5.) Max days that the password is valid
6.) The number of days before the user is warned to change their password before it expires.
7.) number of days after the password expires that the account is disabled
8.) days since Jan 1 1970 that show an exact date where the login may no longer be used. 

## Unshadow:
unshadow is a command line tool that formats `/etc/passwd` and `/etc/shadow` so the password craker john can be used against it.  
Useage:  
`unshadow  {passwd file} {shdow file}`  
 
## Usage of John:  
after formating the file with unshadow, you can now use john to start cracking.  
Useage:  
`sudo john {unshadowed file}`  

If you want to use a different wordlist, modify the wordlist in the config file located at `/etc/john/john.conf`   

## Usage of Hashcat:
Hashcat is a much better and newer hash cracker that can even take advantage of much better hardware!  

Cool trick MAX POWER!:
use both the CPU and CUDA / OPENGL devices such as gpus to hash:  
`--force -O -w 4 --opencl-device-types 1,2`  

Simple usage:  
`hashcat -m {hash type} -a {attack mode} -o {output file} {file with hashes} {wordlist}`  

Note: using the correct hash type is critical!  
A great table that shows what hash type you need to use:  
https://github.com/frizb/Hashcat-Cheatsheet#cracking-linux-hashes---etcshadow-file 

Attack Modes:  
Here is a link with all of the available attack modes aswell as some more hash types:  
https://hashcat.net/wiki/doku.php?id=hashcat  




Make sure to understand how the algorithm within the shadow file relates with the flags you may need to pass to the program.Find a good reference that relates the code in the shadow file ($6$ or other) to the algorithm.  Link to that.
