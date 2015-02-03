[back to home](Home.md) | [Back to security](security.md)

# Fail2ban testing and troubleshooting

*****************

# Testing

* **EXCELLENT tutorial on testing fail2ban is working correctly** - <https://www.youtube.com/watch?v=8J3UVBW3XgU>
(also shows how to setup fail2ban logging)

To test fail2ban, look at iptable rules:
```
sudo iptables -L 
```
Attempt to login to a service that fail2ban is monitoring (preferably from another machine) and look at the iptable rules again to see if that IP source gets added.

******************

## General troubleshooting & Checking filter / regular expressions

this block located in the [FAQ / troubleshooting page](http://www.fail2ban.org/wiki/index.php/FAQ_english#Fail2ban_is_running_but_not_banning_SSH_bruteforce) under the heading *Fail2ban is running but not banning SSH bruteforce*
indicates that the `fail2ban-regex` command may be used to check regular expressions are working i.e. 

> SSH bruteforce logs are identified by fail2ban:
```
# fail2ban-regex /var/log/auth.log /etc/fail2ban/filter.d/sshd.conf
....
Success, the total number of match is 30
```
