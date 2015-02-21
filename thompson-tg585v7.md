[Back to home](Home.md) | [Back to security](security.md)

# thompson-tg585v7

## How to get to stuff
The layout of this router is awful

Note: the actual firewall page - is nothing it relates to pre-set configurations that you would NEVER use.

## Firewall rules
This POS calls **firewall rules**  - **"games and applications"** !  
AND the port mapping definition and target address assignment is split into 2 different categories

* **To edit or create a firewall rule**: goto > "games and applications sharing" page > click on either
    * "Create a new game or application" link
    * "Edit a game or application" link  
.  

* **Assign a rule to a device**: goto > "games and applications sharing" page > click on "Assign a game or application to a local network device"

**********
## Hardening Router

By default the router listens on the following ports


```
#!txt

michael@trusty-ssd:~$ sudo nmap -O 210.86.94.197

Starting Nmap 6.40 ( http://nmap.org ) at 2015-02-22 10:14 NZDT
Nmap scan report for dsldevice.lan (210.86.94.197)
Host is up (0.0049s latency).
Not shown: 995 filtered ports
PORT     STATE SERVICE
21/tcp   open  ftp
23/tcp   open  telnet
80/tcp   open  http
443/tcp  open  https
1723/tcp open  pptp
```



