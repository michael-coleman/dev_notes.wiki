[Back to home](Home.md) | [Back to security](security.md)

# Iptables introduction

## Definitions

`FORWARD` chain  
This refers to packet traffic whose destination is another **network adapter** on the network.  
I believe this makes its use case distinctly different to when you want to forward traffic from a `firewall port >> port (on the server running iptables)` 
