[Back to home](Home.md) | [Navigate direct to bash-scripting](bash-scripting.md)
 
# Shell tools

********
# File manipulation - **rm**, **mv**, **cp**

#### **cp**
Note: `cp` could probably just be replaced with `rsync -avh`

#### **mv**

`mv` command is pretty trivally easy when `mv`'ing a single file, but when moving a directory and its contents:  (and *importantly* understanding whether or not if you do `mv` a directory and its contents - that the resulting structure - will be essentially the same, just with a different name for the top level directory - because any changes made to files in the shell are permanent - **there is no trash bin in the shell!**)  
I dont know if this is technically correct, but it seems to be inline with what I find when I run `mv <directory-with-subdirectories>`, is that command is basically *moving/renaming the filepath reference to the directory object*, and has no effect on the stuff underneath it.  
It seems to parallel what is happening on the physical disk itself, which is that the "directory object" and all of its contents essentially dont move, all that moves is the *pointer* to that object, and hence the operation is successful and the directory **and its contents** are retained into the "new" directory and no complicated use of options like "recursive", "copy symlinks " etc are necessary.  
.  
Regarding *"what happens if I specify a new, target directory that exists, or doesnt exist etc"*?  
`mv` is smart and pretty much always make the right decision when it comes to making a new directory etc and there (in my experience) will have no nasty surprises there

#### moving files and folders from a subdirectory to its parent directory

```
find . -mindepth 1 -maxdepth 1 -exec mv -t.. -- {} +
```
as per - <http://superuser.com/questions/62141/how-to-move-all-files-from-current-directory-to-upper-directory>

#### Confirming new folders/files are same as previous

Can use

* `diff -r`
* `tree -a` - to count files and directories
* may be able to use some derivative of `find . | wc -l` - if need to get fancy
See the sections on those commands for more details
* also Phpstorm can do this with `compare  directories` - note: if it doesnt work try reloading, as I have had to do that in the past 

***************
# rsync

* [rsync](rsync.md) 

**********
# netstat

`netstat -plunt` - this captures a good collection of data and formats it in a good way

***********
# nmap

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

# gzipped files

unzip file "on the fly" so it can be passed into a program that cant deal with compression
(command shows the 3 column of text from <file>)
Note: doesnt seem to work if `gzip` used instead of `gunzip`
```
sudo gunzip -c access.log.14.gz | awk '{print $3}'

```
**********
# Find

### Docs
help: `find -help`

### Part match searches
if trying to search for a specific file where you only use *part* of the name, e.g. looking for `brscanconfig<version number>` but you dont  know the last part with the version number, if you try 
```
find / -name brscanconfig
```
and `brscanconfig4` exists, `find` wont return anything, you need to provide
```
find / -name brscanconfig*
```
### good way to see the behaviour of find
Note: a good way to see the behaviour of find is to simply run find without filters etc, e.g. simply type
```
find
```
and it will list all files in the current directory and also subdirectories.  

### Basic usage 

```
find -name <filename>
```
### Tutorial 

* Find tutorial - <https://www.youtube.com/watch?v=VbxDP9Ck3sc>

### exclude all “permission denied” messages from “find”
avoid cluttering up STDOUT result lines.  
This is a very simple pattern (but works)
```
find . [options, params etc] 2> /dev/null
```
For more details see <http://stackoverflow.com/questions/762348/how-can-i-exclude-all-permission-denied-messages-from-find>

**************
# wget

wget how to direct output to `/dev/null` ? - in case I dont want to save downloaded files ?


**********
# curl (command line curl)

* [command line curl](command-line-curl.md)

**************
# Using /dev/null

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

**********
# Helpful tips and tricks

## Count number of files in a directory

Easiest way
```
tree -a <directory>  # after the tree itself displays this will give a  result like: 62 directories, 89 files
```
More scriptable way  
Passes STDOUT of `find` (i.e. a list of lines containing filenames) into `wc` as STDIN.  
Because input is being fed into `wc` via. STDIN (and not args) `find -print0 | xarg -0` doesnt work
```
find <dir-path> -type f | wc -l
```

************
# diff

## Introductory notes

#### Structure/nature of diff
the output of the command `diff obj1 obj1`, is like `diff` saying 

> here are the changes to need to do to make **obj1** the same as **obj2**

#### Paying careful attention to the output of diff
Need to read output carefully as the formatting (or lack thereof) of certain "differences" will often just have a one liner, with no margin or formatting to alert attention to the difference. e.g.

* where binary files are different  
* where one directory does not contain files the other has, in which case **this is an entire file that is missing!** - possibly thousands of lines of code.

On the other hand, when two text based files are `diff`'ed and each has different text, this will create alot of text where every single character difference is output to terminal.  

#### Issues "diffing" directories containing git repos
git and its `.git` directory seems to interfere with the `diff -r` output i.e. EXIT status is 2.

#### diff resources 

* `info diff` in addition to `man diff`
* <https://www.mkssoftware.com/docs/man1/diff.1.asp>
* Introduction to basics - <https://www.youtube.com/watch?v=5_dyVrvbWjc&feature=iv&src_vid=TcJkLV1EeuU&annotation_id=annotation_773444063>

#### diff usage

#### diffing a project

Note a common use case will be diffing a folder and all of its contents
e.g. a folder containing a web project or a collection of web projects etc
example:

```
michael@trusty-ssd:~$ colordiff -r ~/www/02_experiments/02_PHP/native-php/PDO ~/Dropbox/www/02_experiments/02_PHP/native-php/PDO
diff -r /home/michael/www/02_experiments/02_PHP/native-php/PDO/pdo.php /home/michael/Dropbox/www/02_experiments/02_PHP/native-php/PDO/pdo.php
2a3,4
> # THis is an edit
> 

```


```
#!bash

michael@trusty-ssd:~$ colordiff -r ~/www/02_experiments/02_PHP/native-php/PDO ~/Dropbox/www/02_experiments/02_PHP/native-php/PDO
diff -r /home/michael/www/02_experiments/02_PHP/native-php/PDO/pdo.php /home/michael/Dropbox/www/02_experiments/02_PHP/native-php/PDO/pdo.php
2a3,4
> # THis is an edit
> 
```



#### diff output with colors

colordiff pretty nice  
(just replace diff command with `colordiff`)
```
sudo apt-get install colordiff
```

**************
# Alias 

Usage - put this command  `.bashrc`
```
alias <term-you-want-to-use-on-daily-basis>='<term-you-want-to-be-captured>'
```
e.g.
```
# create a margin/padding
alias margin='echo; echo; echo -e "\e[33m------------------------------------------------------------------\e[0m"; echo '
```