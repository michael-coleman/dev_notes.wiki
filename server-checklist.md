[Back to home](Home.md)

# Introduction - general security considerations when building a new server

## Digital ocean guides
The DO guides are heavily referred to in this document, because they are obviously good guides and it doesnt make sense to rewrite them, however, this guide should be considered the canonical guide for building a new server. for the following reasons.

* Only some of the sections of the DO guides are relevant so I have "cherry picked" and inserted  the relevant sections of the DO guides into this guide where appropriate, this means
* You dont have to work through all the redundant info
* (assuming I have covered everything - pretty sure I have) - Saves the issue of possibly missing out steps/guides due to not knowing about or forgetting them - or at  least saves having to search for them  
* Note: I have checked the DO guides to ensure that there isn't anything in them that is missing here - Im pretty sure Ive covered everything - so its not necessary to go through DO guides and treat them as "main" docs for rebuilds.  

### DO guides

* <https://www.digitalocean.com/community/tutorials/how-to-connect-to-your-droplet-with-ssh>
* <https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-14-04>

Otherwise, basically this guide is the launching point for the new server build process

************
## What If a hacker obtained access during the deployment/going online and being configured
does that actually mean that the instance could be hacked?  

I have tested with the approach of 

### 1. scanning the ports of the new server to see what was open
do a full nmap -sT scan of all ports to see what - if any a "naked" install of a DO droplet has open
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

When *"use public key option"* is checked ssh key is passed to root rather than my regular user account.  
Obviously this is the only possible option - as any "regular" user accounts wont exist for receiving the public key.  
**I believe this only applies to the SSH server access - and does not apply to the general use of the root account** e.g. because it is an SSH public key it is totally different format to a normal root password, that you might use with `sudo su` => password.  
However the password they give you through an email may be used for logging into shells etc as root?  

This is a bit redundant as the first thing I do is to disable root login on the SSH server, and then I still have to assign public key to regular user anyway - so it doesnt really save any steps ~~plus the root user has the key assigned to it which might confuse SSH?~~

knowing it seems 6 one way, half a dozen the other, heres how to do both ways

## using the "pass root SSH key" option
Note: this means - at no point is a SSH (and regular?) password assigned to root
simply login using root
```
ssh root@<droplet IP address>
```
SSH public key will be used - assuming private key is established on your local machine

## Using the emailed root password
simply login using root
```
ssh root@<droplet IP address>
```
the enter password that was email to you

 
***********
###  Connect To Your Droplet with SSH

*********
## Create and setup new "regular" (non root) user 

Create new user and assign password

Note: **this is the point at which the password the newly created user is assigned**, i.e. that password that will be user henceforth - it is assigned by entering at the prompt.
(assuming you are logged in as root). 
```
adduser michael
```

## give the new user user ability to escalate to root priviledges using `sudo`

To add these privileges to our new user, we need to add the new user to the "sudo" group. By default, on Ubuntu 14.04, users who belong to the "sudo" group are allowed to use the sudo command.  
For more info see  
<https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-14-04#step-three-—-root-privileges>  
For even more (good) background again, see:
<https://www.digitalocean.com/community/tutorials/how-to-edit-the-sudoers-file-on-ubuntu-and-centos>
```
gpasswd -a michael sudo
```

### Assign ssh key to regular user
(Need to test this - as I havent done it when root user has the same SSH key)

Once logged in - if you disable root logins - then there it shouldnt really matter that the root login would have the public key registered against its ssh keys.  
For info on [assigning ssh key to user](ssh-keys.md)

*********
## configure and "harden" SSH

This guide - <https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-14-04#step-five-—-configure-ssh>  
covers the following

* **Move SSH service to obscure port**
* **disable SSH root login** (note: must have created regular user first!)

## disable SSH login using a password
  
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

*******
## Update server
Remember DO will give you a droplet which will be pretty outdated, so **before you download any packages** make sure to:
```
sudo apt-get update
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

See [server core admin page](server.md) (current location of logrotate docs) - for more details

****************
### *take a Digital Ocean snapshot**
This is probably a good point to take a snapshot - as it would be a good generic install - server is secured , but no sites installed yet
*  as per "take a snapshot section of "[DO additional-recommended-steps-for-new-ubuntu-14-04-servers guide](https://www.digitalocean.com/community/tutorials/additional-recommended-steps-for-new-ubuntu-14-04-servers#take-a-snapshot-of-your-current-configuration)  
