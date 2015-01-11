[back to home](Home.md) | [Back to security](security.md)

# **Fail2ban**

## Introduction / Overview / concepts

* [offical fail2ban site overview]()

***************
## installation & config

* Official fail2ban config intro - <http://www.fail2ban.org/wiki/index.php/MANUAL_0_8#Usage>
* GOOD D.O. tutorial - <https://www.digitalocean.com/community/tutorials/how-to-install-and-use-fail2ban-on-ubuntu-14-04>

### fail2ban config structure
```
/etc/fail2ban/
├── action.d
│   ├── dummy.conf
│   ├── hostsdeny.conf
│   ├── iptables.conf
│   ├── mail-whois.conf
│   ├── mail.conf
│   └── shorewall.conf
├── fail2ban.conf
├── fail2ban.local
├── filter.d
│   ├── apache-auth.conf
│   ├── apache-noscript.conf
│   ├── couriersmtp.conf
│   ├── postfix.conf
│   ├── proftpd.conf
│   ├── qmail.conf
│   ├── sasl.conf
│    |── sshd.conf
│   └── vsftpd.conf
|── jail.conf
|——— jail.local
```

**************

## General theory Basic usage

GOOD intro to usage from **official fail2ban manual** - <http://www.fail2ban.org/wiki/index.php/MANUAL_0_8#Usage> 
covers the following topics

*

**************
## Quick commands

Check fail to ban **client** is running
```
$ sudo fail2ban-client status
Status
|- Number of jail:	1
`- Jail list:		ssh     ; this shows SSH jail/s  set up and ready
```

Check the fail2ban service is running:
```
$ sudo /etc/init.d/fail2ban status                                      
Status of authentication failure monitor: fail2ban is running
```
A useful option for debugging is -d. This prints the configuration parsed by fail2ban-client. The output corresponds to the stream sent to the server
```
$ sudo sudo fail2ban-client -d
```

the client will tell the server to stop all jails, parses the configuration files again and send the commands to the server
```
$ fail2ban-client reload
```
for more details see - <http://www.fail2ban.org/wiki/index.php/MANUAL_0_8#Usage>
**********

# Examples / Specific how tos

#### Apache specific how to 

* <http://linuxaria.com/howto/how-to-protect-apache-with-fail2ban>

Particularly it notes:

** the main configuration file is /etc/fail2ban/jail.conf and in the top of it there is an important note:**

> Fail2Ban configuration file.
>
>This file was composed for Debian systems from the original one
>  provided now under /usr/share/doc/fail2ban/examples/jail.conf
>  for additional examples.
>
> To avoid merges during upgrades DO NOT MODIFY THIS FILE
> and rather provide your changes in /etc/fail2ban/jail.local


Also it seems to maybe explain how to use the files in `/etc/fail2ban/filters.d` ie. are they actual configurations that can be read directly by fail2ban or do you need to copy paste text from them?

*****************

# Testing
To test fail2ban, look at iptable rules:
```
sudo iptables -L 
```
Attempt to login to a service that fail2ban is monitoring (preferably from another machine) and look at the iptable rules again to see if that IP source gets added.

## General troubleshooting & Checking filter / regular expressions

this block located in the [FAQ / troubleshooting page](http://www.fail2ban.org/wiki/index.php/FAQ_english#Fail2ban_is_running_but_not_banning_SSH_bruteforce) under the heading *Fail2ban is running but not banning SSH bruteforce*
indicates that the `fail2ban-regex` command may be used to check regular expressions are working i.e. 

> SSH bruteforce logs are identified by fail2ban:
```
# fail2ban-regex /var/log/auth.log /etc/fail2ban/filter.d/sshd.conf
....
Success, the total number of match is 30
```
Indicates

********************

## Resources

tutorials that MAY be a good introduction to fail2ban

* <https://www.youtube.com/watch?v=-D1-lTowMWY>
* <https://www.youtube.com/watch?v=XvluDYshyEM>