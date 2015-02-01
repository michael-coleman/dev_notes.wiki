[Back to home](Home.md) | [php home](php.md)

# Using xdebug with phpstorm

First make sure xdebug module is installed in PHP/apache  and  setup with Phpstorm, i.e.:

* Phpstorm is configured with a server
* with a correct `<hostname> / <URL > ` so  phpstorm knows where to send the HTTP request to.  

**********

## Using Zero configuration debugging

**Important** - make sure to do all the steps below, and then its easy!

* Select the "xdebug" setting , from the "run/debug" dropdown menu (otherwise it will run other server, e.g. Karma)
* Turn on icon - that looks like a phone
* click the debug button
* a browser window should launch at the URL you want

You are now free to start playing around with the web app , and set breakpoints etc!

## When finished - make sure to

* Stop the debugging process - "red square / stop" button in debug console
* Toggle off the listener (telephone icon)


*****************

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

