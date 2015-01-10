[Back to home](Home.md) | [Back to security](security.md)


#  port forwarding with iptables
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