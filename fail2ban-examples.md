[back to home](Home.md) | [Back to security](security.md)

# Examples / Specific fail2ban how tos

**************

# General Apache specific how to 

* Good article - <http://linuxaria.com/howto/how-to-protect-apache-with-fail2ban>  
**Importantly it contains instructions pretty much on the exact items I want to get sorted** i.e.

    * enable standard apache jail `[apache]`
    * enable [apache-noscript]
    * enable [phpmyadmin] - although this isnt in `/etc/fail2ban/fail2ban.conf[.local]` or `/etc/fail2ban/filter.d` so I suspect its a custom filter written?


