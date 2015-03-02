[Back to home](Home.md) | [back to security](security.md)

## This is set of iptables rules that provide a pretty standard firewall setup.

## one off rule to allow remote mysql - connections 
Note: `my.cnf` and DBMS user accounts etc will also need to be configured to allow this.  
.  
NOTE: This doesn't work

~~sudo iptables -A INPUT -p tcp -m state --state NEW,ESTABLISHED -m tcp --dport 3306 -j ACCEPT~~

Need to **insert** not append rule:
~~~~
sudo iptables -I INPUT -p tcp -m state --state NEW,ESTABLISHED -m tcp --dport 3306 -j ACCEPT
~~~~
.  
Not sure how secure this is so security needs to be considered, i.e.

* open port only on "as needed basis"  for mysql sessions.  
.  
* **Use a different (obscure) port number**  
.  
* Consult community - serverfault.stackexchange ask
    - "why the first rule doesnt work"
    - How to write a rule that is secure



## Main Rules template to be copied and pasted into custom config file
~~~~
/etc/iptables.firewall.rules
~~~~
(see saving iptables rules for reboot file)


****

##  BE SURE TO GET THE TEXT RIGHT - Iptables is pretty finicky
e.g. make sure to include *filter at start and COMMIT at end


Text to be copied starts here 

```
#!

*filter

# Mikes custom iptables rules script
#

# Allow all loopback traffic (lo0)
-A INPUT -i lo -j ACCEPT

# The purpose of this rule, is to maintain any established SSH connection, i.e.
# if you are configuring a firewall over SSH and apply a rule which would otherwise
# BLOCK SSH CONNECTIONS - this will hopefully maintain your connection!
# Accept all established inbound connections
-A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT


# Allow all outbound traffic (Im figuring this will allow git pulling, wget'ing etc)
#
# I suspect this rule is generally applied by default config - if not, use:
# -A OUTPUT -j ACCEPT


# Allow SSH connections
#
#    ********************* IMPORTANT **************************
# CHECK the --dport number is the one specified in /etc/ssh/sshd_config 
# e.g. it could be 1978 if you want more secure ssh
-A INPUT -p tcp --dport 22 -j ACCEPT


# Allow ping - (optional)
# -A INPUT -p icmp -m icmp --icmp-type 8 -j ACCEPT


# Allow HTTP connections from anywhere (the normal ports for websites)
-A INPUT -p tcp --dport 80 -j ACCEPT


# With this option commented none of the traffic will be logged.
# If you would like to log dropped packets to syslog:
#
# -I INPUT 5 -m limit --limit 5/min -j LOG --log-prefix "iptables denied: " --log-level 7

# Any unmatched packets  on INPUT chain will be dropped
# Note: it seems - whilst iptables rules will not persist beyind a reboot by default.  a policy will.
# In this case, the rule below will lock a SSH session out if there is no matching ACCEPT rule
# which could occur on a server reboot - i.e. this policy would lock you out
-P INPUT DROP

# Any unmatched packets  on FORWARD chain will be dropped
-P FORWARD DROP

# Reject all other inbound - as a general "catch all" rule - you might want to use this rule if you dont want a 
# DROP policy on the input chain (so you can get back into server of rules are reset)
#-A INPUT -j DROP

# This rule will allow port forwarding on the local machine
#  ** NOTE ** this rules works from command line - havent run from a script yet
# This causes ipatbles to perform NAT, but on the same machine, changing request packets' destination port from say 
# <1234> to <80> , and that seems to work so far , BUT
# still not sure if the response packets' originating port needs  to be changed from <80> back to <1234>
# -t nat -I PREROUTING -p tcp -m tcp --dport <exposed-port-num> -j REDIRECT --to-ports <internal-port-num>

COMMIT

```