[Back to home](Home.md)

# Shell text manipulation

************

#  grep, egrep

* [grep, egrep](grep.md)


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

