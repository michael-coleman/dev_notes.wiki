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


------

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
# Also - I believe this is needed to allow NTP (network time protocol)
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

# Attempt to block portscans - not tested yet
# should be tested by: reducing timeout to say, 10mins + running scan + check results - does firewall block all 
# ports/requests from the "attackers" IP address? 
# Anyone who tried to portscan us is locked out for an entire day.
# -A INPUT   -m recent --name portscan --rcheck --seconds 86400 -j DROP
# -A FORWARD -m recent --name portscan --rcheck --seconds 86400 -j DROP
 
# Once the day has passed, remove them from the portscan list - not tested yet
# -A INPUT   -m recent --name portscan --remove
# -A FORWARD -m recent --name portscan --remove
 
# These rules add scanners to the portscan list, and log the attempt. - not tested yet
# -A INPUT   -p tcp -m tcp --dport 139 -m recent --name portscan --set -j LOG --log-prefix "Portscan:"
# -A INPUT   -p tcp -m tcp --dport 139 -m recent --name portscan --set -j DROP
# -A FORWARD -p tcp -m tcp --dport 139 -m recent --name portscan --set -j LOG --log-prefix "Portscan:"
# -A FORWARD -p tcp -m tcp --dport 139 -m recent --name portscan --set -j DROP


#  ** NOTE ** this rule will capture traffic on a port and then REDIRECT to another port ON THE INPUT CHAIN
# e.g. this is good if a client is trying to connect to say port <1234> and your service is listening on <80>, this redirects 
# traffic on <1234>  to port <80>  BUT <80> has to be open.
# in other words  its a good way to capture traffic you would otherwise miss.
# If  you want to "obfuscate" the service by listening on <1234> and BLOCKING <80> this  WONT WORK - all that happens 
# is traffic will be sent to a blocked port <80>
# -t nat -I PREROUTING -p tcp -m tcp --dport <exposed-port-num> -j REDIRECT --to-ports <internal-port-num>

# Force SYN packets check - not tested yet
# iptables -A INPUT -p tcp ! --syn -m state --state NEW -j DROP

# Drop all NULL packets - not tested yet
# iptables -A INPIT -p tcp --tcp-flags ALL NONE -j DROP

# -------------------------------------------------------------------------------------------
# End specific rules - start final, general and POLICY rules
# -------------------------------------------------------------------------------------------
#
# The order of iptables rules matters - these rules in the section below must be registered into the rules sets
# at the end of their respective chains 
#

#  log dropped packets to /var/log/syslog
# Note: this rule does not explicitly match a "dropped" packet - it will simply match all packets in the INPUT
# chain that were not ACCEPTED - just before the final REJECT or DROP rule or policy, this means you must
# 1. position this as the LAST rule on the INPUT chain 
# -- AND --
# 2. have a   REJECT or DROP rule or policy as the final "rule"
-A INPUT -m limit --limit 5/min -j LOG --log-prefix "iptables denied: " --log-level 7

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


COMMIT

```
