[Back to home](Home.md)

# Shell text manipulation

### Intro - what are the differences - grep, sed and awk

Exlpnation from stackoverflow - <http://stackoverflow.com/questions/7727640/differences-among-grep-awk-and-sed>  
.  
awk and sed are completly different than grep. awk and sed are text processors. Not only do they have the ability to find what you are looking for in text, they have the ability to remove, add and modify the text as well (and much more). 

**Grep** is useful if you want to quickly search for lines that match in a file. It can also return some other simple information like matching line numbers, match count, and file name lists.

**Awk** is an **entire programming language** built around reading CSV-style files, processing the records, and optionally printing out a result data set. It can do many things but it is not the easiest tool to use for simple tasks.

**Sed** is useful when you want to make changes to a file based on regular expressions. It allows you to easily match parts of lines, make modifications, and print out results. It's less expressive than awk but that lends it to somewhat easier use for simple tasks. It has many more complicated operators you can use (I think it's even turing complete), but in general you won't use those features.

************

#  grep, egrep

to grep into a directory recursively (and show the line numbers) :
~~~~
$ grep -nr textToSearch /folderpath
~~~~
Remove comments and blank lines in a config file
```
grep -v '^;' php.ini | grep -n -v '^$'
```
Search for multiple patterns
as per this - <http://unix.stackexchange.com/questions/37313/how-do-i-grep-for-multiple-patterns>

> First, you need to protect the pattern from expansion by the shell. The easiest way to do that is to put single quotes around > it. Single quotes prevent expansion of anything between them (including backslashes).

### print/output section following a matching pattern

* use switch `grep -A`
show next 12 lines following match on `[ssh]`
```
grep -A 12 '\[ssh\]' <file>
```

## egrep

egrep must also be used to enable "extended regular expressions"
such as the `OR` `|`
```
egrep -nR 'location|server' nginx/
```
also (exclude any files which contain `.git` or `.idea` in the pathname)
```
find personal-shell-scripts/ | egrep -v '(.git|.idea)'

```

********
# Awk

unzip file "on the fly" so it can be passed into a program that cant deal with compression
(command shows the 3rd, 5th, 13th column of text from <file>)
Note: doesnt seem to work if `gzip` used instead of `gunzip`
```
sudo gunzip -c access.log.14.gz | awk '{print $3, $5, $13}'

```
#### Colorize columns + filter via regular expression (similar to grep)

e.g. colorize the `DPT=3128` output on iptables
```
sudo tail -f iptables.log | awk '/DROPPED/ {print $1,$2, $3, $7, $8, $11, $18, "\033]33m" $20 "\033]39m"}' 
```

********
# less, zless

* Enable syntax highlighting in less - <http://blog.tersmitten.nl/how-to-enable-syntax-highlighting-in-less.html>  


#### How to use **zless** to view multiple log files at once
Note: in theory `zcat`'ing multiple files then piping into `less` should also accomplish a similar result, but `zcat` seems to have a problem processing mulitple non-zipped files.  
`zless` works fantastic, note:

* when paging multiple files `zless` will give  display `<current file name> - file x of X`
* previous file: `:p`
* next file: `:n`
* note order of files - you want log file numbers **highest** to **lowest** (to display oldest at top,  newest/current at the bottom)

```
sudo zless -S access.log.3.gz access.log.2.gz access.log.1 access.log
```
will give the format
```
---------------------
# log file 3
oldest entries

newest
--------------------
# log file 2
oldest entries

newest
--------------------
# log file 1
oldest entries

newest
--------------------
# current log file
oldest entries

newest (current / right now newest)
--------------------
```
**Note:** this command could be potentially improved by using brace expansion to handle a larger range of files  
something like
```
sudo zless -S access.log.{5..2}.gz access.log.1 access.log
```

###  quickly page through a folders files and sub-folders

as per my [unix.stackexchange question](http://unix.stackexchange.com/questions/196094/is-it-possible-to-open-files-in-subdirectories-with-less) 

```
find . -type f -print0 | xargs -0 less
```
or (exclude files that contain `.idea` or `.git` in the pathname)
```
find personal-shell-scripts/ -type f | egrep -v '(.git|.idea)' | xargs less
```

**********
# wc (word count)

## How to count number of lines of code in a directory - using `find`, `xargs` and `wc`

```
find <directory/path> -name '*.php' | xargs wc --lines
```
this will `find` the files in the specified path/directory with the specified name, then take those filenames and then pass them to `xargs` which will call the program `wc` (word count) passing the file names as arguments

************
# sed

## negative substitution

e.g.  have a file like this
```
# Allow all loopback traffic (lo0)
-A INPUT -i lo -j ACCEPT

# Accept all established inbound connections
-A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# I suspect this rule is generally applied by default config - if not, use:
-A OUTPUT -j ACCEPT
```
and want to add `iptables` to start of  lines (substitute `-A` with `iptables -A`)  but **dont** want to perform if line starts with `#` can use

```
sed -i '/^#/! s/-A/iptables -A/g' 02_configure-iptables-rules.sh.bak 
```
idea from stackoverflow <http://stackoverflow.com/questions/4953738/how-to-globally-replace-strings-in-lines-not-starting-with-a-certain-pattern>

## insert string into a new line/s  **after** a pattern match  

* <http://stackoverflow.com/questions/11694980/using-sed-insert-a-line-below-or-above-the-pattern>