[Bsck to home](Home.md) | [php-home](php-home.md)

# Setting up xdebug on ubuntu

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
## Check current install / config status of xdebug

```
~$ dpkg -l | grep xdebug
```
if not installed run:
```
sudo apt-get install php5-xdebug
```

## Check `php-xdebug` module is being loaded 
load instance of `phpinfo.php` in browser

************


## Xdebug phpmodule install and config

## On Ubuntu 14.04



*************

## Phpstorm config


**********

## Using




