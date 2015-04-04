[back to home](Home.md) | [Back to security](security.md)

# Examples / Specific fail2ban how tos

**************

# General Apache specific how to 

* Good article - <http://linuxaria.com/howto/how-to-protect-apache-with-fail2ban>  
**Importantly it contains instructions pretty much on the exact items I want to get sorted** i.e.

    * enable standard apache jail `[apache]`
    * enable [apache-noscript]
    * enable [phpmyadmin] - although this isnt in `/etc/fail2ban/fail2ban.conf[.local]` or `/etc/fail2ban/filter.d` so I suspect its a custom filter written?


***************
## add-apache-post-flood-rule

**Note: I suspect this POST flood rule probably isnt what Im after - from my research POST flood attacks seem to have an intention similar to DOS/DDOS attacks, i.e. overwhelm the server as opposed to intrusion**  
I suspect the standard apache "jail", defined in `/etc/fail2ban/jail.conf[local]`  - using the filter `[apache-auth]` is a better fit for  my authentication issues. 

* <http://admintweets.com/fail2ban-add-apache-post-flood-rule/>

from author
> If you have problems with POST flood attacks on your web site, fail2ban may be right tool for you. fail2ban can via regex 
> scan any log file and add appropriate ban rule for undesirable behavior IPs. In this example we will block any client which 
> exceed 10 POST requests in 10 seconds.

In your jail.conf  (usually in /etc/fail2ban/) add

```
#!

[apache-post]
 enabled = true
 filter = apache-post
 action = iptables[name=httpd, port=80, protocol=tcp]
 sendmail-whois[name=post_block, dest=yourmail@example.com]
# log path needs to be configured for apache on Ubuntu
 logpath = /var/log/apache2/access.log
 findtime = 10
 bantime = 183600
 maxretry = 10
```

And add new filter apache-post.conf in filter.d directory


```

# Fail2Ban configuration file
 #
 #
 # $Revision: 1 $
 #
 [Definition]
 # Option: failregex
 # Notes.: Regexp to catch known spambots and software alike. Please verify
 # that it is your intent to block IPs which were driven by
 # abovementioned bots.
 # Values: TEXT
 #
 failregex = ^<HOST> -.*"POST.*
 # Option: ignoreregex
 # Notes.: regex to ignore. If this regex matches, the line is ignored.
 # Values: TEXT
 #
 ignoreregex =

```
Then  /etc/init.d/fail2ban restart and you are ready to go.


