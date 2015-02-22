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
## Securing Router

### Router detects whether you are connecting from inside, or outside the network
I believe this come about from the fact that the router receives these connections on different interfaces, e.g.

* WAN - connects to modem and interacts with internet traffic
* LAN - wired internal network devices
* WLAN - wireless internal network devices

as per this question I asked - <http://security.stackexchange.com/questions/82248/why-does-a-nmap-scan-give-different-results-depending-on-whether-its-run-from-i>

***********

### So what is current default config?

here is current firewall connections - which is pretty much the default

```
michael@trusty-ssd:~$ sudo nmap -Pn 210.86.xxx.xxx

Starting Nmap 6.40 ( http://nmap.org ) at 2015-02-22 11:10 NZDT
Host is up (0.038s latency).
Not shown: 998 filtered ports
PORT     STATE SERVICE
80/tcp   open  http
1935/tcp open  rtmp
```
* **PORT 80 - the webserver** -which I'm assuming is the routers inbuilt webserver - doesn't seem to accept incoming connections on the WAN interface. (but it will accept connections on the LAN, WLAN interfaces) - **which is OK - but not great**
* **1935/tcp open  rtmp** - not sure about this - think its some type of media setting

Think this should be ok from a security perspective

*************

## Resources

* Some telnet commands - <https://groups.google.com/forum/#!topic/demon.service/uFtKsZZCx5g>