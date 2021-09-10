# 9/10/2021 Reflection

While the Nmap scan has the most potential to produce useable and informative data on a network, there may be many cases where it will not be available to use, this is where creating your own tools from the built-in operating system tools is useful. 

Also, it is important to think of the commands before you send them, as some are much noisier than others. One good example of this is the speed setting for nmap. using a speed that is too fast may cause you to become detected or even take a host down.
Nmap also uses different methods depending on if it has sudo privileges or not, so that is important to note.

When it comes to active recon, planning your movements carefully is key, because if you are too noisy or make a mistake you can be caught. 

During the lab we used a bunch of different nmap settings in order to gain information on a remote host.  
Nmap is a very powerful tool with a bunch of settings, one thing to note though is the os detection is very out of date.   


# Lab 2.2:
## Nmap Mini Cheat Sheet:
[SOURCE](https://www.stationx.net/nmap-cheat-sheet/)
### Target Specification:  
![](https://i.imgur.com/Bax1KPD.png)
### Scan Techniques:
![](https://i.imgur.com/ULEQ1oc.png)
### Host Discovery:
![](https://i.imgur.com/vJ78gUm.png)
### Port Specification: 
![](https://i.imgur.com/uK3GcIx.png)
### Service and Version Detection:
![](https://i.imgur.com/gvIQQe3.png)
### OS Detection: 
![](https://i.imgur.com/5LIMSJO.png)
### Timing and Performance:
![](https://i.imgur.com/Q9WWVxn.png)





### Windows disable power save mode:  
![](https://i.imgur.com/HWzlVk.png)

### Enable remote desktop windows powershell:  
`Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0`  
`Enable-NetFirewallRule -DisplayGroup "Remote Desktop"`  




# Scripts used for Lab 2.1:

## Script 1: Basic Ping Sweep:
```bash
#!/bin/bash 
for ip in $(seq 2 50); do
        ADDRESS="10.0.5.$ip"
        ping -c 1 "$ADDRESS" ; RESULT=$?
        if [ $RESULT == 0 ]; then
            echo "$ADDRESS" >> sweep.txt
        fi

done 
```
## Script 2 fping Sweep Script:  
```bash
fping -a -q -g 10.0.5.1 10.0.5.254 > sweep.txt
```
## Script 3 nmap scan:
```bash
sudo nmap -sn 10.0.5.2-50 -oG - | awk '/Up$/{print $2}' > sweep.txt
```
 
