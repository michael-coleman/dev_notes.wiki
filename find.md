[Back to home](Home.md) | [Back to shell tools](shell-tools.md)

# find

******

## Docs

* Gnu onlinedocs - <http://www.gnu.org/software/findutils/manual/html_mono/find.html>
* Gnu onlinedocs - **regular expressions** section - <http://www.gnu.org/software/findutils/manual/html_mono/find.html#Regular-Expressions> 

********
  
## **Remember!** 

**with find the glob pattern you provide has to be a complete match, its not good enough to specify a partial match like you can with a regex!**  
e.g. if using `find -name <pattern>` and you only use *part* of the name, e.g. looking for `brscanconfig<version number>` but you dont know the last part with the version number, if you try 
```
find / -name brscanconfig
```
and `brscanconfig4` exists, `find` **wont return anything!!**, you need to provide
```
find / -name brscanconfig*
```
.  
.  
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

### Exclude a directory
for example to list out all files in a project - except the `.git` files
```
 find -type f -not -path "./.git/*"
```
* source - <http://stackoverflow.com/a/15736463/4668401>
