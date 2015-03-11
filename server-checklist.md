[Back to home](Home.md)

# Introduction - general security considerations when building a new server

## Digital ocean guides
The DO guides are heavily referred to in this document, because they are obviously good guides and it doesnt make sense to rewrite them, however, this guide should be considered the canonical guide for building a new server. for the following reasons.

* Only some of the sections of the DO guides are relevant so I have "cherry picked" and inserted  the relevant sections of the DO guides into this guide where appropriate, this means
* You dont have to work through all the redundant info
* (assuming I have covered everything - pretty sure I have) - Saves the issue of possibly missing out steps/guides due to not knowing about or forgetting them - or at  least saves having to search for them  
* Note: I have checked the DO guides to ensure that there isn't anything in them that is missing here - Im pretty sure Ive covered everything - so its not necessary to go through DO guides and treat them as "main" docs for rebuilds.  

So basically this guide is the launching point for the new server build process

************

## New install from trusted sources = "secured server"
The basic theory here is that when a server is created from newly installed and trusted components and source code e.g. operating system + applications/services + web apps then you can have some confidence that your server is free from attackers having access into your system and malware running on it.  

### Using a pre-built and configured droplet as "base" for future deployments
Knowing that this build will be used for multiple future instances, and that I will assume this deployment to be trusted (e.g. as a clean slate after a hack) how do I make sure that the server is created without  vulnerabilities and compromised before its secured?
(is this even possible or likely? how could this happen? a random bot brute forcing ssh port - in the time between I deploy and secure?)


Note:
1. The "base" droplet will only have a limited lifespan (2 yrs) before a new LTS comes out and you may want to consider a switch anyway
2. If a hacker did obtain access during the period while the server was online and being configured - does that actually mean that cloned instances would also be hacked? i.e. they *could* be compromised but, being on different IP addresses  would they be - possibly if the domains were the same? 

I would take the approach of 

### 1. scanning the ports of the new server to see what was open
<TODO: do a full nmap -sT scan of all ports to see what - if any a "naked" install of a DO droplet has>  
Done, result:
```
$ sudo nmap -sS -p- <IP of brand new droplet>

port 22 open (as to be expected)
port 80 (this scan was performed on a droplet with the pre-installed LAMP )

```

### 2.  Once "open"  services are recognised
(i.e. firewall, host OS and application are all listening and responsing)

    * check if they have insecure settings e.g. default password
    * if so secure ASAP

My investigations have indicated to me that there is nothing unsecure about a new default droplet - it just hasnt been hardened at all - which would be necessary to provide security over long periods where there is an established site/s on the server , but nothing to indicate an exploitable vulnerability during the initial setup.  
One issue worth mention, is the fact that a DO droplet with the pre-installed  LAMP has a publicly viewable phpinfo configured on the root web directory -  **I would remove that ASAP**

***************
# New server checklist

*******
### Create new "droplet"

### option: "inject" public SSH key at droplet creation 

**issue** : when *"use public key option"* is checked ssh key is passed to root rather than my regular user account.  
This is a bit redundant as the first thing I do is to disable root login, and then I still have to assign public key to regular user anyway - so it doesnt really save any steps + plus the root user has the key assigned to it which might confuse SSH?
However, it may be better to use it anyway as it means - at no point is a password assigned to root  


    * How do I pass an ssh key into the new droplet instance, but have it assigned to the regular user?
    * It seems pointless to assign to root as one of the first things I do is disable root logins?
* **Possible solution: it shouldnt really matter - as you should be able to assign the public key to both the regular user and root**  
Once logged in - if you disable root logins - then there it shouldnt really matter that the root login would have the public key registered against its ssh keys.  
For info on [assigning ssh key to user](ssh-keys.md)

***********
###  Connect To Your Droplet with SSH


*********
### "harden" SSH

* **Move SSH service to obscure port**
* **disable SSH root login**
* <https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-14-04#step-five-—-configure-ssh>
* **disable - password entry** - WHERE IS TUT for this?

**Disable password login**  
This is pretty easy
just update this line in `/etc/ssh/sshd_config`
```
PubkeyAuthentication yes
#AuthorizedKeysFile     %h/.ssh/authorized_keys
```
*Test: You can confirm this works by attempting to login from a machine which doesn't possess `private key`* 

**********

## Establish firewall

#### Security considerations
This should be established ASAP, ideally you should have the firewall steps and scripts worked out BEFORE setting up server so that the "unsecured" period is as short as possible.  
Is this true?, i.e. what risk is there when there is no firewall, but also no services yet? 

#### Possible risks?
Malicious actions from either Randomised scheduled IPv4 bots OR less likely that the IP address belonged to a busy server previously?

* SSH bruteforce - Typically port 22 (sometimes port 80 - but shows as closed as no application is listening on it ) are the only exposed service on a brand new server -  in which case they would only realistically have a shot at logging in with root user. If passing public key in at droplet creation - this is very unlikely.  
Assuming no user: 'michael' is created at this point.  
So unless the root user had a blank or very obvious password, I would say the server would be safe from scripted attacks, in the interim between creating the droplet and setting up the firewall, bascially because there are no services/applications listening on any ports anyway.

### **Setup Firewall - action steps**

* Obtain a copy of my [template code](iptables-template.md)
* Create script using template code and [configure iptables rules to be applied on startup](persisting-rules.md)
* Run script - or reboot to test configuration

*********
### Create new "regular" (non root) user 

Note: this link leads to part 2 of a DO initial server setup - if you want to know whether part 1 contains anything important that you should include - dont worry - its only about "how to SSH to the server" - it can be safely ignored 

* Create new user and **give the new user user ability to escalate to root priviledges using `sudo`** <https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-14-04#step-two-—-create-a-new-user>

This can be copied and pasted into a terminal (note: it will require a password to be entered at the prompt)  
(assuming you are logged in as root)
```
adduser michael; gpasswd -a michael sudo
```
*******
### Harden server

*  setup fail2ban - as per existing material
* block bad countries  - as per existing material


***********

### Install LAMP


*********

### Install backup script

*******
### Additional Recommended Steps for New Ubuntu 14.04 Servers

* Configure timezones and NTP (network time protocol) syncronisation - **Definitely do, as this will show server logs in same time format as NZ** - per [NTP section of the DO additional steps for new ubuntu 14.04 servers](https://www.digitalocean.com/community/tutorials/additional-recommended-steps-for-new-ubuntu-14-04-servers#configure-timezones-and-network-time-protocol-synchronization)
* create a swap file - is this needed?
* Full article - <https://www.digitalocean.com/community/tutorials/additional-recommended-steps-for-new-ubuntu-14-04-servers>  

************

## Reconfigure logrotate

By default logrotate for apache will create a new log file every week - for a busier server this is probably ok, but on a smaller server it can mean more files to have to deal with

you can update settings in

* Main/global logrotate settings - `/etc/logrotate`
* apache logrotate config - `/etc/logrotate.d/apache`

possible settings

```
monthly
size 1000k
```
logrotate will give priority to file size, and, in this case - if file size is reached before month is up - log rotate will fire.  
To me this makes more sense as basically the log file sizes will be consistent even if the traffic is not -e.g. if the site is taken offline logrotate wont keep generating empty log files each week as is the default config.

****************
### *take a Digital Ocean snapshot**
This is probably a good point to take a snapshot - as it would be a good generic install - server is secured , but no sites installed yet
*  as per "take a snapshot section of "[DO additional-recommended-steps-for-new-ubuntu-14-04-servers guide](https://www.digitalocean.com/community/tutorials/additional-recommended-steps-for-new-ubuntu-14-04-servers#take-a-snapshot-of-your-current-configuration)  



