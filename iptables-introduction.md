[Back to home](Home.md) | [Back to security](security.md)

# Iptables introduction

### Defintion from iptables man page
Iptables  and ip6tables are used to set up, maintain, and inspect the tables of IPv4 and IPv6 packet filter rules in the Linux kernel.  

### Definition from the article below
 iptables directs packets that come through its interface (direct the packet to the appropriate chain, check it against each rule until one matches, issue the default policy of the chain if no match is found)

### Resources

Alot of definitions here come from

* [digital ocean - how iptables works tutorial](https://www.digitalocean.com/community/tutorials/how-the-iptables-firewall-works)
* Also the iptables man page

```
$ man iptables
```
is a good resource to read

************
## Yet another iptables introduction / Overview  
In a nutshell, an iptables firewall configuration consists of a set of built-in "chains" (grouped into four "tables") that each comprise a list of "rules". For every packet, and at each stage of processing, the kernel consults the appropriate chain to determine the fate of the packet.

Chains are consulted in order, based on the "direction" of the packet (remote-to-local, remote-to-remote or local-to-remote) and its current "stage" of processing (before or after "routing"). See Figure 1.

* ![diagram](http://www.linuxjournal.com/files/linuxjournal.com/ufiles/imagecache/large-550px-centered/u1002061/10822f1.png)

When consulting a chain, the packet is compared to each and every one of the chain's rules, in order, until it matches a rule. Once the first match is found, the action specified in the rule's target is taken. If the end of the chain is reached without finding a match, the action of the chain's default target, or policy, is taken.

A chain is nothing more than an ordered list of rules, and a rule is nothing more than a match/target combination. A simple example of a match is "TCP destination port 80". A simple example of a target is "accept the packet". Targets also can redirect to other user-defined chains, which provide a mechanism for the grouping and subdividing of rules, and cascading through multiple matches and chains to arrive finally at an action to be taken on the packet.

Every iptables command for defining rules, from the very short to the very long, is composed of three basic parts that specify the table/chain (and order), the match and the target (Figure 2).

![](http://www.linuxjournal.com/files/linuxjournal.com/ufiles/imagecache/large-550px-centered/u1002061/10822f2.png)

Figure 2. Anatomy of an iptables Command  
To configure all these options and create a complete firewall configuration, you run a series of iptables commands in a specific order.  
iptables is incredibly powerful and extensible. Besides its many built-in features, iptables also provides an API for custom "match extensions" (modules for classifying packets) and "target extensions" (modules for what actions to take when packets match).

************

## Definitions

## Tables 
Several different tables may be defined.  Each table contains a number of built-in chains and may also contain user-defined chains
Some of the main tables are

* **filter**
When issuing commands to iptables e.g. `$ iptables -A .......` This is the default table (if no -t option is passed).  
It contains the built-in chains INPUT (for packets destined to local sockets), FORWARD (for packets being routed through the box), and OUTPUT (for locally-generated packets).  
.  
* **nat**
This table is consulted when a packet that creates a new connection is encountered.  It consists of three  built-ins:  
    * PRE‐ROUTING (for altering packets as soon as they come in), 
    * OUTPUT (for altering locally-generated packets before routing), and
    * POSTROUTING (for altering packets as they are about to go out).  
.  
* **mangle**
This table is used for specialized packet alteration.  Until kernel 2.4.17 it had  two  built-in  chains:  
    * PREROUTING  (for altering incoming packets before routing) and 
    * OUTPUT (for altering locally-generated packets before routing).  Since kernel 2.4.18, three other built-in chains are also supported: INPUT, FORWARD  and POSTROUTING (for altering packets as they are about to go out).

* and there are more tables too....

## CHAINS
A user can create chains as needed. There are three chains defined by default (in the FILTER tables). They are:

### INPUT
This chain handles all packets that are addressed to your server.   
Definition form the iptables man page:  
INPUT *-  (for packets destined to local sockets)*
### OUTPUT
This chain contains rules for traffic created by your server.  
From man page: OUTPUT (for locally-generated packets)

### FORWARD
This chain is used to deal with traffic destined for other servers that are not created on your server. This chain is basically a way to configure your server to route requests to other machines.  
in other words:  
`FORWARD` chain  
This refers to packet traffic whose destination is another **network adapter** on the network.  
I believe this makes its use case distinctly different to when you want to forward traffic from a `firewall port >> port (on the server running iptables)` 

## Defintion - policy

a CHAIN policy is the action/target that is used  as the default policy of the chain - i.e. if no match is found on any of the  actual rules)

## Tables




***************

## How iptables works

The iptables firewall operates by comparing network traffic against a set of rules. The rules define the characteristics that a packet must have to match the rule, and the action that should be taken for matching packets.

### Matching packets to rules
There are many options to establish which packets match a specific rule. You can match the packet protocol type, the source or destination address or port, the interface that is being used, its relation to previous packets, etc.

### when a packet matches a rule
When the defined pattern matches, the **action** that takes place is called a **target**.  
Note: `target` may not be the best word, but I think "action" and "target" can be considered synonyms in regard to iptables.  
**example of iptables referring to a ""target** if you run the command
```
$ sudo iptables -vnL
```
you will see output like:
```
Chain INPUT (policy DROP 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination         
  299 13612 fail2ban-ssh  tcp  --  *      *       0.0.0.0/0            0.0.0.0/0            multiport dports 22
 1674  205K ACCEPT     all  --  lo     *       0.0.0.0/0            0.0.0.0/0           
68523   16M ACCEPT     all  --  *      *       0.0.0.0/0            0.0.0.0/0            ctstate RELATED,ESTABLISHED
    7   420 ACCEPT     tcp  --  *      *       0.0.0.0/0            0.0.0.0/0            tcp dpt:1978
 2268  131K ACCEPT     tcp  --  *      *       0.0.0.0/0            0.0.0.0/0            tcp dpt:80
 2875  171K DROP       all  --  *      *       0.0.0.0/0            0.0.0.0/0           

Chain FORWARD (policy DROP 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination         

Chain OUTPUT (policy ACCEPT 81953 packets, 92M bytes)
 pkts bytes target     prot opt in     out     source               destination         

Chain fail2ban-ssh (1 references)
 pkts bytes target     prot opt in     out     source               destination         
  299 13612 RETURN     all  --  *      *       0.0.0.0/0            0.0.0.0/0 
```
You can see here how iptables refers to **target**
A target can be a final policy decision for the packet, such as `ACCEPT`, or `DROP`. It can also be move the packet to a different chain for processing, or simply log the encounter. There are many options.

### CHAINS
These rules are organized into groups called chains. A chain is a set of rules that a packet is checked against sequentially. When the packet matches one of the rules, it executes the associated `action` and is not checked against the remaining rules in the chain.

## CHAIN POLICIES
Each chain can contain zero or more rules, and has a default policy. The policy determines what happens when a packet drops through all of the rules in the chain and does not match any rule. You can either drop the packet or accept the packet if no rules match.

## Traffic states
Through a module that can be loaded via rules, iptables can also track connections. This means you can create rules that define what happens to a packet based on its relationship to previous packets. We call this capability "state tracking", "connection tracking", or configuring the "state machine".

**********
## Things to Keep in Mind
the order of the rules in each chain matter. A packet must not come across a more general rule that it matches if it is meant to match a more specific rule.

Because of this, rules near the top of a chain should have a higher level of specificity than rules at the bottom. You should match specific cases first, and then provide more general rules to match broader patterns. If a packet falls through the entire chain (doesn't match any rules), it will hit the most general rule, the default policy.

For this reason, a chain's default policy very strongly dictates the types of rules that will be included in the chain. A chain with the default policy of ACCEPT will contain rules that explicitly drop packets. A chain that defaults to DROP will contain exceptions for packets that should be specifically accepted.