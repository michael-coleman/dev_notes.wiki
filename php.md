[Back to home](Home.md)

# Native PHP

***********

## Display PHP Errors to screen (for use in development environment only)

* [Display Errors in PHP](php-errors.md) - Display PHP Errors to screen

************

## Debugging PHP scripts and applications

* [how to setup x debug](xdebug-setup.md) - how to setup xdebug on Ubuntu (with links to **GREAT xdebug docs**)
* [Setting up Debugging with Phpstorm](phpstorm-debugging.md) - How to's, SETTING UP standard and remote Debugging with phpstorm
* [remote debugging xdebug - phpstorm](phpstorm-remote-debugging.md) - Includes **ZERO configuration debugging** 

**********

#### Notes on using Phpstorm and xdebug
debugging PHP is a complicated setup and these guides kind of have to be all read in conjunction with each other as they kind of all contain pieces to the puzzle!   
.  
Note: it is possible phpstorms  **php application** and  **Zero configuration debugging** are actually simple instances of remote debugging being used locally?  
Especially when you consider that the way phpstorm invokes  single scripts, i.e.
```
/usr/bin/php -dxdebug.remote_enable=1 -dxdebug.remote_mode=req -dxdebug.remote_port=9000 -dxdebug.remote_host=127.0.0.1 /var/www/html/02experiments/simple-invoices-script/query.php
```
Where it just calls direct to `php` interpreter with `-d` flag  

Official xdebug remote debugging overview is [here](http://xdebug.org/docs/remote)  

***********

## Debugging PHP installs and configs


