[Back to home](Home.md)

# Configuring Apache2 Virtual Hosts

Folder with `virtual host` files to be configured
~~~~
/etc/apache2/sites-available
~~~~


## Remember to restart apache - After changing files 
~~~~
$ sudo service apache2 restart
~~~~

************
## Example of a working virtual hosts file

```
 <VirtualHost *:80>
  2         # The ServerName directive sets the request scheme, hostname and port that
  3         # the server uses to identify itself. This is used when creating
  4         # redirection URLs. In the context of virtual hosts, the ServerName
  5         # specifies what hostname must appear in the request's Host: header to
  6         # match this virtual host. For the default virtual host (this file) this
  7         # value is not decisive as it is used as a last resort host regardless.
  8         # However, you must set it for any further virtual host explicitly.
  9         #ServerName www.example.com
 10 
 11         # IMPORTANT NOTE:
 12         # This quotenowsoftware.co.nz /etc/hosts and virtual host setup
 13         # is just temporary to allow wordpresses url system to function 
 14         # so wordpress will function long enough to change url to "thequotenow.co.nz"
 15 
 16         ServerAdmin webmaster@localhost
 17         ServerName thequotenow.co.nz
 18         ServerAlias www.thequotenow.co.nz
 19         DocumentRoot /var/www/html/thequotenow.co.nz/wordpress
 20 
 21         <Directory "/var/www/html/thequotenow.co.nz/wordpress/">
 22                 AllowOverride All
 23                 Allow from all
 24                 # New Directive (apparently) needed from apache 2.4.3 onwards
 25                 Require all granted
 26         </Directory>
 27         # Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
 28         # error, crit, alert, emerg.
 29         # It is also possible to configure the loglevel for particular
 30         # modules, e.g.
 31         #LogLevel info ssl:warn
 32 
 33         ErrorLog ${APACHE_LOG_DIR}/error.log
 34         CustomLog ${APACHE_LOG_DIR}/access.log combined
 35 
 36         # For most configuration files from conf-available/, which are
 37         # enabled or disabled at a global level, it is possible to
 38         # include a line for only one particular virtual host. For example the
 39         # following line enables the CGI configuration for this host only
 40         # after it has been globally disabled with "a2disconf".
 41         #Include conf-available/serve-cgi-bin.conf
 42 </VirtualHost>
 43 
 44 # vim: syntax=apache ts=4 sw=4 sts=4 sr noet
~                                                 
```
