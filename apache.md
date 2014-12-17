[back to home](Home.md)

# Apache

* [Apache.org getting started reference](http://httpd.apache.org/docs/2.4/getting-started.html)
* [Apache - directive quick reference](http://httpd.apache.org/docs/2.4/mod/quickreference.html)

***********
## How to understand modrewrite

* [Beginners intro modrewrite](https://www.addedbytes.com/articles/for-beginners/url-rewriting-for-beginners/)
* Offical -good-  intro- Including  info on **apache's perl based regular expressions**- <http://httpd.apache.org/docs/2.4/rewrite/intro.html>
* [Mod rewrite cheatsheet - shows list of flags](http://www.cheatography.com/davechild/cheat-sheets/mod-rewrite/)

*********

* [configuring /etc/hosts](etc-hosts.md) - Configuring `/etc/hosts`  with example
* [configuring virtual hosts](virtual-hosts.md) - Apache virtual hosts config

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
