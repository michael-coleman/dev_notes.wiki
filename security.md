[back to home](Home)

Security
========

General / overview 
-------------------

* Great security overview - <https://www.digitalocean.com/community/tutorials/an-introduction-to-securing-your-linux-vps>  
Great good overview, including:
    * IDS's (Intrusion detection systems)
    * Links out to more resources on each topic

-----------------------------------------------------------------------------------
Fail2ban
--------

* [Fail2ban](fail2ban) - primers, general notes and resources on fail2ban
* [fail2ban testing and troubleshooting](fail2ban-testing)
* [specific examples for using fail2ban](fail2ban-examples)  
Notably, it contains the linuxaria.com article covering:
    * enable standard apache jail `[apache]`
    * enable [apache-noscript]
    * enable [phpmyadmin] 

--------------------------------------------------------------------------------
Hacked Server/website - how to deal
------------------------------------

* Some techniques for trying to find how your attacker got in- <http://security.stackexchange.com/a/9259/73523>
* Checklist to follow, if been hacked - <http://security.stackexchange.com/a/9710/73523>
* examples of actual hacked systems and what happened as well as tips on how to deal with - <https://rimuhosting.com/knowledgebase/rimuhosting/argh-my-server-was-exploited>
* Some good find commands for finding files touched by hackers - <http://www.webhostingtalk.com/showthread.php?t=874762>

---------------------------------------------------------------------------------
IDS's - Intrusion Detection Systems
------------------------------------

Need to research and implement

Options below are recommended from [Digital Ocean Server Security Introduction](https://www.digitalocean.com/community/tutorials/an-introduction-to-securing-your-linux-vps)

### Tripwire

* [tripwire](tripwire)

### Aide

* <http://www.snekul.com/wordpress/blog/2012/09/27/using-aide-on-ubuntu-12-04-lts-precise-pangolin-and-debian-7-wheezy/>  
Aide can also be installed on Ubuntu through apt-get

-------------------------------------------------------------------------------------
Iptables (netfilter)
---------------------


#### General introduction and overview
* [introduction ufw and iptables](iptables-ufw-overview) - general intro iptables AND ufw
* [Introduction to iptables](iptables-introduction) - general introduction to iptables itself

#### General usage

* [modifying iptables rules](modifying-iptables) - General use of and configuring iptables
* [Saving iptables rules](persisting-rules) - allowing iptables rules on reboot

#### Specific scenarios

* [Port forwarding with iptables](iptables-portforwarding) - e.g. packet hits filewall at port 1000 and you want to direct it to an apache webserver listening on port 80 (behind the firewall)
* [Iptables - blocking countries](iptables-deny-countries)
* Rate limiting using iptables
    * [Rate limiting - debian article](http://www.debian-administration.org/article/187/Using_iptables_to_rate-limit_incoming_connections) - external Link to 10yr old  article - havent confirmed it works yet
    * <http://bodhizazen.net/Tutorials/iptables#Additional_Tips>
    * [IPtables - more than ACCEPT & DROP presentation](https://youtu.be/D7LgjSOWCxg?t=23m22s) - jumps to section on limiting connections

#### My personal iptables config

* [notes on my specific iptables configs](iptables-config-notes) - note on my specifc ip config for my server setup
* [iptables rules template code](iptables-template) - example template code for iptables config

---------------------------------------------------------------------------
Luks / cryptsetup
-----------------

* [luks](luks)

---------------------------------------------------------------------------
Mass blocking "bad" countries
-----------------------------

* [Blocking countries](blocking-countries) - Country level blocking "overview" type info that is applicable to fail2ban AND apache 
**Notably information about "IP address to geo location" services lives here** e.g.
    * maxmind
    * iplocation
    * etc

---------------------------------------------------------------------------
SSH
---

* [SSH](ssh-keys)
    * How to setup SSH keys
    * How to use the **local SSH client** to kill an unresponsive SSH session - `"enter", ~, .`  

---------------------------------------------------------------------------
SSL (secure sockets layer) - enable HTTPS
-----------------------------------------

* Good conceptual overview of SSL and SSL encryption - <https://www.youtube.com/watch?v=xKxJKaqBkHc&list=PLAfhZD5UnLHIzLL5_c9RBNSGyMCaqjxRG&index=6>
* NICE video tutorial / walkthrough install/setup SSL on apache (I think they created their own unsigned cert) - <https://www.youtube.com/watch?v=X09cT8n2KeE>
### Notes on setting up SSL

* Apache needs ssl module i.e. run `a2enmod ssl` + **restart apache**

----------------------------------------------------------------------------------
Vulnerability Testing
------------------------

* Free online vulnerability scanner - <https://www.scanmyserver.com>
