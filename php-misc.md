[Back to home](Home) 

PHP - miscellaneous
=====================

Online PHP fiddles
-------------------

* viper-7.com - currently down
* https://3v4l.org/   - runs code on 150+ PHP binaries

----------------------------------------------------------------------------------
"clean URL + front controller" vs. page controllers
----------------------------------------------------

When using a clean url + front controller pattern the following problems occur:

### Major problems

* you must have a virtual server configured to perform the internal redirect, during 
installation, you and your team members will be in the dark about install, unless you
have a properly maintained shell script that does setup. but even then, the shell script
won't be portable and neither will the app be portable across webservers - i.e. it will
only work on nginx and not apache etc

### Minor problems

* An init component that is written on the assumption it will
**always** be called, and therefore may not be re-usable for requests made to URL's
which you can't easily rewrite, e.g. requests made from the google auth API.

### General considerations

* a web server rewritten "clean url" - by default - means you also MUST have a front
controller pattern.  
On a side note: the opposite is not true - you can have a front controller - *without* clean
url's - e.g. just make all links point to `frontcontroller.php?page=dashboard&userid=1234`