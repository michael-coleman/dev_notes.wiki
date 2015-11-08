[back to home](Home.md)

# Apache

* [Official Apache.org getting started reference](http://httpd.apache.org/docs/2.4/getting-started.html) - If you're completely new to the Apache HTTP Server, or even to running a website at all, you might not know where to start, or what questions to ask. This document walks you through the basics.
* [Official Apache - directive quick reference](http://httpd.apache.org/docs/2.4/mod/quickreference.html)
* [Good video tutorial series](https://www.youtube.com/watch?v=VZmartTvwxI&list=PLAfhZD5UnLHIzLL5_c9RBNSGyMCaqjxRG)
***********
## Mod rewrite

* [modrewrite](apache-modrewrite.md)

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
### Accessing Apache environment variables

* official List of available apache variables and an explanation/list of "special" variables that are only available to the **rewrite_module** - <http://httpd.apache.org/docs/current/mod/mod_rewrite.html#rewritecond>
* askapache.com mod-rewrite variables cheatsheet - <http://www.askapache.com/htaccess/mod_rewrite-variables-cheatsheet.html#HTTP_HOST>

otherwise you can try obtain from a `phpinfo()` dump.  
Its all a bit fuzzy about what variables are available and where you would find them?

*********
## Apache directives

#### AllowOverride
You need to modify the line containing AllowOverride None to read AllowOverride All. This tells Apache that it's okay to allow .htaccess files to over-ride previous directives. You must reload Apache before this change will have an effect:

*********

## Debugging 

When apache isn't doing what you expect - how do you check what is going on?  
This page contains a collection of tools and techniques for debugging apache



* [debugging apache](debugging-apache.md)  
Includes
    * 

showing if a module is loaded (e.g. mod_rewrite)
```
$ sudo apache2ctl -M
```
view what apache has parsed and configured as the default virtualhost
```
sudo apache2ctl -D DUMP_VHOSTS
```
list of directives that have been parsed, and brief explnation of where they are allowed
```
apachectl -L
```
Source of these option (plus others) - <http://www.terminalinflection.com/debugging-apache-dump-list-configured-virtual-hosts/>

### . 

--------------

## Debugging rewrite


	# Enable rewrite logging to help understand apaches rewriting behaviours
	# (this rewrite debugging info gets logged to /var/log/apache2/error.log)
	# This can apprently be enabled on a per directory basis via .htaccess e.g.
	# 
	# <IfModule mod_rewrite.c>
	# 	LogLevel mod_rewrite.c:trace8
	# </IfModule>
	#
	LogLevel mod_rewrite.c:trace8	






************
# Scenario specific how to's

### Apache "catch all" virtual host config
* How to reconfigure default virtual host to reject traffic pointed from other domains - <http://webmasters.stackexchange.com/questions/72689/block-a-random-domain-pointing-at-my-dedicated-ip/72694#72694>
* default catch all virtualhost for apache aakash patel

### move web directories to "home" folder

#### Step 1 - update apache2.conf

file: /etc/apache2/apache2.conf
```
<Directory /home/user/newWebDirectory>
        Options Indexes FollowSymLinks
        AllowOverride None
        Require all granted
</Directory>
```

#### Step 2 - create virtual host

file: /etc/apache2/sites-available


        # update document root
        DocumentRoot /home/michael/temp_stuff

        # mikes testing alias
        Alias /share /usr/share
        # end mikes test alias

        <Directory /home/michael/temp_stuff>
                AllowOverride All 
        </Directory>
