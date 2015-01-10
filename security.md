[back to home](Home.md)

# Security

******
## SSH

* [SSH-keys](ssh-keys.md) - How to setup SSH keys


********

## Iptables (netfilter)


* [introduction ufw and iptables](iptables-ufw-overview.md) - general intro iptables AND ufw
* [Introduction to iptables](iptables-introduction.md) - general introduction to iptables itself
* [modifying iptables rules](modifying-iptables.md) - General use of and configuring iptables
* [notes on my specific iptables configs](iptables-config-notes.md) - note on my specifc ip config for my server setup
* [Saving iptables rules](persisting-rules.md) - allowing iptables rules on reboot
* [iptables rules template code](iptables-template.md) - example template code for iptables config
* [Port forwarding with iptables](iptables-portforwarding.md) - e.g. packet hits filewall at port 1000 and you want to direct it to an apache webserver listening on port 80 (behind the firewall)

## port forwarding with iptables
Notes: on port forwarding with iptables, seems to be tricky, involves PREROUTING table? e.g.
```
cat /proc/sys/net/ipv4/conf/ppp0/forwarding 
cat /proc/sys/net/ipv4/conf/eth0/forwarding 
```
Note: on ubuntu 14.04 `cat /proc/sys/net/ipv4/conf/ppp0/forwarding ` directory doesnt exist - investigation needs to be done to find the equivalent.
If both returns 1 it's ok. If not do the following:
``
echo '1' > /proc/sys/net/ipv4/conf/ppp0/forwarding
echo '1' > /proc/sys/net/ipv4/conf/eth0/forwarding
```
Also - DNAT could be applied on nat table only. - what ever that means? needs more investigation

***************
## Fail2ban

* [Fail2ban](fail2ban.md) - primers and notes on fail2ban


*****************

## SSL

* good tutorialon how to prevent SSL bruteforce and how to turn off 1 way auth (usernmame + passwords) and usepub/private key auth <http://www.la-samhna.de/library/brutessh.html>
* Good introduction tutorial on SSL - <https://www.youtube.com/watch?v=xKxJKaqBkHc&list=PLAfhZD5UnLHIzLL5_c9RBNSGyMCaqjxRG&index=6>

******************
# Testing

* Free online vulnerability scanner - <https://www.scanmyserver.com>
