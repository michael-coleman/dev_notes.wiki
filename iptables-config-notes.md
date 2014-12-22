[Back to home](Home.md) | [Back to security](security.md)

## Notes specific to iptables config I run on webserver
This page goes a bit more into the hows and whys of the config settings used/shown here:
<https://bitbucket.org/MichaelColeman/personal-dev-documentation/wiki/iptables-template.md>



Just like the general iptables intro, this page draws alot from here:  
[article on how to configure iptables](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-using-iptables-on-ubuntu-14-04)
 
*******************

## Loopback interface

There is one more accept rule that we need to ensure that our server can function correctly. Often, services on the computer communicate with each other by sending network packets to each other. They do this by utilizing a pseudo network interface called the loopback device, which directs traffic back to itself rather than to other computers.

So if one service wants to communicate with another service that is listening for connections on port 4555, it can send a packet to port 4555 of the loopback device. We want this type of behavior to be allowed, because it is essential for the correct operation of many programs.

The rule we need to add is this:
```
$ sudo iptables -I INPUT 1 -i lo -j ACCEPT
```
This looks a bit different than our other commands. Let's go over what it is doing:  

### -I INPUT 1
The `-I` flag tells iptables to insert a rule. This is different than the -A flag which appends a rule to the end.  
The -I flag takes a chain and the rule position where you want to insert the new rule.  
In this case, we're adding this rule as the very first rule of the INPUT chain. This will bump the rest of the rules down. We want this at the top because it is fundamental and should not be affected by subsequent rules.  
### -i lo
This component of the rule matches if the interface that the packet is using is the "lo" interface. The "lo" interface is another name for the loopback device. This means that any packet using that interface to communicate (packets generated on our server, for our server) should be accepted.  
I believe some people may specify "normal" network interfaces here e.g. `eth0` etc

*****************

## Logging
LOG module
To enable logging option you need to use LOG iptables/kernel module. It turn on kernel logging of matching packets. When this option is set for a rule, the Linux kernel will print some information on all matching packets (like most IP header fields) via the kernel log.  

### By default this log output will come out at **/etc/log/syslog**
Article on changing log output file <http://mugurel.sumanariu.ro/linux/force-iptables-to-log-messages-to-a-different-log-file/>


## modify iptables to LOG
.  
The idea below is log IP packets that dont get ACCEPTED - just before it fall to the final DROP rule
```
|----------------------------------------------
| Rules that get ACCEPT'ed
|-----------------------------------------------
|  if not accepted IP packets fall down to these rules - or CHAIN policy of DROP
| 
|  Rule for LOGGING
|
| Final DROP - rule or CHAIN policy
|
```
 e.g.
```
iptables -A INPUT -m limit --limit 5/m --limit-burst 7 -j LOG --log-prefix "MIKES INPUT:DROP:" --log-level 6

# Reject all other inbound - default deny unless explicitly allowed
-A INPUT -j DROP

```
or alternatively
```
iptables -A INPUT -s 1.1.1.1 -m limit --limit 5/m --limit-burst 7 -j LOG --log-prefix '** HACKERS **'--log-level 4

```

* --log-level 4: Level of logging. The level # 4 is for warning.
* --log-prefix '*** TEXT ***': Prefix log messages with the specified prefix (TEXT); up to 29 letters long, and useful for distinguishing messages in the logs.

  LOG
       Turn on kernel logging of matching packets.  When this option is set for a rule, the Linux kernel will print some information  on  all  matching  packets
       (like most IP header fields) via the kernel log (where it can be read with dmesg or syslogd(8)).  This is a "non-terminating target", i.e. rule traversal
       continues at the next rule.  So if you want to LOG the packets you refuse, use two separate rules with the same matching criteria, first using target LOG
       then DROP (or REJECT).

       --log-level level
              Level of logging (numeric or see syslog.conf(5)).

       --log-prefix prefix
              Prefix log messages with the specified prefix; up to 29 letters long, and useful for distinguishing messages in the logs.

       --log-tcp-sequence
              Log TCP sequence numbers. This is a security risk if the log is readable by users.

       --log-tcp-options
              Log options from the TCP packet header.

       --log-ip-options
              Log options from the IP packet header.

       --log-uid
              Log the userid of the process which generated the packet.

