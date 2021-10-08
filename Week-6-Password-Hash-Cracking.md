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


How to grab password hashes, Can you extend the example to grab only those shadow accounts that have a hash?  Some lines don't even have a hash.
The format of the shadow file, with emphasis on username, algorithm, salt and hash.  
the use of unshadow
cracking with john
cracking with hashcat
Make sure to understand how the algorithm within the shadow file relates with the flags you may need to pass to the program.Find a good reference that relates the code in the shadow file ($6$ or other) to the algorithm.  Link to that.
