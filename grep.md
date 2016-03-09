[back to home](Home.md) | [Back to text manipulators](shell-text.md)

#  grep, egrep

------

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
