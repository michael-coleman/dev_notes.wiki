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
1723/tcp open  pptp  (VPN)
```
### Router detects whether you are connecting from inside, or outside the network
Interestingly, it seems the router is able to detect whether you are connecting from the **inside** or **outside** the LAN.  
So if you try to connect to these services from **outside** the network, the applications themselves respond to your request but will not allow you to connect.  
I suspect Thompson have set this up so the the system only requires a small change (e.g. enable remote assistance) and it  is then able to be externally accessed by a technician. 

### Forwarding HTTP port to another device/IP address
If you add a rule to forward port 80 to an internal machine, the routers inbuilt web server will not be hit - if you try to access the routers IP from outside the LAN

* Does the router server the website if port is forwarded and you try to connect from **inside** the LAN?

