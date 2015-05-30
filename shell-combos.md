[Back to home](Home.md)

# shell combination commands

*******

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
