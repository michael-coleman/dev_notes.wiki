[Back to home](Home.md) | [Back to PHP](php.md)

# PECL

*************

## **PECL - PHP Extension Community Library**

* **Official website** - <http://pecl.php.net/> 
* VERY GOOD intro to PECL - <https://www.youtube.com/watch?v=u_8Kha8iNCY>
explains the relationship between PECL extensions, PHP core extensions i.e.

Note: this is just my understanding, but I believe <http://pecl.php.net/>  is a repo containing packages, but that actually
<php.net> is where you would probably browse the PECL extensions, because PHP.net contains a list of ALL PHP extensions/modules - from the point of view of the API, e.g. functions and classes and how you would interact with the packages in the run time environment.  as well as all relevant info, like installation etc.  
So basically the packages at PHP.net could be in the following states

* they are already available - i.e. built into the PHP core
* they are part of an extension/module that is present on your system and has been installed, and `php5enmod` (`php5 dismod` to remove )i.e. a symlink has been created between `/etc/php5/<fpm|apache2>/conf.d/mod-enabled` and `/etc/php5/mods-available` e.g. like if you ran  `sudo apt-get install mcrypt`.  
*  they are part of an extension/module that is present on your system, but needs to be added dynamically at runtime by uncommented a section  of the relevant `php.ini` file
* whether or not a particular module needs to be installed and activated with PECL

#### How to check a modules state
run phpinfo and look for the modules state

#### How to install PECL
installation intructions for PECL packages - <http://php.net/manual/en/install.pecl.php>