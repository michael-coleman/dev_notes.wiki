[Back to home](Home.md)

# Shell tools


***************
## rsync

* [rsync](rsync.md) 

**********
## netstat

`netstat -plunt` - this captures a good collection of data and formats it in a good way

***********
## nmap

good summary of commands
```
nmap -h | less
```
use `-v`, `-vv` or `nmap --stats-every 10s`,  `-v` is very useful for giving status reports on long duration scans, e.g.
```
sudo nmap -v -p- <target ip>
```


(no reverse lookup - faster + uses default -sS (TCP SYN scan)  + scan all ports 1 thru 65535) - Note takes a long time - approx. 10-15minutes 
```
sudo nmap -v -n -p-
```
specify a range of ports, e.g. ports 1000-3000
```
nmap -p 1000-3000 <target IP>
```

*********

## gzipped files

unzip file "on the fly" so it can be passed into a program that cant deal with compression
(command shows the 3 column of text from <file>)
Note: doesnt seem to work if `gzip` used instead of `gunzip`
```
sudo gunzip -c access.log.14.gz | awk '{print $3}'

```
**********
## Find

help: `find -help`

Note: a good way to see the behaviour of find is to simply run find without filters etc, e.g. simply type
```
find
```
and it will list all files in the current directory and also subdirectories.  
A good command to find a file is
```
find -name <filename>
```
* Find tutorial - <https://www.youtube.com/watch?v=VbxDP9Ck3sc>

**************
## wget

wget how to direct output to `/dev/null` ? - in case I dont want to save downloaded files ?


**********
## curl (command line curl)

#### Documentation

* docs for command line curl - <http://curl.haxx.se/docs/>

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
> library), and may therefore not be valid for other curl-related projects. (There is however a small section for the  
> PHP/CURL in this FAQ.)

#### Usage

without any options curl with output to std out
