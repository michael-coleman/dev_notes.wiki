[Back to home](Home.md) | [Back to shell-tools](shell-tools.md)

# cURL (command line version)

**********

#### Documentation

* docs for command line curl - <http://curl.haxx.se/docs/>

**********

#### General introduction

from <http://curl.haxx.se/docs/faq.html>

1.1 What is cURL?

> The cURL project produces two products:  
> libcurl  
> A free and easy-to-use client-side URL transfer library, supporting DICT, FILE, FTP, FTPS, GOPHER, HTTP, HTTPS,  
> IMAP, IMAPS, LDAP, LDAPS, POP3, POP3S, RTMP, RTSP, SCP, SFTP, SMB, SMBS, SMTP, SMTPS, TELNET and   
> TFTP.
>  
> curl  
> A command line tool for getting or sending files using URL syntax.  
> Since curl uses libcurl, curl supports the same wide range of common Internet protocols that libcurl does.  
>
> There are numerous sub-projects and related projects that also use the word curl in the project names in various  
> combinations, but you should take notice that this FAQ is directed at the command-line tool named curl (and libcurl the  
> library), and may therefore not be valid for other curl-related projects. **(There is however a small section for the  
> PHP/CURL** in this FAQ.)

***********

#### Usage

The cURL manual/tutorial page give lots of usage examples - <http://curl.haxx.se/docs/manual.html>

Including (but many more on curl tutorial page)

without any options curl with output to std out (e.g. thats how the composer install script works)
```
curl -sS https://getcomposer.org/installer | php
```
note

* -s, --silent
*  -S, --show-error  
When used with -s it makes curl show an error message if it fails

other examples from the manual/tutorial:  
.  
DOWNLOAD TO A FILE  
.  
Get a web page and store in a local file with a specific name:
 
        curl -o thatpage.html http://www.netscape.com/
 
  Get a web page and store in a local file, make the local file get the name
  of the remote document (if no file name part is specified in the URL, this
  will fail):
 
        curl -O http://www.netscape.com/index.html
 
  Fetch two files and store them with their remote names:
 
        curl -O www.haxx.se/index.html -O curl.haxx.se/download.html

