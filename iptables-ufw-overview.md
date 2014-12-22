[Back to home](Home.md) | [back to security](security.md)
# iptables-ufw-overview

## Introduction ufw and iptables

WARNING: You want to be extremely careful when configuring iptables rules, particularly if you’re SSH’d into a server, because one wrong command can permanently lock you out until it’s manually fixed at the physical machine.

If you do get locked out apparently you can reconnect using Digital Oceans Console


## What is iptables - UFW?

## ufw is basically a front end to iptables
From ubuntu docs:  
The default firewall configuration tool for Ubuntu is ufw. Developed to ease iptables firewall configuration, ufw provides a user friendly way to create an IPv4 or IPv6 host-based firewall.

## iptables
iptables is a command-line firewall utility that uses policy chains to allow or block traffic. When a connection tries to establish itself on your system, iptables looks for a rule in its list to match it to. If it doesn’t find one, it resorts to the default action.

## How they work
When system is booted, there is no firewall rules. Kernel is not saving those to anywhere.
When you run iptables (the lowlevel tool for manipulating netfilter firewall rules in Linux), the rule is loaded into the kernel only, and therefore are in RAM.

If you don't start UFW (or some other firewall manager), your iptables is empty. Also, default rule for each chain (FORWARD, INPUT, OUTPUT) is ACCEPT, so everything is allowed.

Therefore to have a firewall available after booting, you must load iptables rules into the kernel. You can do this manually by adding iptables rules to a script that is run on boot, such as /etc/rc.local, or use a tool to do the for you. 
 ufw is one such tool and when enabled it will take care of loading firewall rules on boot for you, if it is integrated into the boot process like the README says.

So UFW is not just checking, it's actually putting those rules in place, and creating additional chains it uses for rule management.

## Basic server security strategy
Our basic strategy will be to lock down everything that we do not have a good reason to keep open.

## Activating UWF after a reboot
It seems UWFs default behaviour is that doesnt start after a reboot.
Which means - to be safe maybe run `ufw status verbose` check after reboots and updates 

*******************************************
IMPORTANT -
******************************************
My experience has been that iptables is **THE** actual firewall e.g. When `ufw status` returns "inactive"
 it is iptables rules e.g. `iptables -L or -S` that determine what services can get through or not.
as verified by connecting with mysql monitor and running `nmap -A against server`



### Ubuntu docs
https://help.ubuntu.com/community/UFW

**************************************************************************
#     USAGE
**************************************************************************


### Basic commands - generally all commands need to be run as sudo

### Show status
~~~~
$ sudo ufw status verbose
~~~~
Im assuming this "status" tells you whether or not the actual iptables - low level tool is running


### Enable UFW

To turn UFW on **with the default set of rules**:
````
sudo ufw enable
````
You can also read the rules files in /etc/ufw (the files whose names end with .rules).

## Application Profiles
Some applications requiring open ports come with ufw profiles to make this even easier. To see the application profiles available on your local system, run the following command:
~~~~
sudo ufw app list
~~~~



********************************************
 ## Relevant config files - UFW
********************************************
* /etc/default/ufw: The main configuration for default policies, IPv6 support and kernel modules.
* /etc/ufw/before[6].rules: rules in these files are calculate before any rules added via the ufw command.
* /etc/ufw/after[6].rules: rules in these files are calculate after any rules added via the ufw command.
* /etc/ufw/sysctl.conf: kernel network tunables.
* /etc/ufw/ufw.conf: sets whether or not ufw is enabled on boot and sets the LOGLEVEL.





