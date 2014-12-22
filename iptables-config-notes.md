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

My ideas on what might work for logging - not sure if it works.
### Theory
The idea is that because my INPUT chain has a default policy of DROP, only traffic that explicitly get matched to a rule will be ACCEPTED, the IP packets that don't get matched either get DROP'ed because of the policy, or if there is a "match everything and DROP" type rule as shown below.  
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
Anyway, the idea is that those packets who dont get ACCEPT'ed by a rule - are inevitably goiing to be dropped when they get to the end of the CHAIN - this is where you insert a LOG RULE that matches everything, e.g.



```
iptables -A INPUT -j LOG --log-prefix "MIKES INPUT:DROP:" --log-level 6

# Reject all other inbound - default deny unless explicitly allowed
-A INPUT -j DROP

```


