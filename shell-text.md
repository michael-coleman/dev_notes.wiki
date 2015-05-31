[Back to home](Home.md)

# Shell text manipulation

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

* [less, zless](less.md)

**********

# wc (word count)

## How to count number of lines of code in a directory - using `find`, `xargs` and `wc`

```
find <directory/path> -name '*.php' | xargs wc --lines
```
this will `find` the files in the specified path/directory with the specified name, then take those filenames and then pass them to `xargs` which will call the program `wc` (word count) passing the file names as arguments

************

# sed

* [sed](sed.md)

