[back to home](Home.md)

# Security

******

* [SSH-keys](ssh-keys.md) - How to setup SSH keys


********

## Configuring firewall on Ubuntu server


* [introduction ufw and iptables](iptables-ufw-overview.md) - intro
* [modifying iptables rules](modifying-iptables.md) - configuring iptables
* [Saving iptables rules](persisting-rules.md) - allowing iptables rules on reboot
* [iptables rules template code](iptables-template.md) - example template code for iptables config

***********

## Managing traffic to apache

* [apache traffic blacklists](apache-blacklists.md) - i.e. because the firewall allows ANY and ALL http traffic on port 80 - then Apache should be configured (usually via htaccess) to provide further checks against the traffic trying to access your web server


