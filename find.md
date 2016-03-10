[Back to home](Home) | [Back to shell tools](shell-tools)

# find

## Docs

* Gnu onlinedocs - <http://www.gnu.org/software/findutils/manual/html_mono/find.html>
* Gnu onlinedocs - **regular expressions** section - <http://www.gnu.org/software/findutils/manual/html_mono/find.html#Regular-Expressions>
* Greg Wooledge find wiki - <http://mywiki.wooledge.org/UsingFind>


---------------------------------------------------------

Exclude a directory
-----------------------


for example to list out all files in a project - except the `.git` files
```
 find -type f -not -path "./.git/*"
```
* source - <http://stackoverflow.com/a/15736463/4668401>