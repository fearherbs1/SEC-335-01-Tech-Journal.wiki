# Lab 11 Notes:
Pivoting is an awesome technique that can be used to get around some security controls as most of the time networks where attackers can come from are not inherently trusted.

### Binding SSH through another compromised host:

`ssh -N -L {localhost}:{porttouse}:{target system to pivot to}:{sshport} {username}@{machine used to pivot}`    

Then we can connect to it via localhost on the port we specified:  
`ssh {user on target system}@{localhost} -p {port specified}`  