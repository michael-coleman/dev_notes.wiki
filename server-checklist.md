[Back to home](Home.md)

# New server checklist

*******
### Create new "droplet"

* use "create with public key option" 

***********
###  Connect To Your Droplet with SSH


*********

### Move SSH service to obscure port

**********

### Establish firewall

This should be established ASAP, ideally you should have the firewall steps and scripts worked out BEFORE setting up server so that the "unsecured" period is as short as possible.  
Is this true?, i.e. what risk is there when there is no firewall, but also no services yet? 

#### Possible risks?

Malicious actions from either Randomised scheduled IPv4 bots OR less likely that the IP address belonged to a busy server previously.

* SSH bruteforce - I think this is the only exposed service on a brand new server -  in which case they would only realistically have a shot at logging in with root user, as likelihood of guessing user: 'michael' would be pretty low.  
So unless the root user had a blank or extremely obvious password, I would say the server would be safe from scripted attacks.

* Create script with iptables rules - (persisting-rules.md)
* Run script

*********
### Create new "regular" (non root) user


********

### "harden" SSH

* disable - password entry
* disable SSH root login

*******

### Additional steps






