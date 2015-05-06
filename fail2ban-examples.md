[back to home](Home.md) | [Back to security](security.md)

# Examples / Specific fail2ban how tos

**************

# General Apache specific how to 

* Good article - <http://linuxaria.com/howto/how-to-protect-apache-with-fail2ban>  
**Importantly it contains instructions pretty much on the exact items I want to get sorted** i.e.

    * enable standard apache jail `[apache]`
    * enable `[apache-noscript]`
    * enable `[phpmyadmin]` this is a custom fail2ban filter written by Gina Haussage as per this blog post - <http://www.foosel.org/blog/2008/04/banning_phpmyadmin_bots_using_fail2ban>


