[Back to home](Home.md)

# shell combination commands

*******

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
.  

**********

## How to count number of lines of code in a directory - using `find`, `xargs` and `wc`

also good for giving a file by file break down of which files contain the most/least code

```
find <directory/path> -name '*.php' | xargs wc --lines
```
this will `find` the files in the specified path/directory with the specified name, then take those filenames and then pass them to `xargs` which will call the program `wc` (word count) passing the file names as arguments.  
or  
```
find <directories_to_be_included1>  <directories_to_be_included2>  <directories_to_be_included..> -not -path "*public/images*" -type f | xargs wc --lines
```
e.g.

```
find app/ bootstrap/ tests/ public/ -not -path "*public/images*" -type f | xargs wc --lines

```


