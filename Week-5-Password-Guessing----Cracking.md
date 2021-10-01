# Reflection 10/1/2021
In today's lab, we did a bunch of work regarding to cracking passwords for web and ssh accounts. Most of this was done by guessing words that might be in the user's password and using tools to combine & test them. After doing this lab it made me think about my current passwords. I do not think that my strong passwords are guessable, but there are a few old ones that could be. Lately, I have transitioned to using a password manager for everything, so I no longer have the same password on everything. I did in fact search RockYou and my old passwords are not in there, so that is good. I could improve it a bit by replacing some of my stronger ones with randomly generated ones and storing them inside a password manager. But over all, I think I am doing much better in regards to passwords than the average internet user. 

# Notes
## Using CEWL:
CEWL is a nifty little tool that grabs text from websites and creates possible passwords lists from them.  
to use the tool in its basic form and scan the URL for words:  
`cewl {url} -d 0`  

The `-d` parameter allows cewl to crawl to other pages it finds linked on the current page, this can be controlled by increasing the number.  

There is also a ton of other switches that can be used here are a few that I found useful:  
`-u` user agent to send to the site.  
`-c` show the count for each word found.  
`-w` write the output to a file.  


## rsmanglier
Once we get our base word list, we can use rsmanglier to create different letter / number / symbol combos of those words to get some more probable passwords.  

Note: rsmanglier gets mad if you feed it more than 5 words  

This is the command we ended up using:  
`sudo rsmangler --file {input file} --output {output file} -x 12 -m 9 -l -s -e -i -p -u -a`  
  
**In the case of rsmangler all options are on by default these switches turns off the ones we did not need.**  
The switches mean:  
`-x`: max length of password  
`-m`: min length of password   
`-l`: lowercase the word  
`-s`: Swap the case of the word  
`-e`: add ed to the end of the word  
`-i`: add ing to end of word  
`-p`: permutate all of the words    
`-u`: uppercase the word   
`-a`: create an acronym based on the words entered.  

## Hydra
In this lab, I decided to use hydra to test my passwords against SSH and the web login page. 

Note: the `-t` is the number of threads used when checking passwords against the target  

SSH target command, note the ssh at the end  
`sudo hydra -l {target username} -P {file with passwords} {target ip} -t 4 ssh` 
 
WEB target command:  
`sudo hydra -l {target username} -P {file with passwords} {target ip} -t 4 http-get`

Note: ssh password login attempts take much more time than web ones, so it is worth it to refine your wordlist more before trying to save time.  


