[Back to home](Home.md)

## Saving your iptables Configuration

Note: By default, the rules that you add to iptables are ephemeral. This means that when you restart your server, your iptables rules will be gone.


### This how to came from official ubuntu docs for 
For more background on the below steps to setup **AND SAVE** iptables rules, see:
https://help.ubuntu.com/community/IptablesHowTo

## How to setup a script to save and reload iptables rules on reboot

1. Create file to hold firewall rules and copy rules into this file:
~~~~
/etc/iptables.firewall.rules
~~~~

2. Create a new script:
~~~~
/etc/network/if-pre-up.d/iptablesload
~~~~
3. Copy following code into script
~~~~
#!/bin/sh
iptables-restore < /etc/iptables.firewall.rules
exit 0
~~~~
4. Give script execute permissions
sudo chmod +x -v /etc/network/if-pre-up.d/iptablesload

************************************
IMPORTANT
**********************************

This only saves and reloads the **rules** on reboot - but **DOES NOT RELOAD THE FIREWALL ITSELF**  
The firewall not loading on reboot is likely a safety feature to enable admins to re-connect to a server in case of reboot power failure etc.
