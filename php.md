[Back to home](Home.md)

#  Everything PHP - installation, programming , debugging and troubleshooting

********
## Extending PHP - concepts and overviews

* there is a good explanation of the relationship between PEAR, PECL and "other" third party extension (I assume  ubuntu packages would fall into this category) - [here](https://books.google.co.nz/books?id=dm2_jgULbBUC&pg=PT37&lpg=PT37&dq=what+is+the+difference+between+pecl+and+other+extensions&source=bl&ots=0jHZXdXlnE&sig=qqnurcsYZ0jwtYqFkznHSGrVMM4&hl=en&sa=X&ei=uFwMVY6FMaHxmAXg3YH4DQ&redir_esc=y#v=onepage&q=what%20is%20the%20difference%20between%20pecl%20and%20other%20extensions&f=false)
* also (probably better resource) - <http://www.tuxradar.com/practicalphp/2/3/0>

*********

## **Installing,  configuring managing extensions , troubleshooting PHP installs**

* [PHP Installing,  configuring managing extensions , troubleshooting PHP installs](php-installation.md)
    * **GENERALLY USEFUL** commands to tell how php is configured e.g. `$ php --ini`  
.  
* [PHP extensions](php-extensions.md) - Covers issues like
    * how PHP extensions are configured in Ubuntu

*******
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

***********

## **Display PHP Errors**  (for use in development environment only)

* [Display Errors in PHP to screen](php-errors.md) - Display PHP Errors to screen

************

## **Debugging PHP scripts and applications - (Xdebug)**

![](http://xdebug.org/images/docs/dbgp-setup.gif)

* [xdebug installation](xdebug-setup.md) - install xdebug package on Ubuntu, load xdebug module into PHP with the correct configuration settings.
* [Setting up Debugging with Phpstorm](phpstorm-debugging.md) - How to's, SETTING UP standard and remote Debugging with phpstorm
* [Usage - launching xdebug with phpstorm](phpstorm-remote-debugging.md) - Includes **ZERO configuration debugging** 
* [xdebug-remote-debugging - Of physically remote machines](xdebug-remote-debugging.md)

*************
## **PEAR**

* basic concepts of PEAR - <https://www.youtube.com/watch?v=ywuR6k6s-18>
* basic install and usage intro - <https://www.youtube.com/watch?v=dKO4MfOpDVs>
* official PEAR website - <http://pear.php.net/manual/en/installation.introduction.php>
* Ubuntu PEAR docs (last updated 2008)- <https://help.ubuntu.com/community/PhpPear>


*************
## **PHP extensions**

#### php5-fpm

Note: it seems `php5-fpm` is a service and therefore you need to start stop etc with
```
sudo service php5-fpm start | stop | etc
```
configuring `php5-fpm` to listen on `127.0.0.1` (by default ubuntu not setup for this)

* <http://stackoverflow.com/questions/13777017/using-php5-fpm-and-nginx-in-a-debian-machine>

**********
## PHP resources

* Online Book  "practical PHP" - <http://www.tuxradar.com/practicalphp>