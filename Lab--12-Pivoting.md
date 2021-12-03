# Lab 11 Notes:
Pivoting is an awesome technique that can be used to get around some security controls as most of the time networks where attackers can come from are not inherently trusted.

### Binding SSH through another compromised host:

Here we use ssh to set up the tunnel from system to system:    
`ssh -N -L {localhost}:{porttouse}:{target system to pivot to}:{sshport} {username}@{machine used to pivot}`    

Then we can connect to it via localhost on the port we specified:  
`ssh {user on target system}@{localhost} -p {port specified}`  

### Using a proxy

We can even use a proxy such as a stocks5 proxy to do similar pivoting:   

Set up ssh to listen on a port on our local host that tunnels data to the remote system:   
 
`ssh -D {port to listen on} {systemusername}@{systempassword}`    

Then you can use any stocks5 proxy client to connect and send traffic through it:  

![](https://i.imgur.com/WcYXMmB.png)


