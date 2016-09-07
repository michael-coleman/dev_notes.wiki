[Back to home](Home) | [Back to rsync](rsync)

Rsync - output verbosity and human readibility
==============================================

```
rsync -avh source/ destination
```
where

* `-v`, `--verbose` is effectively the same as verbose with `cp`, `rm` etc
*  `-h` = human readable (note if you just use `-ah` this does nothing as `-h` has no output to format)  
e.g. `-h` would convert `154,244 bytes` to:`154.24K bytes`  
.  
Note: the command `-vvv` supposedly give very verbose output.  
For example if you rsync'ed a project folder and some files were not copied due to permissions reasons, rsync would return a `exit 23` code (partial transfer due to error), the `-vvv` option apparently would give an explanation of the code and save having to look up the "EXIT CODES" section in `man rsync`. However, I have found this command causes rsync to freeze/hang during the copy operation.  