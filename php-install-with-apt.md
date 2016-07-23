[Back to home](Home) | [Back to PHP](php)

Installing PHP and PHP extensions with apt
==========================================

Documenation / Resources
------------------------

* Debian apt info - <https://wiki.debian.org/PHP/>


--------------------------------------------------------------------------------------
Installing php7.0-fpm on Ubuntu 16.04
--------------------------------------

It seems the package `php7.0` installs a ton of redundant stuff that results in a 
messy bloated config, php for apache etc... it seems simply running 

    sudo apt-get install php7.0-fpm

will specify PHP core (apt possibly packages this as `php-common`?)  so  
you *only* get PHP core and fpm SAPI and not all the rest of the junk  
you get with `php7.0`.  
It might be necessary to also install 

    sudo apt-get install php-cli

Managing extensions/modules when PHP installed through apt
----------------------------------------------------------

* <http://unix.stackexchange.com/a/294411/106525>


