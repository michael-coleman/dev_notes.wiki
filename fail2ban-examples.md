[back to home](Home.md) | [Back to security](security.md)

# Examples / Specific fail2ban how tos

***************
## add-apache-post-flood-rule

* <http://admintweets.com/fail2ban-add-apache-post-flood-rule/>




```
#!

[apache-post]
 enabled = true
 filter = apache-post
 action = iptables[name=httpd, port=80, protocol=tcp]
 sendmail-whois[name=post_block, dest=yourmail@example.com]
 logpath = /var/log/httpd/access_log
 findtime = 10
 bantime = 183600
 maxretry = 10
```




**************

# General Apache specific how to 

* <http://linuxaria.com/howto/how-to-protect-apache-with-fail2ban>

Particularly it notes:

** the main configuration file is /etc/fail2ban/jail.conf and in the top of it there is an important note:**

> Fail2Ban configuration file.
>
>This file was composed for Debian systems from the original one
>  provided now under /usr/share/doc/fail2ban/examples/jail.conf
>  for additional examples.
>
> To avoid merges during upgrades DO NOT MODIFY THIS FILE
> and rather provide your changes in /etc/fail2ban/jail.local


Also it seems to maybe explain how to use the files in `/etc/fail2ban/filters.d` ie. are they actual configurations that can be read directly by fail2ban or do you need to copy paste text from them?


