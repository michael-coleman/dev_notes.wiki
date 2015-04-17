[back to home](Home.md) | [Back to security](security.md)

# **Fail2ban**

## Introduction / Overview / concepts

* [offical fail2ban site overview]()

## Manual - MUST READ - 
This is a very good resource and I believe represents a base "minimum understanding" and a very good introductory learning and primer resource.  
Other guides may extend beyond this, e.g. 

* <http://www.fail2ban.org/wiki/index.php/MANUAL_0_8>

Notably it covers the following sections:

* 3 Usage
    * 3.1 Definitions
    * 3.2 Server
    * 3.3 Client
* 4 Configuration
    * 4.1 General settings
    * 4.2 Jails
    * 4.2.1 Jail Options
    * 4.3 Filters
    * 4.4 Actions
* 5 Testing
* 6 Limitations
    * 6.1 Reaction time

### 3rd party intros to fail2ban

 * **Excellent intro** - once read thru official manual - watch this -- <https://www.youtube.com/watch?v=-D1-lTowMWY>
* Very GOOD introduction - giving **more theory behind HOW** fail2ban and iptables all works together - <http://www.the-art-of-web.com/system/fail2ban/>

**NOTE: if you read through and understand the aforementioned resources, you should have a pretty good grounding in fail2ban**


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
## Commands

Official **Good** commands docs - <http://www.fail2ban.org/wiki/index.php/Commands>
#### Quick commands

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

********************

## Resources

tutorials that MAY be a good introduction to fail2ban

* serverfault search on "fail2ban" lots of results - <http://serverfault.com/search?q=fail2ban>
* <https://www.youtube.com/watch?v=-D1-lTowMWY>
* <https://www.youtube.com/watch?v=XvluDYshyEM>
* <https://www.thefanclub.co.za/how-to/how-secure-ubuntu-1204-lts-server-part-1-basics#comment-1091> -  
contains useful info like:

If you would like to receive emails from Fail2Ban when hosts are banned change the following line to your email address.

    destemail = root@localhost

and change the following line from :

    action = %(action_)s
to:

    action = %(action_mwl)s