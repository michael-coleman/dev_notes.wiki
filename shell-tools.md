[Back to home](Home.md) | [Navigate direct to bash-scripting](bash-scripting.md)
 
# Shell tools

Note: keep alphabetical order when adding new items

********

# Alias 

alias -p will print all the assigned aliases - this will show the format, for if you want to create aliases 
```
alias -p
```

************

# diff

* [diff](diff.md)

******

# File manipulation - **rm**, **mv**, **cp**

* [shell-file-management](shell-file-management.md)


**********

# Find

* [find](find.md)

*********

# gzipped files

unzip file "on the fly" so it can be passed into a program that cant deal with compression
(command shows the 3 column of text from <file>)
Note: doesnt seem to work if `gzip` used instead of `gunzip`
```
sudo gunzip -c access.log.14.gz | awk '{print $3}'

```

**********
# netstat

`netstat -plunt` - this captures a good collection of data and formats it in a good way

***********

## nmap

* [nmap](nmap.md)


**********
# curl (command line curl)

* [command line curl](command-line-curl.md)

**************
# /dev/null

* [using /dev/null](dev-null.md)

a common practice is to pipe bash shell output to a command line like this 
```
<command>  > /dev/null  # STDOUT sent to /dev/null
```
or
```
<command> > /dev/null 2>&1 
```
Im guessing the `2>` means redirect STDERR.  
STDOUT has the assigned number 1 and STDERR has the assigned number 2.  
Im guessing the '&1' is a backreference which may be a generic shell thing or may only apply in this specific scenario (I dont yet know).  
But the combined result is redirect standard error stream to the same place as STDOUT which was just specified

***************
# rsync

* [rsync](rsync.md) 

***********

# wget

wget how to direct output to `/dev/null` ? - in case I dont want to save downloaded files ?