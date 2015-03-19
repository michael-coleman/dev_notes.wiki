[Back to home](Home.md) | [Back to nginx](nginx.md)


# "Taking to PHP" - (php5-fpm using the fastcgi protocol)

**************
## Introduction

* <https://www.digitalocean.com/community/tutorials/understanding-and-implementing-fastcgi-proxying-in-nginx>




********
## Parameters Passed to a FastCGI Server

HTTP request header fields are passed to a FastCGI server as parameters. In applications and scripts running as FastCGI servers, these parameters are usually **made available as environment variables**. For example, the “User-Agent” header field is passed as the HTTP_USER_AGENT parameter. In addition to HTTP request header fields, it is possible to pass arbitrary parameters using the fastcgi_param directive.  
refer: <http://nginx.org/en/docs/http/ngx_http_fastcgi_module.html#variables>

*********
##  Directive: `fastcgi_index`
<http://nginx.org/en/docs/http/ngx_http_fastcgi_module.html#fastcgi_index>  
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

