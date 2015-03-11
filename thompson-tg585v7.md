[Back to home](Home.md) 

# thompson-tg585v7

## How to get to stuff
The layout of this router is awful

Note: the actual firewall page - is nothing it relates to pre-set configurations that you would NEVER use.

***********

## Firewall rules
This POS calls **firewall rules**  - **"games and applications"** !  
AND the port mapping definition and target address assignment is split into 2 different categories

* **To edit or create a firewall rule**: goto > "games and applications sharing" page > click on either
    * "Create a new game or application" link
    * "Edit a game or application" link  
.  

* **Assign a rule to a device**: goto > "games and applications sharing" page > click on "Assign a game or application to a local network device"

**********
## Securing Router Firewall

### Router detects whether you are connecting from inside, or outside the network
I believe this come about from the fact that the router receives these connections on different interfaces, e.g.

* WAN - connects to modem and interacts with internet traffic
* LAN - wired internal network devices
* WLAN - wireless internal network devices

as per this question I asked - <http://security.stackexchange.com/questions/82248/why-does-a-nmap-scan-give-different-results-depending-on-whether-its-run-from-i>

***********
## Applying a username and password combination to the router management interface

This is not obvious!
From a completely reset router:  (which has no login by default)

* Go to `toolbox` > `user management`
* **add a new user**  (with admin priviledges) - select APPLY
* **Give the new user a password** - 
    * (from the user management screen) click on the new user   
    * click "reset password" - it will assign the users name as the password
* **switch to the new user**
    * as per the previous step, you will need to use the users name as the password
    * the breadcrumbs should now update to the show the new user
* **Change your users password**
    * once you are logged in as that user - the option to change the password will become available
* **Set the new user to the default user** - click the link "set the default user" 


**********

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
## VDSL upgrade 

#### Telecom
* 12 month contract
* Free modem - **Huawei hg630b**
* $199 Early termination 
* Note: telecom flagship VDSL, UFB and AC compatible router is: **Huawei HG659B** - note it is not supported by DD-WRT or Open-WRT

### cost
$89 / month (exactly the same) - extra $10/month for VDSL , less $10 for naked broadband 

Question:  
 can **any** router that is compatible with SParks - broadband protocols AND has the appropriate connector able to be used as the broadband data device - **should try - as this might solve "internet dropping problem"**

### Vodafone

**Naked broadband **

* $69inc GST /mnth (because ive got mobile - would be $79 if didn't have mobile)
* 12 month contract 
* 80GB / mnth 
* VDSL - Vodaphone - 
* Huawei HG659 - free with contr

Router tips  
Use different usernames for 2.4GHZ and 5GHZ.  
  
#### Vodafone user account details (e.g. for logging in to check data)

* Vodafone password: huawei15  
* Vodafone Name: Michael Coleman
* Vodafone account #: 11047116

Landline 

*********
## Resources

* Some telnet commands - <https://groups.google.com/forum/#!topic/demon.service/uFtKsZZCx5g>