[Back to home](Home.md)

# nginx

*************
### Official docs
Note: Nginx official documentation seems to have 2 locations:

* Nginx main site - <http://nginx.org> 
* Nginx wiki - on subdomain of main site - <http://wiki.nginx.org/Main>  
The wiki seems **old deprecated official docs** which will refer you to main site, but also seems to contain general more informal resources, links to blogs etc

recommended reading from inside `/etc/nginx/sites-available/default`

* <http://wiki.nginx.org/Pitfalls>
* <http://wiki.nginx.org/QuickStart>
* <http://wiki.nginx.org/Configuration>


*********
## Nginx tutorials

* how to install nginx ubuntu 14.04 - <https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-14-04-lts>
* how to configure nginx virtual server
* migrate to nginx from apache - <https://www.digitalocean.com/community/tutorials/how-to-migrate-from-an-apache-web-server-to-nginx-on-an-ubuntu-vps>
* understanding-nginx-server-and-location-block - <https://www.digitalocean.com/community/tutorials/understanding-nginx-server-and-location-block-selection-algorithms>
* List / index of all digital ocean nginx on Ubuntu tutorials! - <https://www.digitalocean.com/community/tags/nginx> 
    * How To Install Linux, nginx, MySQL, PHP (LEMP) stack on Ubuntu 14.04
    * Apache vs Nginx: Practical Considerations
    * Understanding Nginx HTTP Proxying, Load Balancing, Buffering, and Caching
    * How To Set Up Nginx Server Blocks (Virtual Hosts) on Ubuntu 14.04 LTS
    * How to Install Laravel with an Nginx Web Server on Ubuntu 14.04
    * How To Install an SSL Certificate from a Commercial Certificate Authority
    * How To Install WordPress with Nginx on Ubuntu 14.04
    * How To Install and Secure phpMyAdmin with Nginx on an Ubuntu 14.04 Server
    * How To Set Up nginx Virtual Hosts (Server Blocks) on Ubuntu 12.04 LTS
    * How To Install Linux, nginx, MySQL, PHP (LEMP) stack on Ubuntu 12.04
    * How To Create an SSL Certificate on Nginx for Ubuntu 14.04
    * How To Install Nginx on Ubuntu 14.04 LTS
    * How To Optimize Nginx Configuration
    * Understanding the Nginx Configuration File Structure and Configuration Contexts

*************
## nginx template configs

* [nginx templates](nginx-templates.md)

************
## URL Rewriting

* **Official** docs rewrite **module** - <http://nginx.org/en/docs/http/ngx_http_rewrite_module.html>
* **Official** docs rewrite **directive** (within rewrite module) -  <http://nginx.org/en/docs/http/ngx_http_rewrite_module.html#rewrite>
* Basic apache to nginx URL rewrite converter (havent tried but may be ok) - <http://www.anilcetin.com/convert-apache-htaccess-to-nginx/> 
* primer on converting apache rewrites to nginx - <http://nginx.org/en/docs/http/converting_rewrite_rules.html>

#### Debugging URL rewrite

apparently nginx will report on rewrite errors
need:
```
rewrite on;
error_log /path/to/log notice;
```
per: <https://youtu.be/zrPzkyyDgrk?t=7m20s>

************
## Nginx extras, gotchas

* meaning of `server_name _;` - <http://blog.gahooa.com/2013/08/21/nginx-how-to-specify-a-default-server/>
* 403 forbidden explanation (as well as `namei -l <path>` utility) - <http://nginxlibrary.com/403-forbidden-error/>
* test config  - `sudo nginx -t`
* common nginx php error - connecting to unix socket after PHP update - <http://stackoverflow.com/questions/23443398/nginx-error-connect-to-php5-fpm-sock-failed-13-permission-denied>


*********
## Debugging configs

test/report on nginx config
```
sudo nginx -t
```

*************
# nginx - getting nginx to work with PHP problems
### Things I still need to read and understand
i.e. how to fix the problems associated with getting a local instance of *themotorreport.com.au* to work with nginx

#### Error reporting

probably should have a terminal/s `tail`ing error logs - at all times

Need to finishing reading this:

* understanding-nginx-server-and-location-block - <https://www.digitalocean.com/community/tutorials/understanding-nginx-server-and-location-block-selection-algorithms>

#### Other directives used in themotorreport.com.au nginx config

*******
## "Taking to PHP" - (php5-fpm using the fastcgi protocol)
#### building and intepreting of requests made by nginx to fast_cgi / PHP-FPM

* Directive: `fastcgi_index` - <http://nginx.org/en/docs/http/ngx_http_fastcgi_module.html#fastcgi_index>  
The actually give a good explanation of this: (from docs)

> Syntax:	fastcgi_index name;  
> Default:	—  
> Context:	http, server, location

Sets a file name that will be appended after a URI that ends with a slash, in the value of the $fastcgi_script_name variable. For example, with these settings

```
#!ini

fastcgi_index index.php;
fastcgi_param SCRIPT_FILENAME /home/www/scripts/php$fastcgi_script_name;
```
and the** “/page.php”** request, the **SCRIPT_FILENAME** parameter will be equal to “/home/www/scripts/php/page.php”, and with the **“/”** request it will be equal to** “/home/www/scripts/php/index.php”.**

Takeaway:

* `SCRIPT_FILENAME` is a parameter sent to php5-fpm that dictates what file php will read?
* `$fastcgi_index` only gets used when a request is for a directory - in which case it is assigned to the variable [$fastcgi_scriptname] -  otherwise `$fastcgi_index` is ignored?

#### Parameters Passed to a FastCGI Server

HTTP request header fields are passed to a FastCGI server as parameters. In applications and scripts running as FastCGI servers, these parameters are usually **made available as environment variables**. For example, the “User-Agent” header field is passed as the HTTP_USER_AGENT parameter. In addition to HTTP request header fields, it is possible to pass arbitrary parameters using the fastcgi_param directive.  
refer: <http://nginx.org/en/docs/http/ngx_http_fastcgi_module.html#variables>

*******
## Server variables
from nginx wiki:  
The core module supports built-in variables, whose names correspond with the names of variables in Apache.

First of all, there are variables which represent header lines in the client request, for example, $http_user_agent, $http_cookie, and so forth. Note that because these correspond to what the client actually sends, they are not guaranteed to exist and their meaning is defined elsewhere (e.g. in relevant standards).
Official  variables docs - <http://nginx.org/en/docs/varindex.html> 


*********

#### `fastcgi_param` - (part of t)
Note: `fastcgi param` directive is part of the nginx [http_fastcgi_module](http://nginx.org/en/docs/http/ngx_http_fastcgi_module.html)

This is a **important** common directive - it is essentially saying:  
> "variable to be sent to PHP/fast-cgi  | variablename | variable value"
e.g. 
(For scripts that process POST requests, the following three parameters are also required:)

```
fastcgi_param REQUEST_METHOD  $request_method;
fastcgi_param CONTENT_TYPE    $content_type;
fastcgi_param CONTENT_LENGTH  $content_length;
```
If a value is not provided in the local context, I think nginx look back up the parent contexts for the values.

<http://nginx.org/en/docs/http/ngx_http_fastcgi_module.html#fastcgi_param>


***********
## try_files directive
Note: `try_files` directive is part of nginx `http_core_module`
This statement explains `try_files` "philosophy" from nginx developers point of viiew: 
*try_files is basically a replacement for the typical mod_rewrite style file/directory existence check.*
(e.g. this type of thing)

    # If the request is not for a valid directory
    RewriteCond %{REQUEST_FILENAME} !-d
    # If the request is not for a valid file
    RewriteCond %{REQUEST_FILENAME} !-f
    # If the request is not for a valid link
    RewriteCond %{REQUEST_FILENAME} !-l
    RewriteRule ^project/([^/.]+)/?$ index.php?view=project&project=$1 [L,NC,QSA]


![apache rewrite](http://httpd.apache.org/docs/2.4/images/rewrite_backreferences.png)
Source: - <http://httpd.apache.org/docs/2.4/rewrite/intro.html>

* It is supposed to be more efficient than using if* - see [IfIsEvil ](http://wiki.nginx.org/IfIsEvil)
> Syntax:	try_files file ... uri;  
> try_files file ... =code;  
> Default:	—  
> Context:	server, location

from docs:
Checks the existence of files in the specified order and uses the first found file for request processing; the processing is performed in the current context. The path to a file is constructed from the file parameter according to the root and alias directives. It is possible to check directory’s existence by specifying a slash at the end of a name, e.g. “$uri/”. If none of the files were found, an internal redirect to the uri specified in the last parameter is made. For example:

```
location / {
    try_files $uri $uri/index.html $uri.html =404;
}
```

how does it work?

* There is an explnation of how this work in the "**When Does Location Block Evaluation Jump to Other Locations**" section of this article - <https://www.digitalocean.com/community/tutorials/understanding-nginx-server-and-location-block-selection-algorithms>
* serverfault question - <http://serverfault.com/questions/329592/how-does-try-files-work>
* official docs - <http://nginx.org/en/docs/http/ngx_http_core_module.html#try_files>

********

## General overview explanations of how nginx evaluates requests

* DO article - understanding-nginx-server-and-location-block - <https://www.digitalocean.com/community/tutorials/understanding-nginx-server-and-location-block-selection-algorithms>.  
Note: this page breaks up into the following sections, but the article is really meant to be read as a whole
    * Introduction
    * How Nginx Decides Which Server Block Will Handle a Request
    * How Nginx Matches Location Blocks
    * When Does Location Block Evaluation Jump to Other Locations?

* Official nginx docs - how does nginx process a request? - <http://nginx.org/en/docs/http/request_processing.html>