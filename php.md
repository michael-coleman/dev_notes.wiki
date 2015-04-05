[Back to home](Home.md)

#  Everything PHP

**********
## PHP learning and reference resources

* <http://php.net>
* **Excellent** Online Book  "practical PHP" - <http://www.tuxradar.com/practicalphp>  
Note on "practical PHP's" - not so obvious and badly labelled - navigation
I would describe the "online book" to be categorised into
    * **Sections** - viewable from the top level table of contents, e.g. *9. Databases* and *10. Cookies and Sessions*
    * **chapter groups**  - e.g. *9. Databases -> 1. Introduction*
    * **Chapters** - **WHICH ARE BASICALLY A SINGLE WEBPAGE**  e.g.  *9. Databases -> 1. Introduction -> 9. Referential integrity*  
.
    * **URL structure** basically reflects this categorisation e.g.  *9. Databases -> 1. Introduction -> 9. Referential integrity* would be shown at the URL <http://tuxradar.com/practicalphp/9/1/9>  
.
    * **navigations links** `<< previous chapter` and `next chapter >>` are a little like php.net's navigation in that repeatedly clicking the navigation links will recursively cycle down and iterate through the sections, chapter groups then chapters (single pages), such that every web page will be visited  
.
* Also see chrome bookmarks for PHP resources

********
## Extending PHP - concepts and overviews

* there is a good explanation of the relationship between PEAR, PECL and "other" third party extension (I assume  ubuntu packages would fall into this category) - <http://www.tuxradar.com/practicalphp/2/3/0>

*********

# Installing,  configuring managing extensions , troubleshooting PHP installs

* [PHP Installing,  configuring managing extensions , troubleshooting PHP installs](php-installation.md)
    * **GENERALLY USEFUL** commands to tell how php is configured e.g. `$ php --ini`  
.  
* [PHP extensions](php-extensions.md) - Covers issues like
    * how PHP extensions are configured in Ubuntu

## PECL

* [PECL](pecl.md) - PHP Extension Community Library

************

## Display PHP Errors
(for use in development environment only)

* [Display Errors in PHP to screen](php-errors.md) - Display PHP Errors to screen

************

## Debugging PHP scripts and applications - (Xdebug)

* [xdebug introduction and installation](xdebug-setup.md) - install xdebug package on Ubuntu, load xdebug module into PHP with the correct configuration settings.
* [Setting up Debugging with Phpstorm](phpstorm-debugging.md) - How to's, SETTING UP standard and remote Debugging with phpstorm
* [Usage - launching xdebug with phpstorm](phpstorm-remote-debugging.md) - Includes **ZERO configuration debugging** 
* [xdebug-remote-debugging - Of physically remote machines](xdebug-remote-debugging.md)

*************
## PEAR

* basic concepts of PEAR - <https://www.youtube.com/watch?v=ywuR6k6s-18>
* basic install and usage intro - <https://www.youtube.com/watch?v=dKO4MfOpDVs>
* official PEAR website - <http://pear.php.net/manual/en/installation.introduction.php>
* Ubuntu PEAR docs (last updated 2008)- <https://help.ubuntu.com/community/PhpPear>


*************
## PHP Process managers

#### php5-fpm

Note: it seems `php5-fpm` is a service and therefore you need to start stop etc with
```
sudo service php5-fpm start | stop | etc
```
configuring `php5-fpm` to listen on `127.0.0.1` (by default ubuntu not setup for this)

* <http://stackoverflow.com/questions/13777017/using-php5-fpm-and-nginx-in-a-debian-machine>

****************
## CURL

* introduction to CURL - <http://www.tuxradar.com/practicalphp/15/10/0>

***********
## Dealing with Dates and Time in PHP

* Official Docs , PHP API reference - <http://php.net/manual/en/book.datetime.php>
* Tux radar Practical PHP - <http://www.tuxradar.com/practicalphp/4/5/0>  
(Date Time chapters are within the **functions** section)

### Date time Concepts overview

#### Question: Where does PHP get its time from?
And therefore how do I change the default

#### What is the relationship between Date Time and Locale - what has precedence?
e.g. I know from Simple Invoices that when I change the following settings in `/config/config.php`

* `local.locale = en_GB` or `en_NZ` or whatever - this doesn't change anything when it comes to, smarty->now() function  anyway.  
* `phpSettings.date.timezone = Europe/London` to `Pacific/Auckland` - YES definitely changes the smarty->now() function

#### Introductory tutorials

* How to tutorial - PHP Timezone Function - Display time of a different country - <https://www.youtube.com/watch?v=f36ISX0YITs>  
Provides basic intro to:  
    * `date()` function - note date function seems to 
    * 

* 

