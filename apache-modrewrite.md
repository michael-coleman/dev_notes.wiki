[Back to home](Home.md) | [Back to apache](apache.md)



# modrewrite

* [Beginners intro modrewrite](https://www.addedbytes.com/articles/for-beginners/url-rewriting-for-beginners/)
* Offical -good-  intro- Including  info on **apache's perl based regular expressions**- <http://httpd.apache.org/docs/2.4/rewrite/intro.html>
* [Mod rewrite cheatsheet - shows list of flags](http://www.cheatography.com/davechild/cheat-sheets/mod-rewrite/)

*********

## RewriteCond

if you have a url:
```
http://www.example.com/user/stuff/foo
```

* The value of `REQUEST_URI` == 'user/stuff/foo'
* it is accessible as `%{REQUEST_URI}` in `.htaccess`
* and viewable in php by adding the following to a php script:
```
<?php
phpinfo(INFO_VARIABLES);
```
Supposedly you can access this as `$_SESSION['REQUEST_URI']` inside PHP - but this hasn't worked for me.


```
RewriteEngine on
RewriteCond 
```