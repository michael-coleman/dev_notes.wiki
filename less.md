[back to home](Home.md) | [Back to text manipulators](shell-text.md)

# less and zless

******

### Enable syntax highlighting in less 
<http://blog.tersmitten.nl/how-to-enable-syntax-highlighting-in-less.html>  
.  

### How to use **zless** to view multiple log files at once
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
.  

###  quickly page through a folders files and sub-folders

as per my [unix.stackexchange question](http://unix.stackexchange.com/questions/196094/is-it-possible-to-open-files-in-subdirectories-with-less) 

```
find . -type f -print0 | xargs -0 less
```
or (exclude files that contain `.idea` or `.git` in the pathname)
```
find personal-shell-scripts/ -type f | egrep -v '(.git|.idea)' | xargs less
```

### Show current position as a percentage 

see [using docs for shell programs](shell-docs.md)
