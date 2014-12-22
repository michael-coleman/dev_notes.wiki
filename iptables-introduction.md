[Back to home](Home.md) | [Back to security](security.md)

# Iptables introduction

Alot of definitions here come from this [digital ocean - how iptables works tutorial](https://www.digitalocean.com/community/tutorials/how-the-iptables-firewall-works)


## Definitions
A user can create chains as needed. There are three chains defined by default. They are:

INPUT: This chain handles all packets that are addressed to your server.  
OUTPUT: This chain contains rules for traffic created by your server.  
FORWARD: This chain is used to deal with traffic destined for other servers that are not created on your server. This chain is basically a way to configure your server to route requests to other machines.  
in other words:  
`FORWARD` chain  
This refers to packet traffic whose destination is another **network adapter** on the network.  
I believe this makes its use case distinctly different to when you want to forward traffic from a `firewall port >> port (on the server running iptables)` 
