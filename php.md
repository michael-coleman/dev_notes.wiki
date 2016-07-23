[Back to home](Home)

PHP
===


PHP learning and reference resources
-------------------------------------

* <http://php.net>

-------------------------------------------------------------------------------
Installation and configuration
------------------------------

* [Installing via apt](php-install-with-apt) 
* [Compiling PHP from source](php-install-from-source)

### how-to-know-which-php-extensions-are-installed

* [how-to-know-which-php-extensions-are-installed](http://unix.stackexchange.com/questions/167975/how-to-know-which-php-extensions-are-installed)

-------------------------------------------------------------------------------
Extending PHP - concepts and overviews
--------------------------------------

* there is a good explanation of the relationship between PEAR, PECL and "other" third party extension (I assume  ubuntu packages would fall into this category) - <http://www.tuxradar.com/practicalphp/2/3/0>

------------------------------------------------------------------------------
V1 - Installing,  configuring managing extensions , troubleshooting PHP installs
---------------------------------------------------------------------------

* [PHP Installing,  configuring managing extensions , troubleshooting PHP installs](php-installation)
    * **GENERALLY USEFUL** commands to tell how php is configured e.g. `$ php --ini`  
.  
* [PHP extensions](php-extensions) - Covers issues like
    * how PHP extensions are configured in Ubuntu

-------------------------------------------------------------------------------
PECL
----


* [PECL](pecl) - PHP Extension Community Library


-------------------------------------------------------------------------------
Location - identify the location of visitors
-----------------------------------------------

You can use **freegeoip.net**

e.g.

* <https://freegeoip.net/json/123.100.82.225>

* Cat5 tv tutorial intro - <https://www.youtube.com/watch?v=Ez114E_5I-o>

Note: you could possibly also `shell_exec('geoiplookup 123.123.12.1')` for simple reverse lookup on the IP address but if you need to get more attributes, then better to use php to retrieve json and parse the json into an object. 


### This is javascript not PHP technology, but you can alternatively use

* Location services - <https://developer.mozilla.org/en-US/docs/Web/API/Geolocation/Using_geolocation>

-----------------------------------------------------------------------------
Display PHP Errors
------------------

(for use in development environment only)

* [Display Errors in PHP to screen](php-errors) - Display PHP Errors to screen

----------------------------------------------------------------------------
Debugging PHP scripts and applications - (Xdebug)
-------------------------------------------------

* [xdebug introduction and installation](xdebug-setup) - install xdebug package on Ubuntu, load xdebug module into PHP with the correct configuration settings.
* [Setting up Debugging with Phpstorm](phpstorm-debugging) - How to's, SETTING UP standard and remote Debugging with phpstorm
* [Usage - launching xdebug with phpstorm](phpstorm-remote-debugging) - Includes **ZERO configuration debugging** 
* [xdebug-remote-debugging - Of physically remote machines](xdebug-remote-debugging)

---------------------------------------------------------------------------
PEAR
-----

* basic concepts of PEAR - <https://www.youtube.com/watch?v=ywuR6k6s-18>
* basic install and usage intro - <https://www.youtube.com/watch?v=dKO4MfOpDVs>
* official PEAR website - <http://pear.php.net/manual/en/installation.introduction.php>
* Ubuntu PEAR docs (last updated 2008)- <https://help.ubuntu.com/community/PhpPear>

--------------------------------------------------------------------------
PHP Process managers
--------------------

### php5-fpm

Note: it seems `php5-fpm` is a service and therefore you need to start stop etc with
```
sudo service php5-fpm start | stop | etc
```
configuring `php5-fpm` to listen on `127.0.0.1` (by default ubuntu not setup for this)

* <http://stackoverflow.com/questions/13777017/using-php5-fpm-and-nginx-in-a-debian-machine>

-----------------------------------------------------------------------------
CURL
----

* [curl](php-curl) 

------------------------------------------------------------------------------
Dealing with Dates and Time in PHP - including timezone and locale info
------------------------------------------------------------------------

* [php-dates-time](php-dates-time) - Currently also includes **locale** and **timezone** info

------------------------------------------------------------------------------
Running PHP from the command line
---------------------------------

* [php from command line](php-cli)

