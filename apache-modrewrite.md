[Back to home](Home.md) | [Back to apache](apache.md)



# modrewrite

* **Official Apache Rewrite Docs -GOOD**-  <http://httpd.apache.org/docs/2.4/rewrite/intro.html>
* [Beginners intro modrewrite](https://www.addedbytes.com/articles/for-beginners/url-rewriting-for-beginners/)
* [Mod rewrite cheatsheet - shows list of flags](http://www.cheatography.com/davechild/cheat-sheets/mod-rewrite/)

### Environment variables
* Guide to apache "environment variables" - <http://www.zytrax.com/tech/web/env_var.htm>
*********

## RewriteCond

* Official RewriteCond docs - <http://httpd.apache.org/docs/current/mod/mod_rewrite.html#rewritecond>

The basic takeway about `RewriteCond` is *"if RewriteCond rules matches, then  do the rewrite"*.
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

## How RewriteCond works in a .htaccess file
if the URL above is requested and your `.htaccess` file is setup as below
```
RewriteEngine on
RewriteCond %{REQUEST_URI} /user   ;  NOTE: only part of the URL need to match 
RewriteRule # do dome rewrite   rule here

```
In this case the `%{REQUEST_URI}` would match the URL segment "/user" or "user/stuff/foo" etc, this means:

* Because the `RewriteCond` matched - then the  `RewriteRule` would be checked.
* note if the `RewriteCond` wasn;t there - the `RewriteRule` **would have run**
* If the `RewriteCond` didnt match - I believe the `RewriteRule` would **not have run** i.e. the *Condition* was not satisfied

*****
## REsource

Tutorial <https://www.youtube.com/watch?v=MniFCgtnez0> - GOOD tutorial that explains this example in more detail
