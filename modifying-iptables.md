[Back to home](Home.md) | [back to security](security.md)

# Using and configuring iptables rules

*****************
## Obtaining help for a specific command
showing example for --match iprange

```
iptables --match iprange --help
```

**************
## Usage tutorials

Here is a good [article on how to configure iptables](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-using-iptables-on-ubuntu-14-04)

****************

~~Note: If you have changed iptables rules via the commands below and iptables doesn't update, then running the following may help: $ sudo service iptables restart~~ this may apply on other linux distros - but dont think so on ubuntu

***************
## Usage command examples


To see current iptable rules
```
sudo iptables -L
```
or ( more verbose )
```
sudo iptables -vnL  
```
To show a results for a specific table
```
$ sudo iptables -vnL -t nat
```

From man page: 

* -L, --list [chain] List all rules in the selected chain.  If no chain is selected, all chains are listed. Like every other iptables 
 command, it applies to the specified table (filter is the default)
* `-n` lists the number of the port

We can see the output in a format that reflects the commands necessary to enable each rule and policy by instead using the -S flag:
~~~~
sudo iptables -S
~~~~
In other words, To replicate the configuration, we'd just need to type sudo iptables followed by each of the lines in the output. 

If you do have rules in place and wish to scrap them and start over, you can flush the current rules by typing:
(NOTE - THIS DID NOT WORK FOR ME - IT DID THE EXACT OPPOSITE AND ADDED DOZENS OF STRICT RULES AND TOTALLY LOCKED SERVER DOWN)
~~~~
sudo iptables -F
~~~~

******************************************************************

## Adding / modifying rules - basic structure and syntax

To add a new rule (which will only last as long as the server stays up) commands have following syntax:
If no table is specified (and its usually not) default table of `filter` is used
(need to confirm , but I believe this is basically how it works)
~~~~
iptables [-t table] {-A|-C|-D} chain rule-specification TARGET
~~~~
So basically the structure is
```
$ iptables <-A, -I > <CHAIN>  <rule match criteria> -j <TARGET/action to perform when matched>
```

## Accept all rule
As an example to help understand the basic structure of a rule consider this rule:
```
sudo iptables -A INPUT -j DROP
```
(Im pretty sure) This rule will match every packet - and (in this case) subsequently DROP those matched packets .

### An example of a more typical rule command looks like:
~~~~
$ sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
~~~~

`-A` flag appends a rule to the end of a chain. This is the portion of the command that tells iptables that we wish to add a new rule, that we want that rule added to the end of the chain, and that the chain we want to operate on is the INPUT chain.  
.  
`-m conntrack:` iptables has a set of core functionality, but also has a set of extensions or modules that provide extra capabilities.  
In this portion of the command, we're stating that we wish to have access to the functionality provided by the conntrack module. This module gives access to commands that can be used to make decisions based on the packet's relationship to previous connections.  
`--ctstate: ` This is one of the commands made available by calling the conntrack module. This command allows us to match packets based on how they are related to packets we've seen before.  
We pass it the value of ESTABLISHED to allow packets that are part of an existing connection. We pass it the value of RELATED to allow packets that are associated with an established connection. This is the portion of the rule that matches our current SSH session.
.  
`* -j ACCEPT`: 
From man pages:  
`-j, --jump target` This  specifies  the  target  of  the  rule; i.e., what to do if the packet matches it.  To me the `-j` is simply a standard option flag used in a classic sense, i.e. its telling the program "Im using the `-j ` option, and heres what Im passing to it".  
`ACCEPT` - Here, we tell iptables that packets that match the preceding criteria should be accepted and allowed through

## More parameters
-p tcp: This option matches packets if the protocol being used is TCP. This is a connection-based protocol that will be used by most applications because it allows for reliable communication.
--dport: This option is available if the -p tcp flag is given. It gives a further requirement of matching the destination port for the matching packet.
e.g.
~~~~
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
~~~~
 matches for TCP packets destined for port x.


************

### Specific use case - Allow all incoming connections
Run the following. It'll **insert** the rule at the top of your iptables and will allow all traffic unless subsequently handled by another rule.
~~~~
iptables -I INPUT -j ACCEPT
~~~~
There is  **more allow all rules** at [this superuser.com post](http://superuser.com/questions/634469/need-iptables-rule-to-accept-all-incoming-traffic)

**********

##  Viewing the changes after we modified firewall rules:
~~~~
sudo iptables -L
~~~~

***********
## changing the default policy for a CHAIN


to modify the default policy of our INPUT chain. We can do this by typing:
```
$ sudo iptables -P INPUT DROP
```
This will catch any packets that fall through our INPUT chain, and drop them. This is what we call a default drop policy.   
One of the implications of this type of a design is that it falls back on dropping packets **if the rules are flushed.**
