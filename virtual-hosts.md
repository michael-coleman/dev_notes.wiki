[Back to home](Home.md)

# Configuring Apache2 Virtual Hosts

***********

Folder with `virtual host` files to be configured
~~~~
/etc/apache2/sites-available
~~~~
## After modifying files - need to activate or deactivate symlinks in sites-enabled folder

enable new virtual hosts config file
```
~$ sudo a2ensite example.com.conf
```
to disable
```
~$ sudo a2dissite example.com.conf
```

## Remember to restart apache - After changing files 
~~~~
$ sudo service apache2 restart
~~~~

************
## Example of a working virtual hosts file

```
 <VirtualHost *:80>
        # The ServerName directive sets the request scheme, hostname and port that
        # the server uses to identify itself. This is used when creating
        # redirection URLs. In the context of virtual hosts, the ServerName
        # specifies what hostname must appear in the request's Host: header to
        # match this virtual host. For the default virtual host (this file) this
        # value is not decisive as it is used as a last resort host regardless.
        # However, you must set it for any further virtual host explicitly.
        #ServerName www.example.com

        # IMPORTANT NOTE:
        # This quotenowsoftware.co.nz /etc/hosts and virtual host setup
        # is just temporary to allow wordpresses url system to function 
        # so wordpress will function long enough to change url to "thequotenow.co.nz"

        ServerAdmin webmaster@localhost
        ServerName thequotenow.co.nz
        ServerAlias www.thequotenow.co.nz
        DocumentRoot /var/www/html/thequotenow.co.nz/wordpress

        <Directory "/var/www/html/thequotenow.co.nz/wordpress/">
                AllowOverride All 
                Allow from all
                # New Directive (apparently) needed from apache 2.4.3 onwards
                Require all granted
        </Directory>
        # Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
        # error, crit, alert, emerg.
        # It is also possible to configure the loglevel for particular
        # modules, e.g.
        #LogLevel info ssl:warn

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined

        # For most configuration files from conf-available/, which are
        # enabled or disabled at a global level, it is possible to
        # include a line for only one particular virtual host. For example the
        # following line enables the CGI configuration for this host only
        # after it has been globally disabled with "a2disconf".
        #Include conf-available/serve-cgi-bin.conf
</VirtualHost>

# vim: syntax=apache ts=4 sw=4 sts=4 sr noet
                                 
```
