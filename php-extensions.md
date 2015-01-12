[Back to home](Home.md) | [php-home](php.md)

# PHP extensions in ubuntu

**********

NOTE: these notes are pretty incomplete - work in progress

The way PHP seems to load extension - seems to be as a cascading series of lower config file includes - similar to the apache config

* [Managing PHP 5.4 Extensions on Ubuntu](http://www.lornajane.net/posts/2012/managing-php-5-4-extensions-on-ubuntu) - **GOOD** Explanation how PHP extensions/modules are managed in PHP 5.4 on Ubuntu

NOTE: I think when you install a module in PHP - its config may be loaded automatically and then the equivalent of
```
$ php5enmod <module>
```
is run.  Like apache conf this command creates a symlink in the `/etc/php5/apache2/conf.d` directory (at least im 80% sure it does) .  
To unlink, use the delightfully predictably-named `php5dismod <module>`

```
~$ cat /etc/php5/cli/conf.d/20-xdebug.ini
```
### PHP config structure - /etc/php5
```
php5
├── apache2
│   ├── [conf.d]
│   │     └──
│   ├── php.ini
│   └── php.ini.copy-original-production
├── cli
│   ├── [conf.d]
│   │     └──
│   └── php.ini
└── mods-available
    ├── gd.ini
    ├── json.ini
    ├── mcrypt.ini
    ├── mysqli.ini
    ├── mysql.ini
    ├── opcache.ini
    ├── pdo.ini
    ├── pdo_mysql.ini
    ├── pdo_sqlite.ini
    ├── readline.ini
    ├── sqlite3.ini
    ├── xdebug.ini
    └── xsl.ini
```

**************

## PHP extension  - using xdebug as an example

> need to add "extension=xdebug.so" to php.ini in order to load module 



output will be 
```
zend_extension=xdebug.so
```


*************
##  install  xdebug

First **check to see if xdebug is installed**
```
~$ dpkg -l | grep xdebug
```
if not installed run:
```
sudo apt-get install php5-xdebug
```

************
## Configuring xdebug

## Check `php-xdebug` module is being loaded 

### Easy way - shows modules loaded into php
```
~$ php -m
```

execute a page with phpinfo(); PHP function and make sure that you have Xdebug extension enabled. The xdebug section of the document with the installed version should be available.

## The output for a properly configured xdebug install will look like (varies depending on setup):  

![xdebug config](http://confluence.jetbrains.com/download/attachments/37238246/xdebug_phpinfo.png)  

![xdebug config2](http://wiki.eclipse.org/images/b/be/PHP_INI2.png)
  
## Make sure xdebug.ini file is being parsed by the php engine 
in the `phpinfo()` output, the `php-xdebug.ini` should be  showing in the Additional .ini files parsed.
alternatively, use:
```
~$ php --ini
```
and you should see:
```
/etc/php5/cli/conf.d/20-xdebug.ini
```
**Note:** This output will only show the **symlinks** of the files that are being parsed.

************

## Provide `.ini` config details

### **Update:** Phpstorm 8 seems to pass  basic configuration flags to php when it runs xdebug - which seems to provide basic config details - which may be sufficient to get xdebug working e.g. (for a single script).  
Also, if running a single script, the URL of the script to be debugged is passed into the php engine.  
 If "extra" config details are needed then the below config process may be needed.


*******

## try those config options above
Some are likely to already be set - so can check with 
```
$ php -i | grep xdebug | less
```
Here is an example that has worked for  me (after following official instructions)


```
#!ini

zend_extension=xdebug.so
xdebug.remote_enable=1
xdebug.idekey=PHPSTORM

```


## Now restart Apache.
```
~$ sudo service apache2 restart
```

*************

## Phpstorm config

see [using xdebug with phpstorm](phpstorm-debugging.md) page for this

********
## Resources
The following resources were helpful in writing this guide

* [laracasts - GOOD general phpstorm tut.](https://laracasts.com/series/how-to-be-awesome-in-phpstorm/episodes/19)
* [xdebug site - FAQS](http://xdebug.org/docs/faq)
