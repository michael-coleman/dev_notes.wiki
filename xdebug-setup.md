[Bsck to home](Home.md) | [php-home](php-home.md)

# Setting up xdebug on ubuntu

Note: on "zend_extension" issue.  
When you install xdebug from command line, you will likely get a message along the lines: 

>  You need to add "extension=xdebug.so" to php.ini 

According to the xdebug creator, this is a mistake on the part of the debian package maintainers. See [official xdebug install page](http://xdebug.org/docs/install), from creator:  

> Note: You should ignore any prompts to add "extension=xdebug.so" to php.ini — this will cause problems.

When you install xdebug from ubuntu package repositories, it does seem to come configured this way,
i.e. , if you:
```
~$ cat /etc/php5/cli/conf.d/20-xdebug.ini
```
output will be 
```
zend_extension=xdebug.so
```
as per the debian/ubuntu package config.

From my experience this config does not work, and instructions on how to get up and running are below in this article

*********
## Overview of steps
Before seting up xdebug you should consider that the following steps are involved and have varying importance:

* install xdebug
* configure php.ini - which may involve creating a xdebug specific "sub .ini"
* address "error message" - where (I believe) the xdebug creator states that the package maintainers are reporting a "false positive message"
* load PHP 
* maybe look into old OS file - to see if xdebug config settings are in there
* check output using phpinfo e.g.
    - xdebug module should be showing in the "loaded modules section"
    - xdebug section - should show all correct specific details
* Set up PHP storm - to use zero configuration debugging -  (I believe) this allows for browsing to different URI's during debugging?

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
## Check config status of xdebug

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

************

## Make sure the xdebug.ini is properly configured
In order to config 




*************

## Phpstorm config

see [using xdebug with phpstorm](phpstorm-debugging.md) page for this

********
## Resources
The following resources were helpful in writing this guide

* [laracasts - GOOD general phpstorm tut.](https://laracasts.com/series/how-to-be-awesome-in-phpstorm/episodes/19)

