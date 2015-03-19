[Back to home](Home.md) | [Back to nginx](nginx.md)


# "Taking to PHP" - ( http_fastcgi_module, php5-fpm and the fastcgi protocol)

**************
## Introduction

* <https://www.digitalocean.com/community/tutorials/understanding-and-implementing-fastcgi-proxying-in-nginx>

********
## Parameters Passed to a FastCGI Server

Explanation from nginx docs - <http://nginx.org/en/docs/http/ngx_http_fastcgi_module.html#variables>

> HTTP request header fields are passed to a FastCGI server as parameters. In applications and scripts running  
> as FastCGI servers, these parameters are usually **made available as environment variables**. For example, the  
> “User-Agent” header field is passed as the HTTP_USER_AGENT parameter. In addition to HTTP request header  
> fields, it is possible to pass arbitrary parameters using the fastcgi_param directive.  


### Better explanation
from this [DO article undestanding fastcgi proxying](https://www.digitalocean.com/community/tutorials/understanding-and-implementing-fastcgi-proxying-in-nginx)
>While http-to-http proxying mainly involves augmenting http headers to ensure that the backend has the information it  
> needs to respond to the proxy server on behalf of the client, FastCGI is a separate protocol that cannot read http  
> headers.  Due to this consideration, any pertinent information must be passed to the backend through other means.  
>
> The primary method of passing extra information when using the FastCGI protocol is with parameters. The  
> background server should be configured to read and process these, modifying its behavior depending on what it  
> finds.  Nginx can set FastCGI parameters using the fastcgi_param directive.


*********

## Directive: `fastcgi_param` + **sendin POST requests to php5-fpm**

* `fastcgi param` directive is part of the nginx [http_fastcgi_module](http://nginx.org/en/docs/http/ngx_http_fastcgi_module.html)
* Official docs on `fastcgi_param` - <http://nginx.org/en/docs/http/ngx_http_fastcgi_module.html#fastcgi_param>  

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




