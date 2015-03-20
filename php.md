[Back to home](Home.md)

#  Everything PHP - installation, programming , debugging and troubleshooting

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
* basic intro -  PECL - <https://www.youtube.com/watch?v=u_8Kha8iNCY>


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



