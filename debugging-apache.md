[back to home](Home.md) | [back to apache](apache.md)

# Debugging apache

-------

### showing if a module is loaded (e.g. mod_rewrite)

```
$ sudo apache2ctl -M
```

### view what apache has parsed and configured as the default virtualhost
```
sudo apache2ctl -D DUMP_VHOSTS
```
### list of directives that have been parsed, and brief explnation of where they are allowed

```
apachectl -L
```
Source of these option (plus others) - <http://www.terminalinflection.com/debugging-apache-dump-list-configured-virtual-hosts/>

### . 

--------------

## Debugging rewrites - get apache to report on what is happening internally with rewriting

This directive can be placed inside a virtualhost - and apparently inside `.htaccess` files

	# Enable rewrite logging to help understand apaches rewriting behaviours
	# (this rewrite debugging info gets logged to /var/log/apache2/error.log)
	# This can apprently be enabled on a per directory basis via .htaccess e.g.
	# 
	# <IfModule mod_rewrite.c>
	# 	LogLevel mod_rewrite.c:trace8
	# </IfModule>
	#
	LogLevel mod_rewrite.c:trace8	





