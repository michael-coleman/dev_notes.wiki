[back to home](Home.md)

# Apache

* [Official Apache.org getting started reference](http://httpd.apache.org/docs/2.4/getting-started.html) - If you're completely new to the Apache HTTP Server, or even to running a website at all, you might not know where to start, or what questions to ask. This document walks you through the basics.
* [Official Apache - directive quick reference](http://httpd.apache.org/docs/2.4/mod/quickreference.html)
* [Good video tutorial series](https://www.youtube.com/watch?v=VZmartTvwxI&list=PLAfhZD5UnLHIzLL5_c9RBNSGyMCaqjxRG)
***********
## Mod rewrite

* [modrewrite](apache-modrewrite.md)


*********
## etc hosts

* [configuring /etc/hosts](etc-hosts.md) - Configuring `/etc/hosts`  with example

*********
## Virtual hosts

* [configuring virtual hosts](virtual-hosts.md) - Apache virtual hosts config

*********
## htaccess config

* [basic htaccess config examples](htaccess.md) -

```
# prevent directory listing
IndexIgnore *

# Custom 404
ErrorDocument 404 /mikesCustom404.html
```

*********

## Managing traffic to apache

* [apache traffic blacklists](apache-blacklists.md) - i.e. because the firewall allows ANY and ALL http traffic on port 80 - then Apache should be configured (usually via htaccess) to provide further checks against the traffic trying to access your web server

*******

## Apache directives

#### AllowOverride
You need to modify the line containing AllowOverride None to read AllowOverride All. This tells Apache that it's okay to allow .htaccess files to over-ride previous directives. You must reload Apache before this change will have an effect:

*********
## useful apache commands

Show if a module is loaded (e.g. mod_rewrite)
```
$ sudo apache2ctl -M
```

************
## Scenario specic how to's

* How to reconfigure default virtual host to reject traffic pointed from other domains - <http://webmasters.stackexchange.com/questions/72689/block-a-random-domain-pointing-at-my-dedicated-ip/72694#72694>
