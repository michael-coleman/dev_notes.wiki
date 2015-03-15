[Back to home](Home.md)

# Shell text manipulation

************

##  Grep

to grep into a directory recursively (and show the line numbers) :
~~~~
$ grep -nr textToSearch /folderpath
~~~~
Remove comments and blank lines in a config file
```
grep -v '^;' php.ini | grep -n -v '^$'
```