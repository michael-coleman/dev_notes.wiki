[Bsck to home](Home.md) | [php-home](php.md)

# Setting up xdebug on ubuntu

## Official (very good) explanations of xdebugs config settings

* [http://xdebug.org/docs/basic](http://xdebug.org/docs/basic)
* <http://xdebug.org/docs/>
* <http://xdebug.org/docs/remote>

**************
Note: on "zend_extension" issue.  
When you install xdebug from command line, you will likely get a message along the lines: 

>  You need to add "extension=xdebug.so" to php.ini 

According to the xdebug creator, this is a mistake on the part of the debian package maintainers. See [official xdebug install page](http://xdebug.org/docs/install) (its buried in page may need to `ctrl + f` to find),

> Note: You should ignore any prompts to add "extension=xdebug.so" to php.ini — this will cause problems.

Again this, from creator : at this page <http://xdebug.org/docs/faq>  

> In order for Xdebug to work properly, including breakpoints etc. it is required that it is loaded as a Zend extension, and not > just as a normal PHP extension. Some installation tools (PEAR/PECL) sometimes advice you to use extension=xdebug.so > to load Xdebug. This is not correct. In order to fix this issue, please look for a line extension=xdebug.so in any of the INI ?
> files that are listed under "Loaded Configuration File" and "Additional .ini files parsed" in the top block. Remove this line, >and go back to the Tailored Installation Instructions.


When you install xdebug from ubuntu package repositories, it seems its default config is:
```
~$ cat /etc/php5/cli/conf.d/20-xdebug.ini
```
output will be 
```
zend_extension=xdebug.so
```
as per the debian/ubuntu package config.

From my experience (so far) this config does seem to work - and default config can basically be left alone 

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
## Check Zend Debugger is not being loaded
Not sure how to do this? It seems to be a problem other people have had, and recommend to watch out for.
My experience has been that it hasn't been a problem - i.e. I have searched the **development** `/etc/php5/apache2/php.ini` - and no reference to "zend" - maybe php just has no debugger by default so its not a problem.

## example xdebug cd /etc.ini file - use lines as needed
```
# --------------------------------------------------------------------
# xdebug extension binary
# --------------------------------------------------------------------
#   Alternative absolute path - I think I have used this in the past?
#   zend_extension="/usr/lib/php5/20100525/xdebug.so"
#
zend_extension=xdebug.so  


# --------------------------------------------------------------------
# Remote Configs - basic
# --------------------------------------------------------------------
#
xdebug.remote_enable=1
xdebug.remote_handler=dbgp  
xdebug.remote_mode=req

# xdebug.remote_port | tells xdebug the port of the IDE or client that it needs to send its debug info to
# xdebug.remote_port=9000

#---------------------------------------------------------------------  
# Remote configs -  Communication setup
# --------------------------------------------------------------------  
# For more details goto: http://xdebug.org/docs/remote
# xdebug has 2 options
#
# 1.  With a static IP/single developer
#

using xdebug.remote_connect_back=on - this may be required to open xdebug to remote connections/control - be  
# careful, this means other people can debug your server too while it is enabled
# 2. With an unknown IP/multiple developers
# xdebug.remote_connect_back=1

by specifying the address/hostname of authorised remotes users - e.g. xdebug.remote_host=localhost
#
# xdebug.remote_host=localhost
xdebug.remote_host=127.0.0.1




# Settings per Jeffrey Way laracasts tut
xdebug.remote_autostart=1
xdebug.profiler_enable=1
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
